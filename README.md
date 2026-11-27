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

The PTP hardware has three parts.
The first is a clock,
which Broadcom calls the network synchronization engine (NSE).
Linux exposes it as a PTP hardware clock (PHC).
The second is packet processing,
which recognizes PTP event messages passing through the PHY in each direction,
timestamps them, and can modify them.
OpenBCM calls the packet processing for one port a slice.
The third is the synchronization interface,
which connects the clock to the SYNC_IN and SYNC_OUT pins
and to events triggered by software.
The processor reaches all of them through MDIO register accesses,
separately from the packets, which pass between the PHY and the MAC.

```mermaid
flowchart LR
    MAC[Ethernet MAC] <-->|packets| PKT
    subgraph PHY[BCM54210PE]
        PKT[Packet processing:<br>parser, editor,<br>transmit timestamp store]
        NSE[Clock:<br>NCO, timecode, local time,<br>shadow registers]
        SYN[Synchronization interface:<br>framesync, heartbeat capture,<br>pulse output]
        NSE -->|time| PKT
        NSE <--> SYN
    end
    PKT <-->|line signals| CABLE[Ethernet cable]
    SYN <--> PINS[SYNC_IN, SYNC_OUT pins]
    CPU[Processor] -->|MDIO| PHY
```

The PHY recognizes the four PTP event messages:
Sync, Delay_Req, Pdelay_Req and Pdelay_Resp.
OpenBCM's documentation of related PHYs says that PTP can be recognized
directly in Ethernet frames and in UDP over IPv4 or IPv6.
On the CM4, the PHY was measured with PTP over L2 and over UDP on IPv4 and IPv6.

## PTP hardware clock

### Frequency

The clock is driven by a numerically controlled oscillator (NCO).
On each tick of a 125 MHz reference clock, the NCO adds an increment to the time.
The nominal increment is 8 ns,
written to NCO_FREQ_MSB and NCO_FREQ_LSB as 8 << 28 (0x80000000).
A larger value makes the clock run faster.
The Linux driver adjusts the frequency by changing this value.
Bit 14 of NCO_TIME_2_CTRL (FREQ_MDIO_SEL) selects the value written over MDIO
as the source of the frequency.
OpenBCM's register definitions for related PHYs show that the frequency
can instead come from an internal digital phase-locked loop.

Bits 15:14 of NSE_CTRL select the global mode of the clock.
OpenBCM names three modes:
free-running, synchronized from SYNC_IN, and CPU-controlled framesync.
The Linux driver sets both bits.

### Time formats

The clock keeps time in two forms.
The timecode is 48 bits of seconds and 32 bits of nanoseconds,
loaded through TIME_CODE_0..4.
The local time is a binary count of nanoseconds.
NCO_TIME_0..2 load bits 47:4 of it, so a loaded value has a granularity of 16 ns.
The Linux driver loads both forms together when it sets the time.
It also uses the local time for the target time of a SYNC_OUT pulse.

Timestamps of packets and of framesync events are read as
32 bits of seconds and 32 bits of nanoseconds.
TIMECODE_CTRL and DPLL_SELECT select this format;
the driver sets both at initialization.

| Form | Layout |
| --- | --- |
| Timecode load (TIME_CODE_0..4) | 48 bits of seconds, 32 bits of nanoseconds |
| Local time load (NCO_TIME_0..2) | bits 47:4 of a nanosecond count |
| Packet and heartbeat timestamps, as the driver sets them | 32 bits of seconds, 32 bits of nanoseconds |
| Receive timestamp inserted in a message (receive mode 3) | 4 bytes of seconds, 4 bytes of nanoseconds |

OpenBCM also describes a 48-bit binary capture form for related PHYs.
The 16 ns granularity of the local time load does not apply to timestamps.

### Framesync

