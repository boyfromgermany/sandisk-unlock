# SanDisk Extreme Portable SSD V2 (4TB) — SN730E, SN850XE & ASM2362

Research notes and Linux procedures for the 4TB SanDisk Extreme Portable SSD V2 (`SDSSDE61-4T00`, USB ID `0781:55ae`). This document combines the original SN730E/ASM2362 investigation with additional findings from a SanDisk enclosure using the newer `E8_85` bridge firmware and a directly tested WD_BLACK SN850XE.

The two SSD/firmware combinations are related, but their results should not be assumed to be interchangeable:

- **SN730E / bridge firmware `181206_81_E3_7F`:** original research into the ASM2362 firmware's power-budget selection and WD-specific NVMe commands.
- **SN850XE / bridge firmware `181206_81_E8_85`:** additional analysis of the updater's power-configuration resources and direct NVMe tests on the SN850XE.

> **Disclaimer:** Use at your own risk. Back up important data before sending vendor-specific NVMe commands or flashing bridge firmware. The `0xFD` and `0xFE` commands described here are vendor-specific, not standard NVMe power-management commands. No proprietary SanDisk or ASMedia firmware binaries are included.

---

## Hardware architecture

### V1 — SN730E

| Component | Details |
|---|---|
| Product | SanDisk Extreme Portable SSD V2, 4TB |
| Product number | `SDSSDE61-4T00` |
| USB VID:PID | `0781:55ae` |
| USB-to-NVMe bridge | ASMedia `ASM2362` |
| Internal SSD | Western Digital `SN730E`, 4TB |
| SSD firmware | `11E25100` |
| Stock bridge firmware | `181206_81_E3_7F` |
| USB interface | USB 3.2 Gen 2, 10 Gbps |

### V2 — SN850XE

| Component | Details |
|---|---|
| Product | SanDisk Extreme Portable SSD V2, 4TB |
| Product number | `SDSSDE61-4T00` |
| USB VID:PID | `0781:55ae` |
| USB-to-NVMe bridge | ASMedia `ASM2362` |
| Internal SSD | WD_BLACK `SN850XE`, 4TB |
| SSD firmware | `624131EX` |
| Stock bridge firmware | `181206_81_E8_85` |
| USB interface | USB 3.2 Gen 2, 10 Gbps |

The ASM2362 identification on the V2 board was physically confirmed. The enclosure reported the SanDisk vendor/product identification and SCSI product revision `8055`. The latter is a SCSI product revision, not the bridge firmware version.

---

## 1. Original SN730E research — power-profile mechanism

The original investigation compared SanDisk's stock ASM2362 firmware (`181206_81_E3_7F`) with generic ASMedia firmware (`210527_81_00_00`). The stock firmware contains additional logic for selecting power-budget values and sending WD-specific NVMe Admin commands to the attached SSD.

According to the original firmware analysis, the relevant sequence is:

1. The bridge initializes the NVMe controller and sends standard NVMe configuration commands.
2. It selects a power-budget configuration based on USB connection conditions.
3. It loads the selected values into ASM2362 XRAM, including the table at `0x031D`.
4. It sends vendor-specific NVMe Admin commands `0xFD` and `0xFE` to the SSD.

The original analysis identifies related logic involving XRAM address `0x0BC7` and USB-speed/current checks around `0x90E5`.

### SN730E modes reported by the original analysis

| Mode | `CDW11` for `CDW10=0x01` | `CDW11` for `CDW10=0x02` | Description reported in the original research |
|---|---:|---:|---|
| Mode 0 | `0x00` | `0x00` | USB 2.0 / low-power state |
| Mode 1 | `0x14` | `0x10` | USB 3.x, intermediate budget |
| Mode 2 | `0x22` | `0x18` | USB-C, higher power budget |

The original investigation also identified higher values in disabled or special table entries:

| Candidate tier | `CDW11` for `CDW10=0x01` | `CDW11` for `CDW10=0x02` |
|---|---:|---:|
| Mid | `0x40` | `0x1C` |
| High | `0x60` | `0x29` |
| Max | `0x80` | `0x36` |

These values provided useful leads for the later SN850XE tests. Their presence in the SN730E firmware analysis does not prove that they are selectable profiles, or have identical effects, on every WD SSD.

---

## 2. Additional findings — SN850XE and bridge firmware `E8_85`

The SN850XE enclosure uses the newer ASM2362 firmware branch:

```text
181206_81_E8_85
```

The version was identified from the SanDisk enclosure. The following files were extracted and inspected:

