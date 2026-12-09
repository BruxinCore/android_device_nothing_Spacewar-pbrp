# PitchBlack Recovery Project - Nothing Phone (1) (Spacewar)

Device tree for building PitchBlack Recovery Project (PBRP) for the Nothing Phone (1) (`Spacewar` / `A063`).

## Device Specifications

| Specification | Detail |
| --- | --- |
| SoC | Qualcomm Snapdragon 778G+ 5G (SM7325-AE / lahaina) |
| CPU | Octa-core (1x2.5 GHz Cortex-A78, 3x2.4 GHz Cortex-A78, 4x1.8 GHz Cortex-A55) |
| GPU | Adreno 642L |
| Memory | 8 GB / 12 GB LPDDR5 |
| Storage | 128 GB / 256 GB UFS 3.1 |
| Display | 6.55" OLED, 1080 x 2400 (20:9), 120 Hz |
| Partition Layout | Virtual A/B, Dynamic Partitions, Boot Header v3 (`vendor_boot` recovery) |
| Shipping Android | Android 12 (API 31) |

## Building

```bash
repo init -u https://github.com/PitchBlackRecoveryProject/manifest_pb.git -b android-12.1 --depth=1
repo sync -c --no-clone-bundle --no-tags -j$(nproc --all)
git clone https://github.com/BruxinCore/android_device_nothing_Spacewar-pbrp.git -b android-12.1 device/nothing/Spacewar
source build/envsetup.sh
lunch pb_Spacewar-eng
mka pbrp
```
