# BCM54210PE PTP hardware

The Raspberry Pi CM4 and CM5 both use the Broadcom BCM54210PE as their Ethernet PHY.
The BCM54210PE supports IEEE 1588 (PTP).

Broadcom has not published a datasheet for the BCM54210PE.
This document is an attempt to describe how its PTP hardware works without one.
It is reverse-engineered from three sources:
the Linux driver;
Broadcom's OpenBCM SDK, which supports related PHYs;
and measurements on CM4 and CM5 boards.

The BCM54210PE reports the same PHY ID as the BCM54213PE,
which is used on the Raspberry Pi 4/5 and does not support PTP.
Mainline Linux calls this BCM54210E.

The document was written by an AI coding assistant, working from these sources under my direction.

## Overview

The PHY is the chip between the Ethernet controller (the MAC) and the cable.
Packets pass between the MAC and the PHY.
The processor reads and writes the PHY's registers separately,
over a two-wire management bus called MDIO.

The PTP hardware has three parts.
The first is a clock, which Linux exposes as a PTP hardware clock (PHC).
The second is packet processing,
which recognizes PTP event messages passing through the PHY in each direction,
timestamps them, and can modify them.
The third is a synchronization interface,
which connects the clock to the SYNC_IN and SYNC_OUT pins
and to events triggered by software.
Broadcom calls the clock and the synchronization interface together
the network synchronization engine (NSE).
OpenBCM calls the packet processing for one port a slice.

```mermaid
flowchart LR
    MAC[Ethernet MAC] <-->|packets| PKT
    subgraph PHY[BCM54210PE]
        PKT[Packet processing:<br>recognize, edit,<br>store transmit timestamps]
        NSE[Clock]
        SYN[Synchronization interface:<br>capture the time,<br>generate pulses]
        NSE -->|time| PKT
        NSE <--> SYN
    end
    PKT <-->|line signals| CABLE[Ethernet cable]
    SYN <--> PINS[SYNC_IN, SYNC_OUT pins]
    CPU[Processor] -->|MDIO| PHY
```

## Registers

### Access

The PTP registers are in the PHY's expansion register space.
To access one, write its address to MDIO register 0x17,
then read or write its value through MDIO register 0x15.
All registers are 16 bits wide.
Larger values are spread over several registers,
usually with the lowest 16 bits in the first.

OpenBCM reaches the same registers through a different mechanism, called RDB.
For most of them, expansion address 0x08xx is RDB address 0xAxx:
for example, TX_TS_CAPTURE is expansion register 0x0821 and RDB register 0xA21.
TIME_SYNC is an exception:
expansion register 0x0FF5 is in another bank, and is RDB register 0x0F5.
The bit layouts in OpenBCM do not always match this PHY.
For example, OpenBCM has the sequenceId and the message type
of a transmit timestamp the other way round from the layout that works on this PHY,
and its layout of TX_CTL (0x0860) does not fit the value read from this PHY.

### Ports

Many of the registers have a bit, or a field, for each of up to 8 ports.
This comes from Broadcom's multi-port PHYs.
The BCM54210PE has one port, port 0,
so only the bits for port 0 matter.
For example, SLICE_CTRL has the transmit enable for port n in bit n
and the receive enable in bit 8+n.

### Table

The register names are those used by the Linux driver.

