# TGEEK Login V1.3.0 Test Report

## Static validation
- V1.2.9 settings.js recovered from the user-provided V1.2.9 IPK; 500 KB smart wallpaper optimizer retained.
- Compared V1.2.9 IPK payload with V1.2.8 source: settings.js is the relevant functional change; lifecycle scripts remain unchanged in V1.2.9.
- Shell syntax and JSON structure were checked in the local candidate package.
- Package metadata and source Makefile are present.

## Build regression repair
- Both run #6 jobs failed at the package install rule (recursive copy into .pkgdir).
- Corrected source Makefile copies only files/ and marks /etc/config/tgeek-login as a conffile.
- Local regression test simulates the SDK staging destination inside the build directory; compares all packaged files with files/ and excludes SDK internal markers.
- Source archive and publishing workflow are updated together.

## Not yet tested
- Native OpenWrt 25.12.6 x86/64 SDK APK build.
- APK install/upgrade/remove on OpenWrt 25.12.
- IPK install/upgrade/remove on OpenWrt 24.10 device.
- luci-base update event behavior.
- Browser login and visual regression on both firmware versions.

## Release status
Development candidate only. Do not mark as production release until SDK build and device acceptance tests pass.