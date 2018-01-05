# Flashing Container-based Android ROM 

Flashing CBA (Container-based Android) images on Pixel XL is quite simple, nothing different from the [essential AOSP ROM images installation](https://source.android.com/setup/running), conceptually, you can follow the following steps to flash CBS images

- [Unlocking the bootloader](https://source.android.com/setup/running#unlocking-the-bootloader)
- [Booting your device into into fastboot mode](https://source.android.com/setup/running#booting-into-fastboot-mode)
- Flashing images
    - fastboot flash boot boot.img
    - fastboot flash system system.img
    - fastboot flash userdata userdata.image
        - The userdata.img is large, it contains the resources required when starting a new container, please be patient when flashing it.
    - fastboot flash vendor vendor.img
        - Flashing vendor partition is required especially when you've upgrade your Pixel XL to Android 8.X, the essential Android 7.X vendor partition is not compatible with the one of Android 8.X

## Booting Container-based Pixel XL
It takes longer when booting form a cleanly flashed Pixel XL,  this is because some of the prebuild APPs are not pre-compiled into odex. basically, please following the steps to when booting
- Please finish setup wizard provisioning steps and configure the wireless network for the Android host
- The Android won't start if the host does NOT finish provisioning

## Switching Between Host and Container
Please launch the prebuild "aSwitch" APP to switch host and container.