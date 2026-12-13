# Upstream provenance and integrity

This repository contains a copy of the **USBSerial** library shipped with the
Energia MSP430 core, extracted from the PlatformIO `framework-energiamsp430`
package.

| Field | Value |
|---|---|
| Package | `framework-energiamsp430` |
| Version | `1.10810.210219` |
| Original path | `libraries/USBSerial` |
| Original project | https://github.com/energia/msp430-lg-core |
| Alternative source | https://github.com/energia/Energia (`hardware/msp430/libraries/USBSerial`) |
| Tag of the unmodified copy | `upstream-1.10810.210219` |
| Import commit | first commit of this repository |

## State of tag `upstream-1.10810.210219`

The tag holds a **byte-for-byte** copy of upstream: no file has been modified,
added or removed. It contains exactly the 27 library files plus
`.gitattributes`, which is required for a checkout of the tag to preserve the
original line endings. The license files and this document are added by the
next commit and are not part of the library.

## Verification

```bash
# the checksums of the files must match the table below
git checkout upstream-1.10810.210219
sha256sum <file>
```

## SHA-256 of the 27 original files

| File | SHA-256 |
|---|---|
| `defMSP430USB.h` | `84ae25216f6586fb55b1fa1bbf1a13cba5746ab51fb2325bd727be489adc59e8` |
| `descriptors.c` | `eb465c90c47049156ea18ec7431fe6ae086234803fcb57b61c648c702fd3ed7e` |
| `descriptors.h` | `2e4ce959cd221df306ae7e8b5a7483b1252ece44e6a675a2a65496436a169fcf` |
| `device.h` | `27e7524e1e60136ab37185c4f5dc8200999006c442c23314b0dbb98f3d26df6e` |
| `dma.c` | `21f3e5702daf8e7426278f97ee7fb486ceee067a0d2a15348d3511f8795e8241` |
| `examples/USBSerialExample/USBSerialExample.ino` | `b7394c195c4981defeaa0ea2c3b4112bacf0d80674f3d92cc016b6d91d3bd4aa` |
| `examples/USBSerialExample2/USBSerialExample2.ino` | `f599d83c03912c56db2790b2a4e52424bb05c17f77bca2276becc4b36af848ae` |
| `HAL_MACROS.h` | `6d654c417f9b12df87ca44e985cbb5c6555163ef97286870c0edf4e2918b1c94` |
| `HAL_TLV.c` | `b278d47da11fa6a38d5a9a22e6c63856ea0abbcd794c46fb2286e6af40c0c63d` |
| `HAL_TLV.h` | `a04c79f91e9c8349caa1a191622361cf857f4f4705af41a5e4491d4bc045cf71` |
| `HAL_UCS.c` | `4782fef4c9e650157c9d5432bdf167d1fa105f582d90ac00ff9ab0a98594bf0c` |
| `HAL_UCS.h` | `2a7aeb6a8f727101a0e040463287f3c90ea92919dc83f938041279a486751560` |
| `keywords.txt` | `ada626af207c13224ebe1a3c6c8765c8c1a707f707cc48cb746306acfd0a5a22` |
| `library.properties` | `7d748b555e181a8646d74315c274736b67f17f5866d0ff89f67fb9ed1cf67067` |
| `types.h` | `0c1cd865031efff40d57f7cc3f1868f2404e2970186d66fa8ad1c8adcd1cb8e4` |
| `usb.c` | `14784b9c022e3df3b501dee675fa9774b1ae0a5a33f61b9325c3683275b48d7c` |
| `usb.h` | `3415f0481a9191c7fbaa6192593cac1e445a75b6d0e459512bc0a67be3aaac62` |
| `USB_config/1CDC_descTool.inf` | `79483c64e31963ffb6ef4a3cf2c9a3fc9bb9a7b27080041c7efa4e622e2405ce` |
| `UsbCdc.c` | `2a38928cb1beea98a518674e2cfe27cc5f5dabad3e30a19468764667de1e7d2f` |
| `UsbCdc.h` | `5f95eac957c037aebacfe981ac97772c46a567d23432f7c46ee733a9e3ed5e5f` |
| `usbConstructs.c` | `2b69cd1b1a20b1ae78254718cb240e7a92477f28314bb604fc4e4a660adccf73` |
| `usbConstructs.h` | `0a12facff54125f14b6339ff42a076c9876e51a6d1cc3b01beafcac0f2611467` |
| `usbEventHandling.c` | `d41f48bfe75d5bc745ccf1e05d6297baf151f10d32a693f1d7eebab2498d4832` |
| `UsbIsr.c` | `61d43d6fa7b88dff927e858bd0e4810c23648702bebabeab660ea866aaea5e79` |
| `UsbIsr.h` | `6a1621a3e89507afbe3e1645e1ec9abe542eaacd20e0400b2ba18968cbc93bd5` |
| `USBSerial.cpp` | `2bd79b141c387549adbda178ae97ca7174f88d306b98b3c8d0c779d8098af23c` |
| `USBSerial.h` | `df981fc0c5702f903bafecb982eb5eb8b2d43e55ad095a9eefc3d6bb403848da` |
