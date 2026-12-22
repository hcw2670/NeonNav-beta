# NeonNav beta

**Neon, game-style navigation for Android Auto.** Real turn-by-turn directions on a glowing night map, made to feel like driving through a video game. Free, no account, no ads.

- **Neon map** with 3D buildings, NeonNav's own business icons and a game-style font
- **Natural voices:** 10 voices (in English) that sound like a real person, made right on your phone so they work with no signal, plus speed limits and lane hints
- **Live traffic** in orange and red right on your route (with a free TomTom key)
- **Live weather radar** from the National Weather Service in the US and RainViewer everywhere else, and it can stay on while you drive
- **Works outside the US:** km/h or mph, speed signs that match the country, and roundabouts that go the right way in left-side countries like Australia and the UK
- **Your car's screens:** the main Android Auto screen, and the one behind the steering wheel in cars that support it
- **Quick Go:** press and hold the map to start driving there
- **Tap a business** for its hours, phone, website and a street photo
- **Mark the road:** crashes, police, construction, potholes and more in one tap, and NeonNav warns you next time (kept on your phone)
- **Demo drive:** watch the map drive a route by itself while parked
- **Your language:** 12 languages, including English, Spanish (Latin America), German, Italian, French, Portuguese (Brazil) and Greek, picked from your phone's language

