# BCM54210PE PTP hardware

The Raspberry Pi CM4 and CM5 both use the Broadcom BCM54210PE as their Ethernet PHY.
The BCM54210PE supports IEEE 1588 (PTP).

Broadcom has not published a datasheet for the BCM54210PE.
This document is an attempt to describe how its PTP hardware works without one.
It is reverse-engineered from three sources:
the Linux driver;
Broadcom's OpenBCM SDK, which supports related PHYs;
and measurements on CM4 and CM5 boards.

Linux does not have a separate entry for the BCM54210PE.
It identifies the chip by its PHY ID, 0x600d84a2, as a BCM54210E,
and the bcm-phy-ptp driver handles its PTP hardware.

The document was written by an AI coding assistant, working from these sources under my direction.
