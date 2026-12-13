# OrangeFox for the Samsung Galaxy Tab A 10.1 (2016) S-Pen Wi-Fi

OrangeFox device tree for Samsung Galaxy Tab A 10.1 (2016) S-Pen Wi-Fi (`gtanotexlwifi`, Exynos 7870), based on Android 12.1.

## Build
```bash
source build/envsetup.sh
lunch twrp_gtanotexlwifi-eng
mka recoveryimage
```
The recovery image is `out/target/product/gtanotexlwifi/recovery.img`.