| Function | Registers | Expansion address |
| --- | --- | --- |
| Enable packet processing in each direction | SLICE_CTRL | 0x0810 |
| Mode for each transmitted event message type | TX_EVENT_MODE | 0x0811 |
| Mode for each received event message type | RX_EVENT_MODE | 0x0819 |
| Enable capture of transmit and receive timestamps | TX_TS_CAPTURE, RX_TS_CAPTURE | 0x0821, 0x0822 |
| Load the time code | TIME_CODE_0..4 | 0x0854..0x0858 |
| Heartbeat timestamp format | DPLL_SELECT | 0x085B |
| Shadow values to load at every framesync, and at the next | SHADOW_CTRL, SHADOW_LOAD | 0x085C, 0x085D |
| Interrupt mask and status | INTR_MASK, INTR_STATUS | 0x085E, 0x085F |
| Packet recognition | TX_CTL, RX_CTL | 0x0860, 0x0861 |
| Frequency | NCO_FREQ_LSB, NCO_FREQ_MSB | 0x0873, 0x0874 |
| Load the local time; frequency source | NCO_TIME_0, NCO_TIME_1, NCO_TIME_2_CTRL | 0x0875..0x0877 |
| SYNC_OUT pulse widths and interval | SYNC_OUT_0..2 | 0x0878..0x087A |
| SYNC_IN divider | SYNC_IN_DIVIDER | 0x087B |
| SYNC_OUT target time | SYNOUT_TS_0..2 | 0x087C..0x087E |
| Clock mode, framesync sources, capture, SYNC_OUT mode | NSE_CTRL | 0x087F |
| Read a transmit timestamp | TS_READ_CTRL, TS_REG_0..3, TS_INFO_0..1 | 0x0885, 0x0889..0x088B, 0x08C4, 0x088C..0x088D |
| Read a heartbeat timestamp | HB_STAT_CTRL, HB_REG_0..4 | 0x088E, 0x0886..0x0888, 0x08EC..0x08ED |
| Timestamp format for packets | TIMECODE_CTRL | 0x08C3 |
| Enable start-of-packet capture | TIME_SYNC | 0x0FF5 |

The Linux driver does not use INTR_MASK, RX_TS_CAPTURE, HB_REG_4, TX_CTL or RX_CTL.
TX_CTL and RX_CTL are named here as OpenBCM names them.

## PTP hardware clock

### Frequency

The clock is driven by a numerically controlled oscillator (NCO).
On each tick of a 125 MHz reference clock, the NCO adds an increment to the time.
The increment is in NCO_FREQ_MSB and NCO_FREQ_LSB,
in units of 2^-28 ns,
so 8 ns, the nominal increment, is 0x80000000.
A larger value makes the clock run faster.

The frequency can come from this value
or from an internal digital phase-locked loop (DPLL).
Bit 14 of NCO_TIME_2_CTRL (FREQ_MDIO_SEL) selects the value written over MDIO.
The DPLL is described in OpenBCM's register definitions for related PHYs.
NCO_TIME_2_CTRL also holds the top 12 bits of the local time to be loaded (below),
in bits 11:0.
Whether writing those bits with bit 14 clear changes the frequency source is not known.

### Global mode

Bits 15:14 of NSE_CTRL select the global mode of the clock.
OpenBCM gives three values:
1 free-running, 2 synchronized from SYNC_IN, and 3 CPU.
The Linux driver uses 3.

### Time

The clock keeps time in two forms.

The time code is 48 bits of seconds and 32 bits of nanoseconds.
It is loaded through TIME_CODE_0..4:
TIME_CODE_0 and TIME_CODE_1 hold the nanoseconds, low half first,
and TIME_CODE_2 to TIME_CODE_4 the seconds, low part first.
Timestamps come from the time code.

The local time is a 48-bit count of nanoseconds,
which wraps after about 78 hours.
It is loaded through NCO_TIME_0..2 as bits 47:4,
that is, the count divided by 16,
so a loaded value has a granularity of 16 ns.
SYNC_OUT pulses are timed against the local time.

The two forms advance together, but are loaded separately.
For SYNC_OUT pulses to be timed correctly,
the local time must be loaded with the same instant as the time code,
expressed in nanoseconds.
The Linux driver loads both in the same framesync.
Since the local time can only be loaded to a multiple of 16 ns,
it can be up to 15 ns behind the time code.
This is inferred from the formats, not measured.

### Framesync

A framesync is a single instant at which the clock acts on settings
that software has prepared in advance.
It is how the clock makes something happen at a precise time,
rather than whenever an MDIO write happens to arrive.
A framesync can do two things, which software enables separately:
load new settings into the clock,
and capture the current time.
It has nothing to do with packets,
and it can happen with no Ethernet traffic.

A framesync is triggered by an event from a source that software selects.
Bits 5:2 of NSE_CTRL select the sources.
OpenBCM lists four:

