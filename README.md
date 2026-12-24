# AtlasOS-Redmi6

Experimental Arch Linux ARM and KDE Plasma Mobile project for Xiaomi Redmi 6 (cereus).

**Current stage — build tools only.** There is no bootable phone image yet. Do not flash the diagnostic archive to any partition.

## Run the ARM check

1. Open [Atlas Redmi 6 ARM check](https://github.com/sri-1-cloud/AtlasOS-Redmi6/actions/workflows/atlas-check.yml).
2. Select **Run workflow**, choose the main branch and start the run.
3. Open the run summary. After a successful run, download **atlas-cereus-check** under Artifacts within three days.

The Ubuntu runner cross-compiles a static ARMv7 program and executes it in QEMU. It then compresses the program into a CPIO archive, extracts it and compares the result byte for byte. The artifact includes the architecture report, test output and SHA256SUMS.

ARMv7 matches the stock MIUI kernel architecture. This check does not establish the final architecture for KDE or test physical hardware.

## Device milestones

- Verify the stock boot image layout and a recovery procedure for cereus.
- Test a minimal kernel and a USB shell before installing a root filesystem.
- Verify Wi-Fi, charging, thermal controls, display and touchscreen on hardware.
- Evaluate Arch Linux ARM package support and test Plasma Mobile.

Keep device identifiers, private backups and credentials out of this public repository.
