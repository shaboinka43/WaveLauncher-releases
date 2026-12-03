# WaveLauncher

A minimal, lightweight home screen (launcher) for Android TV and Google TV. You get your apps in one row or three, a menu
for everything else, animated backgrounds (waves, neon, aurora, lava lamp), a High contrast mode for low vision, optional weather, and OLED burn-in protection. No ads, no tracking, and no
accounts. The app is about 130 KB.

**Download:** [Releases > Latest](../../releases/latest), file `WaveLauncher.apk`.
Already installed (v1.12 or newer)? On the TV press **Up twice quickly > Check for updates**.

**Slide** (the default home screen):
![Slide layout: one row of app tiles over the colour wave](screenshots/launcher-home-night.png)

**Grid Revolver**: three rows on a turning drum. The row you are on sits in the middle:
![Grid Revolver layout: three rows, the middle one larger](screenshots/grid-revolver-home.png)

**Edit home screen** (Grid Revolver): every app on the left, your three rows on the right:
![Edit home screen: all apps next to the three rows](screenshots/grid-revolver-edit.png)

**The six Classic wave palettes** (three for day, three for night):
![All six Classic wave palettes](screenshots/all-six-wave-palettes.png)

*Screenshots from an NVIDIA Shield TV. App banners belong to their owners and come from the apps installed on the TV.*

## New in 1.22
**High contrast**, a new choice in Launcher tools > Background, made for people with low vision:
- **Plain black background** with nothing moving.
- **The selected app is unmistakable:** it gets a thick bright ring with a thin black gap between the ring and the app, so the
  ring stands out on light and dark apps alike. The app is shown larger and stays in the middle of the screen.
- **The other apps are dimmed,** so only the selected one is bright.
- **The app's name in large white letters** underneath, so you don't have to recognise it by its picture.
- **Bold white clock and date.** In the all-apps menu, the selected line is filled with the ring colour and has black text.
- **Ring colour:** press ▼ on the High contrast card to choose Cyan (the default), White, Lime green or Orange.
- **Works on every TV,** in both Slide and Grid Revolver. It needs almost no processing, because nothing is animated.
- **Going back:** choose any other background and the normal look returns.

![High contrast: black background, the selected app in a thick cyan ring with its name underneath](screenshots/background-high-contrast.png)
![High contrast all-apps menu: large bold text, the selected line filled cyan](screenshots/high-contrast-all-apps.png)

*High contrast screenshots from a Sony BRAVIA (Android 9).*

## New in 1.21
- **Smooth on older TVs.** On older Android TVs (for example a Sony BRAVIA on Android 9), every background now keeps moving while you
  use the menus, with no freezing or stutter. Classic waves runs twice as smoothly (60 fps) and uses less than half the processor it did.
- **Sharper Neon** with clean heart-monitor spikes, and the Background picker cards now show what each background really looks like.
- **Reset favorites** now only resets the layout you are looking at (Slide or Grid Revolver).

## New in 1.19

**New backgrounds: Aurora and Lava lamp.** Northern lights rippling across a starry sky, and glossy blobs that slowly rise,
merge and split. Both drift slowly through their colour sets, or you can pick one set and keep it.

![Aurora background behind the home screen](screenshots/background-aurora.png)
![Lava lamp background behind the home screen](screenshots/background-lava-lamp.png)

**A Background picker** (Launcher tools > Background). Every background as a picture card:
- ◀ ▶ previews it full screen.
- OK keeps it, and Back puts the old one back.
- ▼ chooses its colours.
- Each card says whether it works on your TV: *Works on every TV*, *Smooth on this TV*, or *Not supported on this TV*.

![Background picker: four cards with previews and a status on each](screenshots/background-picker.png)

**Picked automatically for your TV.** The new backgrounds are drawn by the TV's graphics chip:
- **A quick graphics test** (about 2 seconds, once per TV) picks the best quality your TV can run smoothly. It normally runs on
  its own while the screen is dimmed, so you never wait.
- **Weaker TVs** get a lighter version that looks the same.
- **Backgrounds a TV can't run** are shown as not supported instead of running choppy.
- **Testing again:** hold OK on any background in the picker.

