# Tabby Patches

One Morphe Manager patch source for Burger King Hungary and MySPAR Hungary.

| App | Supported version | Patches |
|---|---|---|
| Burger King Hungary | 6.0.784, ARM64 | Home layout, coupon sorting, startup artwork, AMOLED, reduced motion, whole-number crown badge, BK Bonus choices, and reduced telemetry |
| MySPAR Hungary | 7.15.0 | AMOLED, reduced telemetry, and optional automatic activation for eligible coupons |

## Add to Morphe Manager

In Morphe Manager, open **Patch sources**, tap **+**, choose **Remote**, and paste this repository’s URL. You can also download the `.mpp` from **Releases** and import it as a local source.

Use the original APK for your app version. To activate eligible MySPAR coupons automatically when the coupon list opens, enable **Auto activate MySPAR coupons** before patching.

## Project files

`source/myspar` contains the MySPAR patch implementation. The Burger King patches are included as compiled components of the release bundle.
