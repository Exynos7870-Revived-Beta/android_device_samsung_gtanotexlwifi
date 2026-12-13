# TWRP for the Samsung Galaxy J7 2016

TWRP device tree for Samsung Galaxy J7 2016 (`gtanotexlwifi`), based on the TWRP AOSP 12.1 manifest.

## Build
```bash
source build/envsetup.sh
lunch twrp_gtanotexlwifi-eng
mka recoveryimage
```
The recovery image is `out/target/product/gtanotexlwifi/recovery.img`.
