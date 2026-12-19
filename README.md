# NeonNav beta

**Neon, game-style navigation for Android Auto.** Real turn-by-turn directions on a glowing night map, made to feel like driving through a video game. Free, no account, no ads.

- **Neon map** with 3D buildings, NeonNav's own business icons and a game-style font
- **Turn-by-turn voice** that sounds like a person, plus speed limits and lane hints
- **Live traffic** in orange and red right on your route (with a free TomTom key)
- **Live weather radar** from the National Weather Service, and it can stay on while you drive
- **Your car's screens:** the main Android Auto screen, and the one behind the steering wheel in cars that support it
- **Quick Go:** press and hold the map to start driving there
- **Demo drive:** watch the map drive a route by itself while parked

**Latest version: 3.7.2**

## Download

**[Download NeonNav-beta.apk](https://github.com/hcw2670/NeonNav-beta/raw/main/NeonNav-beta.apk)**

This link always gets the newest version.

## Why the extra apps?

- **Android Auto hides apps that didn't come from the Play Store.** It only runs navigation apps it thinks were installed from Google Play. NeonNav is a beta that isn't on the Play Store, so a normal install gets hidden in the car.
- **UnknownAuto fixes that.** It installs NeonNav and marks it as coming from the Play Store, so Android Auto accepts it. It's free and open source.
- **Shizuku is what lets UnknownAuto do that.** Regular apps aren't allowed to set that mark. Shizuku gives UnknownAuto the same install permission a computer would have through a USB cable, using Wireless debugging on your phone instead. No computer and no rooting needed.
- **You set it up once.** After a phone restart, Shizuku just needs a tap on Start again.
- **NeonNav doesn't need either app to run.** They're only used to install it. Keep them around for installing updates.

## Install (one time, about 10 minutes)

You need an Android phone with **Android 11 or newer** and Wi-Fi.

### 1. Download NeonNav
On your phone, tap **[Download NeonNav-beta.apk](https://github.com/hcw2670/NeonNav-beta/raw/main/NeonNav-beta.apk)**. Don't tap the file to install it yet.

### 2. Get UnknownAuto
Android Auto only runs navigation apps it thinks came from the Play Store. **UnknownAuto** is a free, open-source tool that installs NeonNav that way.

Open **[UnknownAuto's download page](https://github.com/GitMag/UnknownAuto/releases/latest)**, download the UnknownAuto `.apk` and install it. Allow it to install unknown apps when it asks.

### 3. Set up Shizuku (UnknownAuto needs it)
1. In UnknownAuto, tap **Install Shizuku** (or get Shizuku from the Play Store).
2. Turn on Developer options: go to **Settings → About phone** and tap **Build number** 7 times. On Samsung it's **About phone → Software information**.
3. Make sure you're on **Wi-Fi**.
4. Open Shizuku. Under **Start via Wireless debugging**, tap **Pairing** and allow notifications.
5. Go to **Settings → Developer options → Wireless debugging**. Turn it on, then tap **Pair device with pairing code**. Leave the 6-digit code on screen.
6. Pull down your notifications, tap Shizuku's **Enter pairing code**, and type the 6 digits.
7. Go back to Shizuku and tap **Start**. You're done when it says Shizuku is running.

### 4. Install NeonNav with UnknownAuto
1. In UnknownAuto, tap **Load APK…** and pick `NeonNav-beta.apk` (usually in Downloads).
2. Tap **Install** and confirm.
3. If Play Protect asks, tap **More details → Install without scanning**.
4. You want the green **✔** banner.

### 5. Open NeonNav
Allow location and notifications. A **setup check** pops up. Everything should be ✔, and anything with a ✘ has a button to fix it. Live traffic is optional and needs a free [TomTom key](https://developer.tomtom.com), pasted in Settings under Traffic.

### 6. Drive
Connect to Android Auto and open NeonNav from the app list. If you don't see it, go to Android Auto's settings → **Customize launcher**. Try pressing and holding the map to start driving somewhere right away, and the radar button.

## Updating

Use the same download link; it always has the newest version. Install it through **UnknownAuto** the same way (not by tapping the file), and your settings stay.

## Troubleshooting

- **NeonNav doesn't show up in Android Auto:** open NeonNav and go to Settings → **Setup check**. If Android Auto shows ✘, reinstall the same file through UnknownAuto.
- **UnknownAuto says Shizuku isn't running (after a restart or Wi-Fi change):** turn Wireless debugging back on and tap **Start** in Shizuku. You don't need a new code.
- **Pairing is stuck on "Searching":** keep the pairing code screen open while you type the code, and make sure Wi-Fi is on. On some phones, set Shizuku's battery use to **No restrictions**.
- **Install fails:** uninstall the old NeonNav first, then install again through UnknownAuto.

## What's new in 3.7.2

- **Setup check**: tells you if anything's off (location, notifications, or whether Android Auto will show it), with a button to fix each one. It's also in Settings.
- **Report a bug**: Settings, then Report a bug, then Copy. It grabs your version, phone and any crash details.

## Found a bug?

In NeonNav, go to Settings, then **Report a bug**, then **Copy**, and send it along with what happened.