A framesync is a single instant at which the clock acts on settings
that software has prepared in advance.
It is the clock's way of making something happen at a precise time,
rather than at whatever time an MDIO write happens to arrive.
A framesync does two things, each of which software enables separately:
it can load new settings into the clock,
and it can capture the current time.
It has nothing to do with packets,
and it can happen with no Ethernet traffic.

A framesync is triggered by an event from a source that software selects.
Bits 5:2 of NSE_CTRL select the sources.
OpenBCM lists four:

| Source | Event |
| --- | --- |
| SYNC_IN0 | a long pulse on the SYNC_IN0 pin |
| SYNC_IN1 | an edge on SYNC_IN1, which can share the SYNC_OUT pin |
| SYNC_OUT | the PHY's own SYNC_OUT event |
| CPU | a write to NSE_CTRL by software |

The Linux driver uses the CPU source (bit 5, NSE_CPU_FRAMESYNC)
and SYNC_IN1 (bit 3, NSE_SYNC1_FRAMESYNC).
A software framesync needs a 0 to 1 transition of bit 5.

#### Loading settings

Setting the time or the frequency takes several 16-bit register writes.
If each write took effect at once,
the clock would run for a while with a mixture of old and new values.
Instead, the writes go into shadow registers,
and the clock keeps running on its active values.
SHADOW_LOAD selects which groups of shadow values are to be loaded:
time code, local time, frequency, SYNC_OUT settings.
At the next framesync, the selected groups become active together.
With SYNC_IN as the source,
this lets a new time take effect exactly at an external pulse,
such as a PPS edge.

```mermaid
sequenceDiagram
    participant SW as Software
    participant SH as Shadow registers
    participant ACT as Clock (active state)
    SW->>SH: write new time and frequency (several 16-bit writes)
    SW->>SH: SHADOW_LOAD: select which groups to load
    SW->>ACT: framesync (NSE_CTRL, or SYNC_IN edge)
    SH->>ACT: selected values take effect together
    ACT-->>SW: heartbeat timestamp of the framesync, if enabled
```

#### Capturing the time

A framesync can also capture the time at which it happened.
This is the heartbeat timestamp,
enabled by bit 13 of NSE_CTRL (NSE_CAPTURE_EN)
and read through HB_REG_0..4.
The Linux driver reads the clock this way:
it triggers a framesync from software and reads the heartbeat timestamp.
An edge on SYNC_IN captures the time in the same way,
and the driver uses this for external timestamps (EXTTS).

Heartbeat timestamps and packet timestamps are stored separately,
with separate read sequences.
Bit 0 of INTR_STATUS (INTC_FSYNC) is set when a heartbeat timestamp is waiting,
and bit 1 (INTC_SOP) when a packet timestamp is.

## External timestamps

The PHY timestamps an edge on a SYNC_IN input using a framesync with capture enabled.
The edge triggers a framesync,
and the framesync captures the time as a heartbeat timestamp.
Linux calls this an external timestamp (EXTTS).

To enable it, the Linux driver selects SYNC_IN1 as the framesync source (NSE_CTRL bit 3)
and enables capture (bit 13).
SYNC_IN1 is the input that shares the SYNC_OUT pin,
so the driver offers a single pin, named SYNC_OUT,
which can be used for either external timestamps or periodic output, but not both at once.
SYNC_IN_DIVIDER is set to 1, so every edge causes a framesync.
The driver supports rising edges only.

The PHY holds one heartbeat timestamp at a time,
and sets bit 0 of INTR_STATUS (INTC_FSYNC) when it has one.
The Linux driver does not use an interrupt for this:
it polls INTR_STATUS every 250 ms,
and reads the timestamp through HB_REG_0..3 between a start and an end write to HB_STAT_CTRL,
in the same way as a packet timestamp.
So it reports at most one edge per poll,
which is enough for a PPS input.
What the PHY does with a second edge before the first timestamp is read is not known.

A framesync from SYNC_IN also loads any shadow values that software has selected.