| Source | Event | NSE_CTRL bit |
| --- | --- | --- |
| SYNC_IN0 | a long pulse on SYNC_IN0 | 2 |
| SYNC_IN1 | an edge on SYNC_IN1 | 3 |
| SYNC_OUT | the PHY's own SYNC_OUT event | 4 |
| CPU | a write to NSE_CTRL that sets the bit | 5 |

A CPU framesync needs a 0 to 1 transition of bit 5.
How long after the MDIO write the framesync happens has not been measured.

Bit 12 of NSE_CTRL must be set for a framesync to load the time code.
The Linux driver calls it NSE_INIT.
OpenBCM calls it framesync enable,
and describes it as initializing the NSE block.

#### Loading settings

Setting the time or the frequency takes several 16-bit register writes.
If each write took effect at once,
the clock would run for a while on a mixture of old and new values.
Instead, the writes go into shadow registers,
and the clock keeps running on its active values.
At a framesync, selected groups of shadow values become active together.

Two registers select the groups, with the same bit layout:

| Bit | Group |
| --- | --- |
| 10 | time code |
| 9 | SYNC_OUT settings |
| 7 | local time |
| 6 | frequency |

SHADOW_LOAD selects the groups to load at the next framesync.
SHADOW_CTRL selects groups to load at every framesync.
With bit 12 of NSE_CTRL set, SHADOW_LOAD clears itself after the load;
otherwise software clears it.
This comes from the Linux driver, which relies on it.

With SYNC_IN as the source,
a framesync can make a new time take effect at an external pulse,
such as a pulse per second (PPS) from a GNSS receiver.
This has not been tested on this PHY.

```mermaid
sequenceDiagram
    participant SW as Software
    participant SH as Shadow registers
    participant ACT as Clock
    SW->>SH: write the new values (several 16-bit writes)
    SW->>SH: SHADOW_LOAD: select the groups to load
    SW->>ACT: framesync (CPU write to NSE_CTRL, or SYNC_IN edge)
    SH->>ACT: the selected groups take effect together
    ACT-->>SW: heartbeat timestamp of the framesync, if capture is enabled
```

#### Capturing the time

A framesync can also capture the time at which it happened.
This is the heartbeat timestamp.
Bit 13 of NSE_CTRL enables it.
Bit 6 of DPLL_SELECT selects a heartbeat timestamp of 32 bits of seconds and 32 bits of nanoseconds;
this comes from the Linux driver only.

Bit 0 of INTR_STATUS is set when a heartbeat timestamp has been captured.
To read the timestamp,
write 0x0400 (bit 10) to HB_STAT_CTRL,
read HB_REG_0 and HB_REG_1 for the nanoseconds and HB_REG_2 and HB_REG_3 for the seconds,
each low half first,
then write 0x0800 (bit 11) and then 0 to HB_STAT_CTRL.
What HB_REG_4 holds is not known.

A CPU framesync with capture enabled reads the clock:
the timestamp is the time of the framesync.
The Linux driver reads the PHC this way.

Several things about the heartbeat capture are not known:
what clears bit 0 of INTR_STATUS;
whether the PHY can hold more than one heartbeat timestamp;
what happens to a captured timestamp that has not been read when the next framesync happens;
and whether anything records which source caused a framesync.
Without the last, a timestamp from SYNC_IN cannot be told apart
from one caused by a CPU framesync.

## External timestamps

The PHY can timestamp an edge on a SYNC_IN input.
The edge triggers a framesync with capture enabled,
and the framesync captures the time as a heartbeat timestamp.
Linux calls this an external timestamp (EXTTS).
To use it, select SYNC_IN1 as a framesync source (NSE_CTRL bit 3)
and enable capture (bit 13).

A framesync from SYNC_IN1 also loads any shadow values that are selected,
in SHADOW_LOAD or SHADOW_CTRL.

Since external timestamps and reading the clock use the same capture,
they cannot happen at once.
While a CPU framesync is used to read the clock,
SYNC_IN1 has to be deselected as a source,
or its edge and the CPU's framesync would be confused.
An edge in that window is not timestamped.