| File | Size | Finding |
|---|---:|---|
| `asm2362_config.bin` | 128 bytes | SanDisk bridge configuration data |
| `asm2362_ver.bin` | 6 bytes | Version bytes: `18 12 06 81 E8 85` |
| `AS_PCIE_181206_81_E8_85.bin` | 65,368 bytes | Firmware payload |
| `asm2362_flash_128k.bin` | 131,072 bytes | 128 KiB flash dump |

The firmware payload was found inside the flash dump at offset `0x82`; the configuration block is at offset `0x00`.

### Updater and DLL observations

The SanDisk updater contains references to the ASM2362 power-configuration interface, including:

- `SCSI2362_FactoryConfigure_PowerConfigRead`
- `SCSI2362_FactoryConfigure_PowerConfigWrite`
- `PowerConfiguration.cfg`
- `AsmtUSBLib_NVME_SpeedMode`

These names indicate that the updater/DLL includes power-configuration and NVMe speed-mode functionality. They do not, by themselves, document the complete command semantics or prove how the E8_85 bridge applies a particular setting to an attached SSD.

### Power configuration A

The updater contains a configuration matching the VPD `0xF0` data read from the ASM2362 adapter. Its explicit numbered entries are:

| Profile ID | `CDW11` for `CDW10=0x01` | `CDW11` for `CDW10=0x02` |
|---|---:|---:|
| 0 | `0x05` | `0x00` |
| 1 | `0x10` | `0x0B` |
| 2 | `0x14` | `0x0F` |

The same configuration also contains entries using selector `0xFF`, including these value pairs:

| First value | Second value |
|---:|---:|
| `0x40` | `0x1C` |
| `0x60` | `0x29` |
| `0x80` | `0x36` |

These values overlap with the higher tiers identified in the original SN730E research.

**Important:** The `0xFF` entries must not automatically be interpreted as additional numbered profiles. Their exact meaning in the E8_85 implementation has not been fully reverse-engineered. The values were treated as test candidates, not as confirmed official SN850XE modes.

### Power configuration B

A second configuration resource was also found in the updater:

| Profile ID | First parameter | Second parameter |
|---|---:|---:|
| 0 | `0x05` | `0x00` |
| 1 | `0x0C` | `0x05` |
| 2 | `0x1E` | `0x19` |
| 3 | `0x1E` | `0x19` |
| 4 | `0x29` | `0x1C` |

The available evidence does not establish that configuration B is used by the E8_85 enclosure.

### VPD read and limitation

The bridge's VPD page `0xF0` was read using `sg3_utils`:

```bash
sg_vpd --page=0xf0 --hex /dev/sg2
```

The returned data matched configuration A.

---

## 3. Direct NVMe testing — SN850XE

The SN850XE was tested directly through its PCIe interface, without the ASM2362 enclosure. 

| Property | Test system |
|---|---|
| NVMe controller | `/dev/nvme1` |
| Namespace | `/dev/nvme1n1` |
| Model | WD_BLACK SN850XE 4000GB |
| SSD firmware | `624131EX` |
| PCIe link | 8 GT/s x4 (PCIe Gen 3 x4) |

The commands below were sent directly to the NVMe controller. They were not sent through the USB bridge.

### Command sequence

For each candidate pair, the same four-command sequence was used. `FIRST` and `SECOND` represent the two candidate values:

```bash
nvme admin-passthru /dev/nvme1 --opcode=0xfd --cdw10=0x01 --cdw11=FIRST
nvme admin-passthru /dev/nvme1 --opcode=0xfe --cdw10=0x01 --cdw11=0x00

nvme admin-passthru /dev/nvme1 --opcode=0xfd --cdw10=0x02 --cdw11=SECOND
nvme admin-passthru /dev/nvme1 --opcode=0xfe --cdw10=0x02 --cdw11=0x00
```

These are WD-specific vendor commands, not standard NVMe power-state commands. 
Their exact semantics are not documented here. Use the correct controller path for the target system; do not blindly apply them to unrelated NVMe devices.

### Explicit configuration A profile tests

The three numbered configuration A profiles were tested directly on the SN850XE:

| Profile ID | Parameter pair | Sequential read |
|---|---|---:|
| Stock | `??` | ~300 MiB/s |
| 0 | `0x05 / 0x00` | ~60 MB/s |
| 1 | `0x10 / 0x0B` | 2,854 MiB/s (~2,993 MB/s) |
| 2 | `0x14 / 0x0F` | 3,226 MiB/s (~3,383 MB/s) |


### Additional candidate tests

The higher values found in the E8_85 configuration and in the original SN730E research were also tested directly on the SN850XE:

| Candidate | Parameter pair | Sequential read result |
|---|---|---:|
| 3 | `0x40 / 0x1C` | ~3,500 MiB/s |
| 4 | `0x60 / 0x29` | ~3,500 MiB/s |