Reading the clock and external timestamps share the heartbeat capture.
While the Linux driver reads the clock,
it turns off the SYNC_IN source,
so an edge that arrives in that window is not timestamped.

On the CM4, SYNC_IN and SYNC_OUT are pins 16 and 18 of the module connector.
On the CM5, pin 16 is no longer SYNC_IN,
and pin 18, SYNC_OUT, can be configured as an input.
The Linux driver uses pin 18 on both,
since it is the pin that SYNC_IN1 shares with SYNC_OUT.

## Periodic output

The PHY generates pulses on SYNC_OUT from its clock.
Linux calls this periodic output (PEROUT).
The output is driven by comparing the clock's local time with a target time:
when the local time reaches the target, the PHY starts a pulse.
Software sets up the pulse in advance,
so the timing of the edge does not depend on when software runs.

NSE_CTRL bits 1:0 select the output mode.
OpenBCM names four:

| Mode | Output |
| --- | --- |
| Disabled | nothing |
| One-shot | one pulse, when the local time reaches the target |
| Pulse train | pulses repeating at a fixed interval |
| Pulse train with sync | a pulse train combined with a one-shot pulse |

The target time is in SYNOUT_TS_0..2, as a local time:
48 bits of nanoseconds, of which bits 47:4 are used,
so a target has a granularity of 16 ns.
SYNC_OUT_0..2 hold the interval of a pulse train and two pulse widths:

| Field | Bits | Registers |
| --- | --- | --- |
| Interval | 30 | SYNC_OUT_0 bits 15:0, SYNC_OUT_1 bits 13:0 |
| Pulse 1 width | 9 | SYNC_OUT_1 bits 15:14, SYNC_OUT_2 bits 6:0 |
| Pulse 2 width | 9 | SYNC_OUT_2 bits 15:7 |

OpenBCM's API describes these lengths in nanoseconds.
The Linux driver writes them in units of 8 ns,
so the longest pulse is 511 x 8 ns, about 4.1 us,
and the longest interval about 8.6 s.
Like the other clock settings, the target, widths and interval are written to shadow registers,
and take effect at a framesync
with the SYNC_OUT group selected in SHADOW_LOAD.

The Linux driver supports only a pulse per second,
and does not use the pulse train mode.
It writes the same width to both width fields,
by default the longest, 4.1 us.
For each pulse, it reads the clock,
sets the target to the start of the next second
(or the one after, if the next is less than 1 ms away),
selects the SYNC_OUT group in SHADOW_LOAD,
and triggers a software framesync with one-shot mode enabled.
It runs again about 1 ms after that second starts,
and sets up the following one in the same way.

## Packet timestamping

### Enabling

SLICE_CTRL enables packet processing:
bit 0 (SLICE_TX_EN) for transmitted messages and bit 8 (SLICE_RX_EN) for received ones.
TX_TS_CAPTURE enables capture of transmit timestamps,
and TIME_SYNC bit 0 enables timestamp capture as a whole.

With SLICE_RX_EN clear, received messages are not processed.
This was measured with one-step P2P (described below):
when SLICE_RX_EN was cleared, the PHY stopped updating received Pdelay_Req,
while it went on updating transmitted Pdelay_Resp.

### Modes

TX_EVENT_MODE and RX_EVENT_MODE each have a 2-bit mode for each event message type,
at bits 1:0 for Sync, 3:2 for Delay_Req, 5:4 for Pdelay_Req and 7:6 for Pdelay_Resp.
The upper byte has the same fields for a second set of messages,
which the Linux driver calls the CPU side and does not use.

The names in the table are the Linux driver's.
OpenBCM numbers the transmit modes the same way for all the related PHYs it supports:
0 none, 1 update correctionField, 2 replace correctionField and origin timestamp,
3 capture timestamp.
Its receive modes are 0 none, 1 update correctionField, 2 insert timestamp,
and 3 insert delay time.
On this PHY, receive mode 3 inserts the receive timestamp.
The descriptions are what was measured on the CM4,
except where they say otherwise.