SYNC_IN_DIVIDER is set to 1 for a PPS input.
OpenBCM calls this register a timestamp divider.
What other values do is not known.
The Linux driver supports rising edges only;
whether the PHY can capture falling edges is not known.

### Pins

On the CM4, the module connector has SYNC_IN on pin 16 and SYNC_OUT on pin 18.
On the CM5, pin 16 is no longer SYNC_IN,
and pin 18, SYNC_OUT, can be configured as an input.

SYNC_IN1 uses the SYNC_OUT pin.
This is inferred from the Linux driver,
which offers a single pin, named SYNC_OUT,
for both external timestamps from SYNC_IN1 and periodic output.
It was confirmed on a CM5 by timestamping a GNSS PPS on pin 18.
It has not been tested on a CM4.
Which framesync source the CM4's SYNC_IN pin feeds is not known.

## Periodic output

The PHY generates pulses on SYNC_OUT from its clock.
Linux calls this periodic output (PEROUT).
The output is driven by comparing the local time with a target time:
when the local time reaches the target, the PHY starts a pulse.
Software sets up the pulse in advance,
so the timing of the edge does not depend on when software runs.

NSE_CTRL bits 1:0 select the output mode.
OpenBCM names four:

| Value | Mode | Output |
| --- | --- | --- |
| 0 | Disabled | nothing |
| 1 | One-shot | one pulse, when the local time reaches the target |
| 2 | Pulse train | pulses repeating at a fixed interval |
| 3 | Pulse train with sync | a pulse train combined with a one-shot pulse |

The target time is in SYNOUT_TS_0..2,
as a 48-bit local time in nanoseconds.
OpenBCM says only bits 47:4 are used.
SYNC_OUT_0..2 hold the interval of a pulse train and two pulse widths:

| Field | Bits | Registers |
| --- | --- | --- |
| Interval | 30 | SYNC_OUT_0 bits 15:0, SYNC_OUT_1 bits 13:0 |
| Pulse 1 width | 9 | SYNC_OUT_1 bits 15:14, SYNC_OUT_2 bits 6:0 |
| Pulse 2 width | 9 | SYNC_OUT_2 bits 15:7 |

The unit of these fields is not settled.
OpenBCM's API gives the lengths in nanoseconds.
The Linux driver writes them in units of 8 ns.
In units of 8 ns, the longest pulse is about 4.1 us
and the longest interval about 8.6 s.

The target, widths and interval are shadow values,
in the SYNC_OUT group (bit 9 of SHADOW_LOAD).
They take effect at a framesync.
A one-shot pulse is armed by a 0 to 1 transition of NSE_CTRL bit 0,
together with bit 12.

The Linux driver generates a PPS with a one-shot pulse each second,
setting up each pulse before it is due.
It does not use the pulse train.
Nothing in this section has been measured in this work.

## Packet timestamping

### PTP terms

PTP messages start with a 34-byte header.
Byte offsets below count from the start of this header.

The correctionField is a signed 64-bit field in the header,
in nanoseconds multiplied by 65536.
It carries a time interval to be added to the timestamps in the message.

In two-step operation, software sends an event message,
obtains its transmit timestamp afterwards,
and sends that timestamp in a second, general message,
such as a Follow_Up after a Sync.
In one-step operation, the hardware puts the timing information
into the event message itself as it is sent.

In the peer-to-peer (P2P) delay mechanism, a port measures the delay of its own link.
The requester sends a Pdelay_Req at time t1, which the responder receives at t2.
The responder sends a Pdelay_Resp at t3, which the requester receives at t4.
The requester needs t3 - t2, the responder's turnaround time.
A two-step responder sends t2 in the Pdelay_Resp,
in bytes 34-43 (requestReceiptTimestamp),
and t3 in a Pdelay_Resp_Follow_Up.
A one-step responder sends neither,
and puts t3 - t2 into the correctionField of the Pdelay_Resp instead.

A timestamp in a PTP message is 10 bytes:
6 bytes of seconds and 4 bytes of nanoseconds.

