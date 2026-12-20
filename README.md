# NeonNav beta

**Neon, game-style navigation for Android Auto.** Real turn-by-turn directions on a glowing night map, made to feel like driving through a video game. Free, no account, no ads.

- **Neon map** with 3D buildings, NeonNav's own business icons and a game-style font
- **Natural voices:** 10 voices (in English) that sound like a real person, made right on your phone so they work with no signal, plus speed limits and lane hints
- **Live traffic** in orange and red right on your route (with a free TomTom key)
- **Live weather radar** from the National Weather Service in the US and RainViewer everywhere else, and it can stay on while you drive
- **Works outside the US:** km/h or mph, speed signs that match the country, and roundabouts that go the right way in left-side countries like Australia and the UK
- **Your car's screens:** the main Android Auto screen, and the one behind the steering wheel in cars that support it
- **Quick Go:** press and hold the map to start driving there
- **Demo drive:** watch the map drive a route by itself while parked

**Already have NeonNav?** See [how to update](#updating) (about 2 minutes).

**Latest version: 3.13**

## Download

**[Download NeonNav-3.13.apk](https://github.com/hcw2670/NeonNav-beta/raw/main/NeonNav-3.13.apk)**

This link always gets the newest version.

> **New here?** Don't install it by tapping the file, or Android Auto will hide it. Follow the [install steps](#install-one-time-about-10-minutes) below. It's a one-time setup.

**What you need:** an Android phone with Android 11 or newer, a car or head unit with Android Auto (wired or wireless), and Wi-Fi for the one-time setup. Do the setup while parked.

## Why the extra apps?

- **Android Auto hides apps that didn't come from the Play Store.** It only runs navigation apps it thinks were installed from Google Play. NeonNav is a beta that isn't on the Play Store, so a normal install gets hidden in the car.
- **UnknownAuto fixes that.** It installs NeonNav and marks it as coming from the Play Store, so Android Auto accepts it. It's free and open source.
- **Shizuku is what lets UnknownAuto do that.** Regular apps aren't allowed to set that mark. Shizuku gives UnknownAuto the same install permission a computer would have through a USB cable, using Wireless debugging on your phone instead. No computer and no rooting needed.
- **You set it up once.** After a phone restart, Shizuku just needs a tap on Start again.
- **NeonNav doesn't need either app to run.** They're only used to install it. Keep them around for installing updates.

## Install (one time, about 10 minutes)

Do these steps once, in order. Check [what you need](#download) first.

### 1. Download NeonNav
On your phone, tap **[Download NeonNav-3.13.apk](https://github.com/hcw2670/NeonNav-beta/raw/main/NeonNav-3.13.apk)**. Don't tap the file to install it yet.

### 2. Get UnknownAuto
UnknownAuto installs NeonNav so Android Auto shows it (see [Why the extra apps?](#why-the-extra-apps) above).

1. Open **[UnknownAuto's download page](https://github.com/GitMag/UnknownAuto/releases/latest)**.
2. Under **Assets**, tap the file ending in **.apk** (for example `UnknownAuto-1.3.apk`). Skip the "Source code" files.
3. Open the downloaded file and install it. If your phone asks, allow installs from your browser. If Play Protect warns you, tap **More details → Install anyway**.
4. Open UnknownAuto and allow it to install unknown apps when it asks.

### 3. Set up Shizuku (UnknownAuto needs it)
1. In UnknownAuto, tap **Install Shizuku** (or get Shizuku from the Play Store).
2. Turn on Developer options: go to **Settings → About phone** and tap **Build number** 7 times. On Samsung it's **About phone → Software information**.
3. Make sure you're on **Wi-Fi**.
4. Open Shizuku. Under **Start via Wireless debugging**, tap **Pairing** and allow notifications.
5. Go to **Settings → Developer options → Wireless debugging**. Turn it on, then tap **Pair device with pairing code**. Leave the 6-digit code on screen.
6. Pull down your notifications, tap Shizuku's **Enter pairing code**, and type the 6 digits.
7. Go back to Shizuku and tap **Start**. You're done when it says Shizuku is running.

### 4. Install NeonNav with UnknownAuto
1. In UnknownAuto, tap **Load APK…** and pick `NeonNav-3.13.apk` (usually in Downloads).
2. Tap **Install** and confirm.
3. If Play Protect asks, tap **More details → Install without scanning**.
4. You want the green **✔** banner.

### 5. Open NeonNav
Allow location and notifications. A **setup check** pops up. Everything should be ✔, and anything with a ✘ has a button to fix it. Live traffic is optional and needs a free TomTom key. To get one:

1. Go to **[my.tomtom.com](https://my.tomtom.com/)** and make a free account (no card needed).
2. Open the menu, tap **Keys**, then **API & SDK Keys**. TomTom has already made a key for you called **My First API key**.
3. On that key, find the part labelled **Key**. It shows a hidden value. **Tap it to copy the real key.** On a phone you may need to scroll sideways to see it.
4. In NeonNav, tap the gear, paste the key under **Live traffic** and tap **Save**. NeonNav checks it and says "Traffic is on."

> **Don't copy the line that starts with "ID".** It sits right under the key's name and looks like a key, but it isn't one, and TomTom will turn it down.

With a key saved, search also finds far more businesses, because it looks through TomTom's listings too.

### 6. Drive
Connect to Android Auto and open NeonNav from the app list. If you don't see it, go to Android Auto's settings → **Customize launcher**. Try pressing and holding the map to start driving somewhere right away, and the radar button.

## Updating

Already set up? Updating takes about 2 minutes, and your settings and saved places stay. NeonNav tells you when a new version is out, or you can tap **Check for updates** in its Settings.

1. **Download the new version.** Tap **[Download NeonNav-3.13.apk](https://github.com/hcw2670/NeonNav-beta/raw/main/NeonNav-3.13.apk)**. The file name has the version number in it, so you can tell it apart from older downloads.
2. **Restarted your phone since your last install? Restart Shizuku.** If not, skip this step. Shizuku keeps running until the phone restarts (or sometimes when you switch Wi-Fi networks). To restart it, go to **Settings → Developer options → Wireless debugging**, turn it on, then open Shizuku and tap **Start**. You don't need a new pairing code.
3. **Install the update with UnknownAuto.** Open UnknownAuto, tap **Load APK…** and pick the file with the **newest version number** in its name. An older file, such as `NeonNav-beta.apk`, installs the old version again, and NeonNav will keep asking you to update. Check that UnknownAuto shows the new version number, then tap **Install** and confirm.
4. **Look for the green ✔.**
5. **Open NeonNav.** A **What's new** window shows what changed.

> **Don't install updates by tapping the downloaded file.** Android Auto would hide NeonNav again. If that happens, install the same file through UnknownAuto and it comes right back.

**Tip:** delete old NeonNav files from your Downloads folder now and then, so the newest one is easy to find.

## Troubleshooting

- **NeonNav doesn't show up in Android Auto:** open NeonNav and go to Settings → **Setup check**. If Android Auto shows ✘, reinstall the same file through UnknownAuto.
- **The voice still sounds robotic:** the natural voices download once (about 145 MB). Until then NeonNav uses your phone's voice. Check the download in Settings → **Voice**. If you chose Wi-Fi only, connect to Wi-Fi and give it a few minutes.
- **UnknownAuto says Shizuku isn't running (after a restart or Wi-Fi change):** turn Wireless debugging back on and tap **Start** in Shizuku. You don't need a new code.
- **Pairing is stuck on "Searching":** keep the pairing code screen open while you type the code, and make sure Wi-Fi is on. On some phones, set Shizuku's battery use to **No restrictions**.
- **Install fails:** uninstall the old NeonNav first (this resets its settings), then install again through UnknownAuto.
- **The download link opens a page instead of downloading:** press and hold the link and choose **Download link**, or open it in Chrome.

## What's new in 3.13

- **Cruise mode**: Just want to drive? Tap the steering wheel next to Home and Work. You get the same locked, forward-facing driving view as on a trip, with your speed, the limit and the road you're on, and no route or turn card. SEARCH brings the search bar back, END returns to the normal map. On the vehicle screen it's under Where to? → Cruise.
- **Cruise mode by default**: Want it all the time? In Settings, turn on Cruise mode by default (just below Quick Go). The driving view is then what you get whenever you're not on a trip, on your phone and the vehicle screen, and it comes back by itself after a trip or once you drive off.
- **Now in Spanish**: NeonNav speaks Latin American Spanish. Phones set to Spanish (outside Spain) get it automatically: screens, the vehicle screen and spoken directions, using your phone's Spanish voice. You can also pick the language in Settings → Language.
- **Camera warnings with no destination**: While cruising, speed cameras and average speed zones mapped on OpenStreetMap are announced the same way as on a trip. With no route to check against, NeonNav goes by the way you're heading, so now and then it may mention a camera on a road right beside yours.
- **Spoken labels on every button**: Screen readers now have a name for each button on the map.

**Earlier:** 3.12.1: Search on the vehicle screen no longer crashes, No more crash when a route can't be found, Places with no name · 3.12: Average speed zones

## Found a bug?

1. In NeonNav, go to **Settings → Report a bug**.
2. Your email app opens with the details already filled in. Say what happened at the top and tap Send.

If NeonNav ever closes by itself, the next time you open it you'll get a **Send report** button that does the same. You can also email **neonnavsupport@gmail.com** directly.

The report has your NeonNav version, phone model and any crash details. It doesn't include your location or saved places.

## Privacy

There's no account, and nothing is sent to the developer unless you send a bug report yourself. Maps, routes, search and weather come from free public services, and from TomTom if you add a traffic key. If you pick a natural voice, NeonNav downloads it once from Hugging Face (or this page as a backup), and your directions are then spoken entirely on your phone. When you open NeonNav (at most every half hour), it also checks this page to see if there's a newer version. It only reads the version number and sends nothing about you.

## Uninstalling

Uninstall NeonNav like any other app. If you're done with UnknownAuto and Shizuku too, uninstall them and turn off **Developer options** in your phone's Settings.