Two PTP terms are needed to read the table.
The correctionField is a 64-bit field in every PTP header,
holding nanoseconds multiplied by 65536,
which carries corrections to be added to the timestamps in the message.
In two-step operation, software sends an event message,
gets its transmit timestamp afterwards, and sends it in a second message.
In one-step operation, the hardware puts the timing information
into the event message itself as it is sent.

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

| Mode | Transmit | Receive |
| --- | --- | --- |
| 0 | The message is sent unchanged. The transmit timestamp is still captured. | Not measured. |
| 1 (UPDATE_CF) | The transmit time is added to the correctionField. The UDP checksum is updated to match. The transmit timestamp is still captured. | The receive time is subtracted from the correctionField. No timestamp is inserted. The UDP checksum is updated to match. |
| 2 (REPLACE_TS_CF on transmit, INSERT_TS_48 on receive) | Not measured. | Not measured. |
| 3 (REPLACE_TS on transmit, INSERT_TS_64 on receive) | The transmit timestamp is captured and also written into bytes 34-43 of the message, the originTimestamp field of Sync and Delay_Req. The UDP checksum is set to zero. | An 8-byte receive timestamp is inserted after the PTP header. |

The receive half of mode 1 was not observed directly.
What was measured is that with Pdelay_Req in receive mode 1 and Pdelay_Resp in transmit mode 1,
the correctionField of the Pdelay_Resp increases by the time between receiving the Pdelay_Req and sending the Pdelay_Resp.
This is what one-step P2P needs:
software copies the correctionField of the Pdelay_Req into the Pdelay_Resp.
The result was correct when the second changed between the two,
so the subtraction and addition use the full time, not just the nanoseconds.

In mode 3 the transmit time was seen in bytes 34-43 of Sync and of Pdelay_Resp.
In a two-step Pdelay_Resp these bytes are requestReceiptTimestamp,
so mode 3 overwrites it with the transmit time.

Setting the UDP checksum to zero is allowed with IPv4 but not with IPv6.
A receiver drops a UDP over IPv6 packet with a zero checksum.
So a message sent in transmit mode 3 cannot be received over UDPv6.

### Transmit timestamps

Captured transmit timestamps are held in the PHY until software reads them.
Bit 1 of INTR_STATUS (INTC_SOP) is set while a captured timestamp is waiting.
To read one, write 1 to TS_READ_CTRL, read the four TS_REG registers and the two TS_INFO registers,
then write 2 and then 0 to TS_READ_CTRL.
TS_REG_0 and TS_REG_1 hold the nanoseconds, low half first,
and TS_REG_2 and TS_REG_3 the seconds.
TS_INFO_0 holds the sequenceId of the message.
In TS_INFO_1, bits 15:12 are the message type and bit 11 is set for a transmitted message.
Software matches a captured timestamp to the message it sent by message type and sequenceId.

### Receive timestamps

In receive mode 3 the PHY inserts the receive timestamp into the message itself,
as 4 bytes of seconds followed by 4 bytes of nanoseconds,
immediately after the 34-byte PTP header.
The Linux driver reads the timestamp from there,
then removes the 8 bytes, so that software sees the message as it was sent.

### Timestamp latency

At 1 Gb/s, receive timestamps are about 288 ns later than transmit timestamps,
relative to the time the message passes the wire.
Over a direct cable of under a metre to an Intel I226,
a CM4 or CM5 measures a path delay of 138-143 ns instead of a few nanoseconds.
With `ingressLatency 288` in ptp4l, the path delay is -3 to 0 ns.
The I226 itself measures -3 ns to another I226.