### Recognition

The PHY recognizes the four PTP event messages:
Sync, Delay_Req, Pdelay_Req and Pdelay_Resp.
It recognized them in Ethernet frames (L2) and in UDP over IPv4 and IPv6
in every test.
RX_CTL (0x0861) reads 0x000f,
which in OpenBCM's layout enables recognition of 802.1AS, L2, UDPv4 and UDPv6.
TX_CTL (0x0860) reads 0xc000, which does not fit OpenBCM's layout;
transmitted messages are recognized all the same.

### Enabling

SLICE_CTRL bit 0 enables transmit processing for port 0,
and bit 8 receive processing.
TX_TS_CAPTURE bit 0 enables capture of transmit timestamps.
TIME_SYNC bit 0 enables start-of-packet capture;
the Linux driver sets it, and nothing more is known about it.
RX_TS_CAPTURE reads 0, and receive timestamps are inserted into messages all the same.
What setting it does is not known.

With SLICE_RX_EN clear, the PHY stopped updating the correctionField
of received Pdelay_Req in receive mode 1,
while it went on updating transmitted Pdelay_Resp in transmit mode 1.
Whether it also stops inserting receive timestamps was not tested.

### Modes

TX_EVENT_MODE and RX_EVENT_MODE each have a 2-bit mode for each event message type:
bits 1:0 for Sync, 3:2 for Delay_Req, 5:4 for Pdelay_Req and 7:6 for Pdelay_Resp.
The Linux driver's definitions name the upper byte the CPU side,
with the same fields.
Nothing else is known about the upper byte;
OpenBCM has separate registers for each port instead.

OpenBCM numbers the transmit modes the same way for every related PHY it supports:
0 none, 1 update correctionField, 2 replace correctionField and origin timestamp,
3 capture timestamp.
Its receive modes are 0 none, 1 update correctionField, 2 insert timestamp,
and 3 insert delay time.
On this PHY, receive mode 3 inserts the receive timestamp.

```mermaid
flowchart LR
    subgraph TX[Transmit]
        direction LR
        T0[from MAC] --> TP{mode for this<br>message type}
        TP -->|0| TA[unchanged]
        TP -->|1| TB[correctionField<br>plus transmit time]
        TP -->|3| TC[transmit time written<br>into bytes 34-43]
        TA --> TW[to cable]
        TB --> TW
        TC --> TW
        TP -.->|capture| TS[(transmit<br>timestamp store)]
    end
    subgraph RX[Receive]
        direction LR
        R0[from cable] --> RP{mode for this<br>message type}
        RP -->|1| RB[correctionField<br>minus receive time]
        RP -->|3| RC[8-byte receive time<br>inserted after header]
        RB --> RW[to MAC]
        RC --> RW
    end
```

The table says how each entry is known:
measured on the CM4 or CM5, inferred, or not known.
The names are the Linux driver's.

| Mode | Transmit | Receive |
| --- | --- | --- |
| 0 | The fields checked were unchanged, and the transmit timestamp was still captured (measured). | Not known. |
| 1 (UPDATE_CF) | The transmit time is added to the correctionField, the UDP checksum is kept valid, and the transmit timestamp is still captured (measured). | The receive time is subtracted from the correctionField, and no timestamp is inserted (inferred, below). |
| 2 (REPLACE_TS_CF, INSERT_TS_48) | Not known. | Not known. |
| 3 (REPLACE_TS, INSERT_TS_64) | The transmit timestamp is captured, and the transmit time is written into bytes 34-43. The UDP checksum is set to zero (measured). | An 8-byte receive timestamp is inserted after the header (measured). |

In transmit mode 3, the transmit time was seen in bytes 34-43
of Sync, Delay_Req, Pdelay_Req and Pdelay_Resp.
In Sync and Delay_Req these bytes are the originTimestamp.
In a two-step Pdelay_Resp they are requestReceiptTimestamp,
which mode 3 overwrites with t3.
Transmit mode 3 is therefore also what one-step Sync uses.

