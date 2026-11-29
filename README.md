# WaveLauncher releases

Download builds of **WaveLauncher**, a minimal, lightweight Android TV launcher: one row of favorite apps,
an all-apps side menu, an animated color-wave wallpaper, and OLED burn-in protection.

**Get the newest version:** [Releases > Latest](../../releases/latest), file `WaveLauncher.apk`.

Install from a computer with adb:
```
adb connect <TV-IP>:5555
adb install WaveLauncher.apk
adb shell am start -n com.wavelauncher.tv/.MainActivity
```
Already installed (v1.12 or newer)? On the TV press **Up twice > Check for updates**.

This repository only holds releases; each one has `WaveLauncher.apk` and `version.json`
(the file the app's update button reads). Hobby project, provided as is, use at your own risk.
Tested on NVIDIA Shield TV (Android 11), Sony BRAVIA Android TV (Android 9) and a Sony Google TV (Android 14).
On Google TV, never disable the built-in home app (`com.google.android.apps.tv.launcherx`).