**Already have NeonNav?** See [how to update](#updating) (about 2 minutes).

**Latest version: 3.17**

## Download

**[Download NeonNav-3.17.apk](https://github.com/hcw2670/NeonNav-beta/raw/main/NeonNav-3.17.apk)**

This link always gets the newest version.

> **New here? Start with the [easy install guide](INSTALL.md).** Step by step, with what you should see after each step and fixes for common errors. Don't install NeonNav by tapping the file, or Android Auto will hide it. It's a one-time setup.

**What you need:** an Android phone with Android 11 or newer, a car or head unit with Android Auto (wired or wireless), and Wi-Fi for the one-time setup. Do the setup while parked.

## Why the extra apps?

- **Android Auto hides apps that didn't come from the Play Store.** It only runs navigation apps it thinks were installed from Google Play. NeonNav is a beta that isn't on the Play Store, so a normal install gets hidden in the car.
- **UnknownAuto fixes that.** It installs NeonNav and marks it as coming from the Play Store, so Android Auto accepts it. It's free and open source.
- **Shizuku is what lets UnknownAuto do that.** Regular apps aren't allowed to set that mark. Shizuku gives UnknownAuto the same install permission a computer would have through a USB cable, using Wireless debugging on your phone instead. No computer and no rooting needed.
- **You set it up once.** After a phone restart, Shizuku just needs a tap on Start again.
- **NeonNav doesn't need either app to run.** They're only used to install it. Keep them around for installing updates.
- **Developer options only need to be on while you install.** Once NeonNav is installed you can turn them off (handy if a banking app complains) and NeonNav still shows in Android Auto. Turn them back on for a minute when you install an update.

## Install (one time, about 10 minutes)

Do these steps once, in order. Check [what you need](#download) first. Prefer more detail? The **[easy install guide](INSTALL.md)** has the same steps with checkpoints and an error-by-error fix list.

### 1. Download NeonNav
On your phone, tap **[Download NeonNav-3.17.apk](https://github.com/hcw2670/NeonNav-beta/raw/main/NeonNav-3.17.apk)**. Don't tap the file to install it yet.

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
1. In UnknownAuto, tap **Load APK…** and pick `NeonNav-3.17.apk` (usually in Downloads).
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

Already set up? Your settings and saved places stay.

1. **When NeonNav says a new version is out, tap Download update.** NeonNav downloads it and opens UnknownAuto with it loaded. No alert? Tap **Check for updates** in NeonNav's Settings.
2. **Restarted your phone since your last install?** Open Shizuku and tap **Start** first (turn on **Wireless debugging** if it asks). No new pairing code needed.
3. **In UnknownAuto, tap Install** and look for the green ✔. Then open NeonNav: a **What's new** window shows what changed.

**Updating from 3.13.2 or older, or prefer to do it by hand?** Download **[NeonNav-3.17.apk](https://github.com/hcw2670/NeonNav-beta/raw/main/NeonNav-3.17.apk)**, then in UnknownAuto tap **Load APK…** and pick the file with the newest version number.

> **Don't install updates by tapping the downloaded file.** Android Auto would hide NeonNav again. If that happens, install the same file through UnknownAuto and it comes right back.

## Troubleshooting

- **NeonNav doesn't show up in Android Auto:** open NeonNav and go to Settings → **Setup check**. If Android Auto shows ✘, reinstall the same file through UnknownAuto.
- **The voice still sounds robotic:** the natural voices download once (about 145 MB). Until then NeonNav uses your phone's voice. Check the download in Settings → **Voice**. If you chose Wi-Fi only, connect to Wi-Fi and give it a few minutes.
- **UnknownAuto says Shizuku isn't running (after a restart or Wi-Fi change):** turn Wireless debugging back on and tap **Start** in Shizuku. You don't need a new code.
- **Pairing is stuck on "Searching":** keep the pairing code screen open while you type the code, and make sure Wi-Fi is on. On some phones, set Shizuku's battery use to **No restrictions**.
- **Xiaomi, Redmi or POCO: Shizuku says "adb permission is limited":** in Settings → **Additional settings** → **Developer options**, also turn on **USB debugging (Security settings)** (Xiaomi asks you to sign in to a Xiaomi account for it). Then turn Wireless debugging off and on, tap **Start** in Shizuku again, and install through UnknownAuto.
- **Install fails:** uninstall the old NeonNav first (this resets its settings), then install again through UnknownAuto.
- **The download link opens a page instead of downloading:** press and hold the link and choose **Download link**, or open it in Chrome.

## What's new in 3.17

- **Tap a business**: Tap a restaurant, shop or gas station on the map, on the phone or the vehicle screen: hours, address, phone, menu, website and a street photo. Call or go there in one tap.
- **More to mark on the road**: Tap the orange pin while driving and pick crash, construction, road closed, hazard, stalled vehicle, police, speed trap, heavy traffic or pothole. It shows on your map, and NeonNav warns you next time. Crashes, traffic and the like go away by themselves. Saved on your phone only. When you pass one again, NeonNav asks if it's still there.
- **Zoom**: New + and - buttons on the map. Pinch and double tap now work every time while you drive, and the map keeps following you at any zoom. Vehicles are smaller, sized to the street: Small, Medium, Large or XL in Settings > Map.
- **A livelier map**: 3D buildings now have windows, and some light up at night. Your destination is a glowing crystal, and Settings > Map shows a picture of every arrow and vehicle. Don't want the windows? Turn off Building windows there. Parks and fields have realistic grass.
- **3D vehicles**: The sedan, SUV and pickup are now little 3D models that stand on the road, with a shadow by day and their lights on at night. In all 7 colors. Settings > Map.
- **Smaller speed sign**: Settings > Speed & cameras > Combined puts the speed limit and your speed in one small badge, on the left or right of your vehicle's screen. The arrow then sits lower, so you see more road.
- **Phone held sideways**: The cards are smaller and tucked to the left, so the road gets the rest of the screen.
- **Clearer street names**: The voice says road names in full: "OH 315" is now "Ohio Route 315", and "N Main St" is "North Main Street".
- **For the passenger**: On the vehicle screen, Send to phone puts the place on the phone with its menu and website. The speaker button reads the details aloud.
- **Fixes**: Home, Work and Vehicle icons stay inside their buttons. The destination marker stays off your vehicle. The street you're on now shows on the vehicle's screen too. Routes work to places right on the Greenwich meridian. The "You've arrived" notification goes away after your trip. The map no longer flickers while parked.

**Earlier:** 3.16: Sedan, SUV or pickup, EV mode, Clearer exits, Better store search · 3.15.2: Smoother, quicker arrow, Smooth in busy cities, Easier street names, Weather on the vehicle screen, Easier updates, Speed sign on tablets · 3.15.1: Live weather shows light rain, Preview the weather · 3.15: Live weather, New Settings, Search settings, Easier traffic key, Eight new languages, Voice on time, Cooler on long drives · 3.14.5: Cruise on and off in one tap · 3.14.4: Crash fix, Stops on the way, Faster rerouting · 3.14.3: Other routes while you drive · 3.14.2: Easier on your battery, Better on foot · 3.14.1: Stays on your part of the route, Home and Work buttons, New in Settings · 3.14: Now in German and Hungarian, Updates in one tap, A living sky in cruise, Grass in parks and lawns, Tidier map · 3.13.2: Speed sign stays clear of the arrow, Easier-to-see arrow, Cruise looks more like a driving game · 3.13.1: Demo cruise

## Found a bug?

1. In NeonNav, go to **Settings → Report a bug**.
2. Your email app opens with the details already filled in. Say what happened at the top and tap Send.

If NeonNav ever closes by itself, the next time you open it you'll get a **Send report** button that does the same. You can also email **neonnavsupport@gmail.com** directly.

The report has your NeonNav version, phone model and any crash details. It doesn't include your location or saved places.

## Privacy

There's no account, and nothing is sent to the developer unless you send a bug report yourself. Maps, routes, search and weather come from free public services, and from TomTom if you add a traffic key. If you pick a natural voice, NeonNav downloads it once from Hugging Face (or this page as a backup), and your directions are then spoken entirely on your phone. With Live weather on (Settings → Map), the rain and snow on the map come from Open-Meteo and MET Norway, looked up only by area (about 10 km across), never by your exact position, about every 15 minutes. When you tap a business, its hours, address and phone are looked up on OpenStreetMap and a street photo on Mapillary, by the business's name and spot, never yours. Spots you mark on the road stay on your phone. When you open NeonNav (at most every half hour), it also checks this page to see if there's a newer version. It only reads the version number and sends nothing about you. If you tap Download update, the new version is downloaded from this page.

## Uninstalling

Uninstall NeonNav like any other app. If you're done with UnknownAuto and Shizuku too, uninstall them and turn off **Developer options** in your phone's Settings.