**Weather next to the clock** (Launcher tools > Weather, off until you turn it on):
- **Location:** enter your ZIP code with the remote's number keys or the on-screen pad.
- **What it shows:** the current temperature, the conditions, and today's high and low.
- **Options:** °F or °C; full or compact.
- **When it updates:** every 30 minutes, and only while the home screen is showing.
- **Weather data** comes from [Open-Meteo](https://open-meteo.com/), which is free and needs no account. Only the ZIP code and the
  place's coordinates are sent.

![Weather next to the clock](screenshots/weather-classic.png)
![ZIP code entry made for a TV remote](screenshots/weather-zip-code.png)

**Also new:**
- **Grid Revolver:** the clock corner now matches Slide, with the network icon back under the date and weather beside it.
- **Settings pages:** these loop around, so Down on the last row goes back to the first.

![Grid Revolver with the Lava lamp background and weather](screenshots/grid-revolver-weather-lava.png)

*Weather screenshots use ZIP code 10001 (New York) as an example. The "New in 1.19" screenshots are from a Sony BRAVIA (Android 9).*

## What it does
- **Two home layouts** (Wave settings > Layout):
  - **Slide** (default): one row of large app tiles.
  - **Grid Revolver**: three rows on a turning drum. The row you are on sits in the middle, shown larger.
- **All-apps menu** for every installed app, where you can also pin apps to the home screen.
- **Five backgrounds** (Launcher tools > Background):
  - **Classic waves**: 3 day palettes and 3 night palettes, changing every hour (day is 6:00 to 19:00).
  - **Neon**: glowing strands on black.
  - **Aurora** and **Lava lamp**: their colours blend slowly; the quality is picked automatically for your TV.
  - Or pick one palette and keep it.
  - **High contrast** (not animated): plain black, a thick ring around the selected app, the others dimmed, and its name in large letters.
- **Weather next to the clock** (optional, by ZIP code).
- **OLED care:**
  - The screen dims to about 8% after a few idle minutes.
  - Everything shifts a few pixels every minute.
  - Android's own screensaver and sleep timers are never blocked.
- **Remembers where you were:** press Home in an app and that app's tile is highlighted when you come back.
- **Network icon:** ethernet or Wi-Fi; amber when there is no internet, crossed out when offline.
- **Clock and date** (12 or 24 hour), and an optional sleep-timer countdown.
- **Update button:** the only time WaveLauncher uses the internet is when you press Check for updates.

## Using it
### Slide (default)
| Do this | Remote |
|---|---|
| Move through your apps | Left / Right |
| Open an app | OK |
| All-apps menu | Down (or Menu) |
| Add or remove a favorite | In the all-apps menu, hold OK on an app |
| Move a favorite | Hold OK on its tile, Left / Right to move it, OK to keep it, Back to cancel |
| Launcher tools and settings | Press Up twice quickly |

### Grid Revolver
Turn it on with **Up, Up > Wave settings > Layout > Grid Revolver**. The first time, row 1 is filled with your Slide
favorites; your Slide row is never changed, so you can switch back at any time.

| Do this | Remote |
|---|---|
| Turn the rows (they wrap around) | Up / Down |
| Move along a row | Left / Right |
| Open an app | OK |
| All-apps menu (with **Edit home screen** and **Launcher tools** at the top) | Left at the start of a row |
| Pin an app to a row | In the all-apps menu, hold OK on it and pick a row |
| Move or remove a tile | Hold OK on it. **Move:** steer it with the arrows (Up / Down carries it to another row), then OK. |

**Edit home screen** shows every app next to your three rows:
- OK on an app pins it to a row.
- The **+** at the end of a row lets you add several apps in a row.
- The **name box** at the start of a row renames it: pick a suggested name, or choose **Type your own…**.
- Changes are saved as you go.

### Launcher tools (Up twice quickly; in Grid Revolver it's in the all-apps menu)
- **Background** (the picker), Switch to another launcher, Android settings, Reset favorites, Check for updates, **Weather**.
- **Wave settings:**
  - Animations, clock format, dim time, icon size (Slide), Layout.
  - Optional usage access (see below).

## Install (about 5 minutes, needs a computer once)
1. **On the TV:**
   - Go to Settings > Device Preferences > About and press **Build** 7 times.
   - Then go to Settings > Device Preferences > Developer options and turn on **USB debugging** (on the Shield it's called **Network debugging**).
   - Write down the TV's IP address.
2. **On the computer:** install `adb` ([Android platform-tools](https://developer.android.com/tools/releases/platform-tools)).
3. Connect and install:
```
adb connect <TV-IP>:5555          # accept "Allow debugging" on the TV and tick "Always allow"
adb install WaveLauncher.apk
adb shell am start -n com.wavelauncher.tv/.MainActivity
```
Newer Google TVs use **Wireless debugging** with a pairing code instead of port 5555: run `adb pair <ip>:<port>` with the code
shown on the TV, then `adb connect` to the port it shows.

### Make it your Home screen (optional)
**Android TV (for example NVIDIA Shield):**
```
adb shell cmd package set-home-activity com.wavelauncher.tv/.MainActivity
```
If Home still opens the stock launcher, disable it. This can be undone, see "If something goes wrong":
`adb shell pm disable-user --user 0 com.google.android.tvlauncher`

**Google TV (for example newer Sony and TCL TVs):**
- Do not try to replace the built-in home screen.
- **Never disable `com.google.android.apps.tv.launcherx`.** On one TV that caused a boot loop.
- Instead, turn on WaveLauncher's optional **"WaveLauncher Home button"** in Settings > System > Accessibility. With it on, the Home button opens WaveLauncher, and nothing is disabled.
- From a computer:
```
adb shell settings put secure enabled_accessibility_services com.wavelauncher.tv/.HomeKeyService
adb shell settings put secure accessibility_enabled 1
```

## Optional extras
**Highlight apps you switched to some other way.** This covers apps you reached through Recents, a voice command, or
another app. Give WaveLauncher usage access, which only lets it see which app is in front; nothing is stored or sent:
- On the TV: **Up, Up > Wave settings > Track apps you switch to**. Not every TV has this screen.
- Or from a computer: `adb shell appops set com.wavelauncher.tv GET_USAGE_STATS allow`

**Sleep-timer countdown.** Android has no standard way to read a TV's sleep timer. So any app, Tasker or a computer can tell
WaveLauncher when the TV will sleep, and a small "Sleep in 42 min" line appears under the clock:
```
adb shell am broadcast -a com.wavelauncher.tv.action.SLEEP_TIMER -p com.wavelauncher.tv --ei minutes 90
adb shell am broadcast -a com.wavelauncher.tv.action.SLEEP_TIMER -p com.wavelauncher.tv --el end_ms 0   # clear it
```
It only shows a countdown: it can't start or stop a timer.

## Updates
1. Press **Up twice > Check for updates**. If there is a newer version, the button changes to **Update to v…**.
2. Press it again to download and install the update.
3. The first time, Android asks you to allow WaveLauncher to install apps.

Nothing is checked automatically. Each download is verified against the checksum in the release's `version.json`.

## If something goes wrong
Run these from your computer; you don't need the TV's menus.
```
adb shell pm enable com.google.android.tvlauncher     # bring back the stock launcher (Android TV)
adb shell pm clear com.wavelauncher.tv                # reset WaveLauncher's settings
adb uninstall com.wavelauncher.tv                     # remove WaveLauncher
```
Inside WaveLauncher, **Launcher tools > Switch to another launcher** hands Home back to another installed launcher.

## Good to know
- **Tested on:** NVIDIA Shield TV (Android 11), a Sony BRAVIA Android TV (Android 9) and a Sony Google TV (Android 14). Fire TV is not supported.
- **App images:** banners and icons come from the apps on your TV; nothing is bundled.
- **OLED:** dimming and pixel shift help with burn-in, but they don't replace your TV's own OLED-care features.
- **About this repository:** it only holds releases. Each one has `WaveLauncher.apk` and `version.json` (the file the update button reads).
- **Support:** this is a hobby project, provided as is. Use it at your own risk.