Path delay shows only the difference between receive and transmit latency.
To find which side the error is on,
a test kernel on a CM5 corrected the timestamps in the driver,
by 288 ns on receive or by 288 ns on transmit.
Both gave a path delay of -3 ns.
But a GNSS PPS, timestamped by the PHY's clock, moved by +159 ns with the receive correction
and by -125 ns with the transmit correction.
A pure receive error predicts +144 and -144.
So the error is on receive.

The PHY has registers that OpenBCM describes as transmit and receive timestamp offsets,
at expansion addresses 0x0834/0x0835 and 0x0844/0x0845,
and a receive link delay at 0x0824/0x0825.
Writing them had no effect on the timestamps Linux uses.

## Register access

The PTP registers are in the PHY's expansion register space.
To access one, write its address to MDIO register 0x17,
then read or write its value through MDIO register 0x15.
All registers are 16 bits wide.
Larger values are spread over several registers.

OpenBCM accesses the same registers through a different mechanism, called RDB.
Its addresses for them are of the form 0xAxx rather than 0x08xx.
For example, TX_TS_CAPTURE is expansion register 0x0821 in Linux and RDB register 0xA21 in OpenBCM.

The register names below are those used by the Linux driver.

| Function | Registers | Expansion address |
| --- | --- | --- |
| Enable packet processing in each direction | SLICE_CTRL | 0x0810 |
| Select the mode for each transmitted event message type | TX_EVENT_MODE | 0x0811 |
| Select the mode for each received event message type | RX_EVENT_MODE | 0x0819 |
| Enable capture of transmit and receive timestamps | TX_TS_CAPTURE, RX_TS_CAPTURE | 0x0821, 0x0822 |
| Load the time in seconds and nanoseconds | TIME_CODE_0..4 | 0x0854..0x0858 |
| Select the heartbeat timestamp format | DPLL_SELECT | 0x085B |
| Select values to load on a framesync | SHADOW_CTRL, SHADOW_LOAD | 0x085C, 0x085D |
| Interrupt mask and status | INTR_MASK, INTR_STATUS | 0x085E, 0x085F |
| Clock frequency | NCO_FREQ_LSB, NCO_FREQ_MSB | 0x0873, 0x0874 |
| Load the local time; frequency source | NCO_TIME_0, NCO_TIME_1, NCO_TIME_2_CTRL | 0x0875..0x0877 |
| SYNC_OUT pulse width and interval | SYNC_OUT_0..2 | 0x0878..0x087A |
| SYNC_IN divider | SYNC_IN_DIVIDER | 0x087B |
| SYNC_OUT target time | SYNOUT_TS_0..2 | 0x087C..0x087E |
| Clock mode, framesync sources, capture, SYNC_OUT | NSE_CTRL | 0x087F |
| Read a packet timestamp | TS_READ_CTRL, TS_REG_0..3, TS_INFO_0..1 | 0x0885, 0x0889..0x088B, 0x08C4, 0x088C..0x088D |
| Read a heartbeat timestamp | HB_STAT_CTRL, HB_REG_0..4 | 0x088E, 0x0886..0x0888, 0x08EC..0x08ED |
| Timestamp format for packets | TIMECODE_CTRL | 0x08C3 |
| Enable timestamp capture | TIME_SYNC | 0x0FF5 |

## Sources

- Linux `drivers/net/phy/bcm-phy-ptp.c` and `drivers/net/phy/bcm-phy-lib.c`.
- OpenBCM SDK 6.5.27: `src/soc/phy/phy542xx.c`, `src/soc/phy/phy542xx_regdefs.h` and `include/bcm/port.h`.
- Figure 7 on page 26 of the BCM54285 datasheet, which shows the block diagram of a related design.
- The Raspberry Pi CM4 and CM5 datasheets, section 2.2.
- The Raspberry Pi kernel's `drivers/net/phy/broadcom.c` and `bcm-phy-ptp.c`, for the PHY ID.
- Measurements on Raspberry Pi CM4 and CM5 boards with linuxptp 4.2 against an Intel I226,
  with packet captures at the I226.