### Benchmark notes
- Testing was performed over PCIe Gen 3 x4, not over the ASM2362 USB connection.
- No controlled power-consumption or temperature comparison was recorded.
- The results do not establish whether higher parameter values increase SSD power consumption or temperature.

The practical result is that profile 1 already provides substantial throughput, while profile 2 and the two additional candidates approach the throughput limit observed on this test platform.

### Example commands

**Configuration A, profile 1 (`0x10 / 0x0B`):**

```bash
sudo nvme admin-passthru /dev/nvme1 --opcode=0xfd --cdw10=0x01 --cdw11=0x10
sudo nvme admin-passthru /dev/nvme1 --opcode=0xfe --cdw10=0x01 --cdw11=0x00
sudo nvme admin-passthru /dev/nvme1 --opcode=0xfd --cdw10=0x02 --cdw11=0x0B
sudo nvme admin-passthru /dev/nvme1 --opcode=0xfe --cdw10=0x02 --cdw11=0x00
```

---

## 4. Dumping and restoring stock SanDisk ASM2362 firmware

This section describes the bridge recovery workflow. If a SanDisk Extreme ASM2362 enclosure was previously flashed with generic ASMedia firmware and a stock enclosure is available, the original bridge firmware may be dumped over USB on Linux.

### Dump from a stock enclosure

Requirements:

- Linux
- `sg3_utils` (including `sg_raw`)
- Python 3

Run:

```bash
sudo ./scripts/dump_asm2362.sh /dev/sdX
```

The script performs read-only ASMedia vendor SCSI reads:

| Command | Purpose |
|---|---|
| `0xE0` | Reads the 128-byte configuration block (`0x00`–`0x7F`) |
| `0xE2` | Reads the 128 KiB SPI flash (`0x0000`–`0x1FFFF`) |
| `0xE4` | Reads the six-byte live firmware version from XRAM |

The extraction process removes the SPI header and trailing checksum data to produce an MPTool-ready firmware payload. The firmware version is identified from the six-byte version field, for example:

```text
18 12 06 81 E8 85
```

### Flash onto the enclosure

On Windows:

1. Open a compatible ASMedia ASM2360/ASM2362 MPTool as Administrator.
2. Unlock the configuration interface if required.
3. Select the extracted firmware payload.
4. Configure the SanDisk identification fields:

   | Setting | Value |
   |---|---|
   | VID | `0781` |
   | PID | `55AE` |
   | Vendor | `SanDisk` |
   | Product | `SanDisk Extreme 55AE` |
   | SCSI Product | `Extreme 55AE` |

5. Start the flash operation and wait for the tool to report success.
6. Unplug and reconnect the enclosure.

Verify MPTool and firmware compatibility before flashing. Firmware from one ASM2362 enclosure should not be assumed to work with every ASM2362 device.

### Capacity and GPT caveat

The original SanDisk firmware may reserve an area at the end of the drive for virtual CD / SES functionality. The original investigation observed a difference between the capacity exposed under stock SanDisk firmware and generic firmware.

If the final partition extends into an area that becomes reserved after restoring stock firmware, it may appear as unallocated space. **Do not initialize or format the disk if the data needs to be preserved.** Back up important data and verify the actual last usable LBA and partition layout before changing firmware.

---

## Results and limitations

### Confirmed in the documented tests

- The SanDisk enclosure uses an ASMedia ASM2362 bridge.
- The newer bridge firmware was identified as `181206_81_E8_85`.
- The SN850XE was tested directly over PCIe using WD-specific NVMe Admin commands `0xFD` and `0xFE`.
- The tested SN850XE showed materially different sequential performance across the tested parameter pairs.
- The additional candidates `40/1C` and `60/29` reached approximately 3,500 MiB/s in the tested setup.

### Not established

- The complete meaning of every `0xFF` configuration entry in E8_85.
- Whether `0x80 / 0x36` is accepted or useful on the SN850XE.
- Whether the additional parameter pairs represent power budgets, performance limits or another internal mechanism in this firmware branch.
- Whether SSD temperature or power consumption changes materially between settings.
- Whether the settings persist across a power cycle.
- Whether the original SN850XE inside the enclosure uses the same profile-selection behavior as the directly attached drive.

### Summary

The original SN730E research describes how the ASM2362 firmware selects values and sends WD-specific NVMe commands. The additional SN850XE tests show that the same command opcodes can also influence performance on a directly attached SN850XE using firmware `624131EX`.

On the tested PCIe Gen 3 x4 system, sequential reads measured 2,854 MiB/s with `10/0B`, 3,226 MiB/s with `14/0F`, and approximately 3,500 MiB/s with both `40/1C` and `60/29`. These results are experimental and should be treated as device- and firmware-specific until independently reproduced.
