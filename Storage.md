# Storage Settings

Storage Settings provides tools for managing the system's primary SD card and optional secondary SD card.

## Enable SD2

Enables support for a secondary SD card.

When enabled, compatible systems and ROMs can be assigned to the second SD card, freeing space on the primary SD card.

The operation is idempotent. It can be run as often as necessary.

## Reassign to SD1

Moves systems (consoles) assigned to SD2 back to the primary SD card (SD1).

Systems can be reassigned manually or automatically.

## Scan and Repair

Scans the SD cards for filesystem errors using `fsck.fat` or `btrfs scrub` and attempts to repair them.

The tool checks the relevant partitions on SD1 and SD2 and records scan results in:

- `/home/ark/sd_scan.log`
- `/boot/sd2_scan.log`