The UDP checksum is set to zero in transmit mode 3 over IPv4 and IPv6.
A zero checksum is allowed with IPv4 but not with IPv6,
so a receiver discards such a message sent over UDPv6.

Mode 1 was measured with Pdelay_Req in receive mode 1
and Pdelay_Resp in transmit mode 1,
and software copying the correctionField of the Pdelay_Req into the Pdelay_Resp.
The correctionField of the Pdelay_Resp seen by the peer was then t3 - t2
plus the correction software had added.
The subtraction on receive is inferred from this,
and from the correctionField growing by one second per second,
with the PHC's time, when receive processing was turned off.
The correctionField was also right when t2 and t3 were in different seconds.
In these tests the PHC was set to a time a few hundred seconds after zero.
With a PHC set to the current time,
the time in nanoseconds multiplied by 65536 is too large for a 64-bit field.
What the PHY does then is not known.

### Transmit timestamp store

The PHY stores the transmit timestamps it captures until software reads them.
Bit 1 of INTR_STATUS is set when a timestamp is waiting.
To read one,
write 1 (bit 0) to TS_READ_CTRL,
read TS_REG_0..3 and TS_INFO_0..1,
then write 2 (bit 1) and then 0 to TS_READ_CTRL.
TS_REG_0 and TS_REG_1 hold the nanoseconds and TS_REG_2 and TS_REG_3 the seconds,
each low half first.
TIMECODE_CTRL bit 0 selects this 32-bit seconds and 32-bit nanoseconds format for transmit;
bit 8 is the corresponding bit for receive.
TS_INFO_0 holds the sequenceId of the message.
In TS_INFO_1, bits 15:12 are the message type, and bit 11 is set for a transmitted message.
Software matches a timestamp to the message it sent by message type and sequenceId.

Timestamps are captured in transmit modes 1 and 3, as well as 0,
so one-step messages produce captures too.
How many timestamps the store holds,
and what happens when it is full,
are not known.

### Receive timestamp insertion

In receive mode 3 the PHY inserts the receive timestamp into the message,
as 4 bytes of seconds and then 4 bytes of nanoseconds, most significant byte first,
immediately after the 34-byte header.
Removing these 8 bytes restores the message as it was sent,
and the network stack then accepts it.
Whether the PHY also changes the IP or UDP lengths, the UDP checksum or the frame check sequence
has not been examined directly.

### Latency

The hardware does not correct timestamps for the PHY's ingress and egress latency.

## Not known

These questions are open.
Most of them can be answered by writing registers.

- What transmit mode 2, and receive modes 0 and 2, do.
- What clears bit 0 and bit 1 of INTR_STATUS.
- Whether the PHY holds more than one heartbeat timestamp,
  and what happens to an unread one at the next framesync.
- What HB_REG_4 holds, and whether anything records the source of a framesync.
- How many transmit timestamps the PHY stores.
- Whether SLICE_RX_EN clear also stops receive timestamp insertion.
- What TIME_SYNC and RX_TS_CAPTURE do.
- Whether writing the local time with NCO_TIME_2_CTRL bit 14 clear changes the frequency source.
- What the correctionField update does when the PHC holds the current time.
- The unit of the SYNC_OUT widths and interval, and whether SYNOUT_TS bits 3:0 matter.
- Which framesync source the CM4's SYNC_IN pin feeds.

## Sources

- Linux `drivers/net/phy/bcm-phy-ptp.c`, `bcm-phy-lib.c` and `broadcom.c`.
- The Raspberry Pi kernel's `drivers/net/phy/bcm-phy-ptp.c` and `include/linux/brcmphy.h`, for the PHY ID.
- OpenBCM SDK 6.5.27: `src/soc/phy/phy542xx.c`, `src/soc/phy/phy542xx_regdefs.h`,
  `include/bcm/port.h` and `include/shared/port.h`.
- The Raspberry Pi CM4 and CM5 datasheets, section 2.2 and the connector pinouts.
- Measurements on Raspberry Pi CM4 and CM5 boards with linuxptp 4.2 against an Intel I226,
  with packet captures at the I226 and register reads on the CM5.
