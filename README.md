# NeonNav beta

**Neon, game-style navigation for Android Auto.** Real turn-by-turn directions on a glowing night map, made to feel like driving through a video game. Free, no account, no ads.

- **Neon map** with 3D buildings, NeonNav's own business icons and a game-style font
- **Natural voices:** 10 voices with names, American and British (in English), that sound like a real person, made right on your phone so they work with no signal, plus speed limits and lane hints
- **Just ask:** tap the microphone and say "coffee along my route" or "take me home", on your phone and on your car's screen, in all 12 languages
- **Your own recordings:** let your own voice give the directions ([how to make a voice pack](#make-your-own-voice-pack))
- **Live traffic** in orange and red right on your route (with a free TomTom key)
- **Live weather radar** from the National Weather Service in the US and RainViewer everywhere else, and it can stay on while you drive. It tells you where no radar looks
- **Live weather on the map:** rain, snow, a winter mix, freezing rain, hail and storms, each with its own look, as they really fall where you are, on your phone and on your car's screen
- **A way without tolls:** shown beside the fastest one, with how much longer it takes, and your trip stays off toll roads when you pick it
- **Your next turn over the music:** when another app fills your car's screen, the next turn comes up there as the voice says it
- **Fuel prices** in France, Italy and Spain, with the cheapest station one tap away
- **Warnings on your route:** severe weather in the US and the UK, and floods in England
- **Works outside the US:** km/h or mph, speed signs that match the country, and roundabouts that go the right way in left-side countries like Australia and the UK
- **Your car's screens:** the main Android Auto screen, and the one behind the steering wheel in cars that support it
- **Quick Go:** press and hold the map to start driving there
- **Finds the city you mean:** even when a street or a restaurant around you has its name, and it asks before a long detour
- **Tap a business** for its hours, phone, website and a street photo
- **Mark the road:** crashes, police, construction, potholes and more in one tap, and NeonNav warns you next time (kept on your phone)
- **Speed and red-light cameras:** built into the app and shown on the map, with a warning in time (only where the law allows it). Have your own camera file? Add it
- **Your own layout:** move the buttons, make them bigger or smaller, or hide the ones you don't use. On your phone, the next-turn box and the trip bar go where you want them, too
- **Your own look:** pink, purple, blue or green, on a Neon, Sunset, Synthwave, Midnight, Moonlight or battery-saving Black map. The Neon map darkens softly with the sunset
- **As quiet as you like:** weather, speed limit and traffic warnings with the voice, only on the screen, or off
- **Settings on your car's screen:** nearly everything the phone has, right next to the map, so your phone can stay in your pocket
- **Demo drive:** watch the map drive a route by itself while parked
- **Your language:** 12 languages, including English, Spanish (Latin America), German, Italian, French, Portuguese (Brazil) and Greek, picked from your phone's language (a phone in Spain's Spanish or Portugal's Portuguese starts in English; change it in Settings → Language & units)

**Already have NeonNav?** See [how to update](#updating) (about 2 minutes).

**Latest version: 3.25.2**

## Download

**[Download NeonNav-3.25.2.apk](https://github.com/hcw2670/NeonNav-beta/raw/main/NeonNav-3.25.2.apk)**

This page always has the newest version.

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
On your phone, tap **[Download NeonNav-3.25.2.apk](https://github.com/hcw2670/NeonNav-beta/raw/main/NeonNav-3.25.2.apk)**. Don't tap the file to install it yet.

### 2. Get UnknownAuto
UnknownAuto installs NeonNav so Android Auto shows it (see [Why the extra apps?](#why-the-extra-apps) above).

1. Open **[UnknownAuto's download page](https://github.com/GitMag/UnknownAuto/releases/latest)**.
2. Under **Assets**, tap the file ending in **.apk** (for example `UnknownAuto-1.7.apk`). Skip the "Source code" files.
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
1. In UnknownAuto, tap **Load APK or XAPK…** and pick `NeonNav-3.25.2.apk` (usually in Downloads).
2. Tap **Install NeonNav for Android Auto** and confirm. Careful: **Install UnknownAuto for Android Auto** installs UnknownAuto itself, not NeonNav.
3. If Play Protect asks, tap **More details → Install without scanning**.
4. You want the green **✔** banner.

### 5. Open NeonNav
NeonNav first says what it uses your location for: tap **Continue**, then allow location and notifications. A **setup check** pops up. Everything should be ✔, and anything with a ✘ has a button to fix it. Live traffic is optional and needs a free TomTom key. To get one:

1. Go to **[my.tomtom.com](https://my.tomtom.com/)** and make a free account (no card needed).
2. Open the menu, tap **Keys**, then **API & SDK Keys**. TomTom has already made a key for you called **My First API key**.
3. On that key, find the part labelled **Key**. It shows a hidden value. **Tap it to copy the real key.** On a phone you may need to scroll sideways to see it.
4. In NeonNav, tap the gear, then **Traffic**, then **Paste**. NeonNav checks the key and says "Key works · live traffic is on".

> **Don't copy the line that starts with "ID".** It sits right under the key's name and looks like a key, but it isn't one, and TomTom will turn it down.

With a key saved, search also finds far more businesses, because it looks through TomTom's listings too.

If your NeonNav is in English, it then asks you to pick a voice: tap ▶ to hear one. It downloads once (about 65 MB, on Wi-Fi).

Tap the microphone in the search box once while you're parked, so your phone can ask whether NeonNav may use it. After that you can ask on your car's screen too.

### 6. Drive
Connect to Android Auto and open NeonNav from the app list. If you don't see it, go to Android Auto's settings → **Customize launcher**. Try the microphone ("coffee along my route"), the quick panel (the last button at the top: Radar, Cruise, Voice, Home, Work and Settings), or tap an open spot on the map and choose **Go here**. On your phone, press and hold the map instead.

## Updating

Already set up? Your settings and saved places stay.

1. **When NeonNav says a new version is out, tap Download update.** When it's downloaded, tap **Open UnknownAuto**: it opens with the update loaded. No alert? Tap **Check for updates** in NeonNav's Settings.
2. **Restarted your phone since your last install?** Open Shizuku and tap **Start** first (turn on **Wireless debugging** if it asks). No new pairing code needed.
3. **In UnknownAuto, tap Install NeonNav for Android Auto** and look for the green ✔. Then open NeonNav: a **What's new** window shows what changed.

**Updating from 3.13.2 or older, or prefer to do it by hand?** Download **[NeonNav-3.25.2.apk](https://github.com/hcw2670/NeonNav-beta/raw/main/NeonNav-3.25.2.apk)**, then in UnknownAuto tap **Load APK or XAPK…** and pick the file with the newest version number.

> **Don't install updates by tapping the downloaded file.** Android Auto would hide NeonNav again. If that happens, install the same file through UnknownAuto and it comes right back.

## Troubleshooting

- **NeonNav doesn't show up in Android Auto:** open NeonNav and go to Settings → Help & feedback → **Setup check**. If Android Auto shows ✘, reinstall the same file through UnknownAuto.
- **The voice still sounds robotic:** the natural voices download once (about 65 MB). Until then NeonNav uses your phone's voice. Check the download in Settings → Voice & sounds → **Voice**. Unless you changed it, it waits for Wi-Fi: connect and give it a few minutes. The natural voices only speak English; in other languages you always hear your phone's voice.
- **UnknownAuto says Shizuku isn't running (after a restart or Wi-Fi change):** turn Wireless debugging back on and tap **Start** in Shizuku. You don't need a new code.
- **Pairing is stuck on "Searching":** keep the pairing code screen open while you type the code, and make sure Wi-Fi is on. On some phones, set Shizuku's battery use to **No restrictions**.
- **Shizuku closes by itself when you start it (seen on the Android 18 beta):** uninstall it and get Shizuku from the Play Store instead. UnknownAuto works with either one.
- **Xiaomi, Redmi or POCO: Shizuku says "adb permission is limited":** in Settings → **Additional settings** → **Developer options**, also turn on **USB debugging (Security settings)** (Xiaomi asks you to sign in to a Xiaomi account for it). Then turn Wireless debugging off and on, tap **Start** in Shizuku again, and install through UnknownAuto.
- **Install fails:** uninstall the old NeonNav first (this resets its settings), then install again through UnknownAuto.
- **The download link opens a page instead of downloading:** press and hold the link and choose **Download link**, or open it in Chrome.

## What's new in 3.25.2

- **A crash is fixed**: If you had moved a button on your phone and then changed the language or the app color, NeonNav could close when you closed the search keyboard. That's fixed.

**New in 3.25.1:**

- **Typing on the vehicle's screen**: When you typed a destination on your vehicle's screen, the list of places could come up after the third letter and stop you from typing on. Now NeonNav waits until you're done. The places come after a short pause, or right away with the magnifying glass.

**New in 3.25, from the same day:**

- **The vehicle on the map signals before a turn**: Choose the pickup, the SUV or the sedan under Settings > Map > Arrow, and a small light on its back blinks before a turn or an exit, on the side you're going to. When you leave a roundabout, too. It goes by your route, not by your real turn signal, so see it as a reminder to use that one. On the vehicle's screen it takes a phone with Android 14 or newer. You can switch it off under Settings > Map > Turn signal.
- **Where am I?**: A screen for the moment you need help and have to say where you are. It shows the road and which way you're heading, the nearest intersection (on a highway, the last exit and the next one), the nearest town, your exact coordinates and, in many countries, the emergency number. In Britain and Ireland, the grid reference as well. NeonNav can read out where you are, with the coordinates slowly, digit by digit. It works without a signal, too, with the map your phone already has. Just ask "Where am I?", or open it in Settings, or in the quick panel on your vehicle's screen. NeonNav never calls anybody by itself.
- **Cities found as cities**: In Chicago, "Milwaukee" used to get you Milwaukee Avenue. Now it's the city. NeonNav looks for the town you mean, even when a street, a restaurant or a bus stop around you has the same name, whether you type it or say it. The names people use work, too: NYC, Vegas, NOLA. And when a part of your town shares its name with another town, like Georgetown in Washington, it asks first instead of just setting off.
- **Other routes on your vehicle's screen**: While you drive, the other ways to get there used to show only on your phone, and only with a TomTom key of your own. Now they're on your vehicle's screen, too, with how many minutes longer or shorter they are. Right from the start you see the ones from the route card, until you've passed the spot where they turn off. With a key, NeonNav also looks for new ones every three minutes, as before. Tap one and then Yes to take it, or pick it under Routes in the quick panel.
- **One voice for the whole trip**: If you use a voice pack of your own, you can now choose which voice says what the pack has no recording for, like the street names. Each pack remembers its own, so when you switch packs, both change. It can be one of NeonNav's voices or one from any speech app on your phone. Pick one that's close to the recordings, and it sounds like one voice all the way. Under Settings > Voice & sounds > Voice, tap your pack, then the line below it. If you don't choose one, everything stays as it was.
- **A light map by day, your theme at night**: Do you like Moonlight, Midnight, Sunset or Synthwave, but want a bright map in daylight? Pick your theme under Settings > Map, and right below it turn on "Light map by day". When it gets dark, your theme comes back by itself.
- **Which way you're heading**: The tag with the street's name now says your direction as well, like NW, on your phone and on your vehicle's screen. After a turn it waits a few seconds, so it doesn't jump back and forth.
- **It asks before a long detour**: On a trip, "stop in Boulder" now offers you the town, not a café that only has Boulder in its name. When a stop you name is more than five minutes out of your way, NeonNav tells you how many and asks first. And when you set off with "Hey Google, navigate to ..." and the place is more than 400 km (250 miles) away, or it isn't clear which one you mean, you see the route card first and tap GO yourself.
- **Say it in your own words**: "Petrol within 50 k's" means kilometers now, The Entrance in Australia keeps its "The", and "I don't want McDonald's" is a no, not a search for one. In ten other languages, NeonNav understands much more of what people really say, like "Vado a Siena", "Ohne Vignette nach Wien" or "Voy para Liberia".
- **The radar says where it can't see**: There are places NeonNav's weather radar doesn't reach, like parts of inland Australia or the south of Costa Rica. It used to show a time over an empty map there, as if it were dry. Now it says: "Radar isn't available here yet".
- **The way back stays free**: On the vehicle's screen, the note with your next turn could cover the way back while Settings, the quick panel or another list was open beside the map. It stays away there now. Android Auto shows your next turn at the top of the map anyway. New at the top of these lists: an X. It takes you straight back to the map, however deep you are in Settings.
- **Smoother, and better in small windows**: On the vehicle's screen, the map could hesitate for a moment when a new GPS position came in. On a test drive with this version, that happened far less often. In split screen on your phone, the speed sign, the next turn and the trip bar no longer cover each other. And a rare error we ran into while moving the divider no longer closes NeonNav.
- **Battery: one small step**: When you stand still, the map takes a break now (except with High performance). On two test drives, simulated on a computer, the processor had 0 to 5% less to do, so don't expect to notice it yet. If you use a TomTom key of your own, the traffic lines on the map are now fetched together instead of one by one. That should help more, but so far it's only worked out, not measured.
- **Small things**: When a search finds several shops of one chain, the nearest ones now show their street, too, if the map knows it. Save a second place under a name you've used already, like Gym, and NeonNav asks before it moves the first one. In England, you hear about a flood warning even if you start your trip right inside it. And if you search with your own TomTom key, places you save now get the name and spot they have on the open map, because TomTom doesn't let apps keep its own. What you saved before stays exactly as it is.

**Earlier:** 3.24: Moonlight, a calm night map, Sunset on the map, Five sounds for cameras, Move everything on your phone, Radar that's always up to date, The arrow turns first, Warnings without the voice, The next gas station, even if it's far · 3.22: A steadier map, Live weather from the radar, Sharper radar, Directions at the right moment, Ask by voice, Midnight theme and camera signs, The vehicle's screen, Small things · 3.21: New voices, Just ask, Your own recordings, Fuel prices, Your word for it, The vehicle's screen, Small things, Nicer and lighter · 3.20.1: Pinch to zoom, Re-center · 3.20: Battery, Roundabouts, Camera warnings, Zoom, Nicer rain, Flood warnings in England, Screenshot button, Small things · 3.19: Settings in your vehicle, Cameras, Routes your way, Turns, New looks, UK weather warnings, Crashes and closures near you, Small things · 3.18: Your own screen layout, Speed cameras, Speed sign, Vehicle screen, Small things · 3.17: Tap a business, More to mark on the road, Zoom, A livelier map, 3D vehicles, Smaller speed sign, Phone held sideways, Clearer street names · 3.16: Sedan, SUV or pickup, EV mode, Clearer exits, Better store search · 3.15.2: Smoother, quicker arrow, Smooth in busy cities, Easier street names, Weather on the vehicle screen, Easier updates, Speed sign on tablets · 3.15.1: Live weather shows light rain, Preview the weather · 3.15: Live weather, New Settings, Search settings, Easier traffic key, Eight new languages, Voice on time, Cooler on long drives · 3.14.5: Cruise on and off in one tap · 3.14.4: Crash fix, Stops on the way, Faster rerouting · 3.14.3: Other routes while you drive · 3.14.2: Easier on your battery, Better on foot · 3.14.1: Stays on your part of the route, Home and Work buttons, New in Settings · 3.14: Now in German and Hungarian, Updates in one tap, A living sky in cruise, Grass in parks and lawns, Tidier map · 3.13.2: Speed sign stays clear of the arrow, Easier-to-see arrow, Cruise looks more like a driving game · 3.13.1: Demo cruise

## Found a bug?

1. In NeonNav, go to **Settings → Help & feedback → Report a bug**.
2. Your email app opens with the details already filled in. Say what happened at the top and tap Send.

If NeonNav ever closes by itself, the next time you open it you'll get a **Send report** button that does the same. You can also email **neonnavsupport@gmail.com** directly.

The report has your NeonNav and Android version, your phone model, a few technical details (like how NeonNav was installed and whether you've added a traffic key) and any crash details. You see all of it before you send it. It doesn't include your location or saved places.

## Privacy

There's no account, and nothing is sent to the developer unless you send a bug report yourself. Maps, routes, search and weather come from free public services, and from TomTom if you add a traffic key. For directions, speed limits, searches and the weather on your route they get your exact position, where you're going and your route; while you drive without a route, your last few positions and a point up to 20 km ahead on your road are looked up for the speed limits there. The [privacy policy](PRIVACY.md#the-beta-version) names every service and what it gets. If you pick a natural voice, NeonNav downloads it once from Hugging Face (or this page as a backup), and your directions are then spoken entirely on your phone. Recordings you add yourself stay on your phone. If you tap the microphone, NeonNav listens until you've finished your sentence or answered its question, never by itself. Your phone's own speech recognition turns it into words. Depending on your phone and its settings, that happens on the phone or at the company that makes it, such as Google; NeonNav keeps neither the sound nor the words. A place you ask for is looked up like one you type. When you look for fuel in France, the official price list is asked for the map squares you look in (about 11 by 8 km), never for your exact position; Italy's and Spain's lists come as one file for the whole country, so your position isn't sent. With Live weather on (Settings → Map), the rain and snow on the map come from Open-Meteo and MET Norway, looked up only by area (about 10 km across), never by your exact position, about every 15 minutes. When you tap a business, its hours, address and phone are looked up on OpenStreetMap and a street photo on Mapillary, by the business's name and spot, never yours. Spots you mark on the road stay on your phone, and so does the place where you parked when NeonNav offers to move your saved Home, Work or another saved place there. Speed cameras are built into the app, so nobody is asked where you're driving to find them, and a camera file you add yourself stays on your phone. Railroad crossings and speed bumps on your route are looked up by map square (about 9 km across). Weather warnings in the UK and flood warnings in England come as one list each for the whole country, so your route isn't sent for them. Screenshots you take with NeonNav's own button have the place, time, direction and speed in them, and stay on your phone until you share them. With a traffic key, TomTom gets your position, your destination and your route too. Only crashes and closures around you are looked up by an area (about 25 km across). If you pick someone for arrival texts, NeonNav sends them from your own number. If Android's own backup is switched on, your phone can keep a copy of your settings and saved places in your own Google account. When you open NeonNav (at most every half hour), it also checks this page to see if there's a newer version. It only reads the version number and sends nothing about you. If you tap Download update, the new version is downloaded from this page.

## Make your own voice pack

A voice pack is a ZIP (or TAR.GZ) file with a short sound for each phrase, as MP3, M4A, OGG or WAV. Record what you like and leave out what you don't: for everything that's missing, another voice steps in, and it says the street names too. Right under your pack you can choose which one, and each pack remembers its own. Then add it in **Settings → Voice & sounds → Voice → Add a voice pack**. Only use recordings you made yourself or are allowed to use. They stay on your phone.

| Name of the file | What to say |
|---|---|
| `TurnLeft`, `TurnRight`, `KeepLeft`, `KeepRight`, `ExitLeft`, `ExitRight`, `Straight`, `uturn` | Turn left, turn right, ... continue straight, make a U-turn |
| `200`, `400`, `800`, `1500` | In 0.1 miles, in a quarter mile, in half a mile, in one mile |
| `200meters`, `400meters`, `800meters`, `1000meters`, `1500meters` | The same in meters |
| `Roundabout`, then `First` to `Seventh` | At the roundabout, take the first exit, ... take the seventh exit |
| `AndThen` | And then (between two turns) |
| `StartDrive`, `Arrive`, `TickerPoints` | Setting off, you've arrived, finding a new route |
| `Police`, `ApproachSpeedCam`, `ApproachRedLightCam`, `ApproachAccident`, `ApproachTraffic`, `ApproachHazard` | Police ahead, speed camera ahead, ... hazard ahead |

More than one for the same phrase? Number them (`TurnLeft1`, `TurnLeft2`): NeonNav picks one each time.

## Voices

The natural voices are computer-generated: [Phonon](https://huggingface.co/gradium/phonon-31m-en) by Gradium, [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

## Fuel prices

France: [DGCCRF, prix-carburants.gouv.fr](https://www.prix-carburants.gouv.fr/), [Licence Ouverte 2.0](https://github.com/etalab/licence-ouverte/blob/master/LO.md). Italy: [MIMIT, Osservaprezzi carburanti](https://www.mimit.gov.it/it/open-data/elenco-dataset/carburanti-prezzi-praticati-e-anagrafica-degli-impianti), [IODL 2.0](https://www.dati.gov.it/content/italian-open-data-license-v20). Spain: [Origen de los datos: Ministerio para la Transición Ecológica y el Reto Demográfico](https://geoportalgasolineras.es/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). NeonNav tells you when a price is older, leaves out very old ones and ones that look like a typing mistake, and tidies up names and addresses. Pick your fuel in **Settings → Vehicle → Fuel**. The lists for Italy and Spain are about 8 MB each and come once a day at most, only when you look for fuel there.

## Speed camera data

The speed and red-light cameras in NeonNav come from OpenStreetMap: © OpenStreetMap contributors, [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/). The list itself is here for anyone: [speed-cameras.csv](speed-cameras.csv). Missing one? Add it on [openstreetmap.org](https://www.openstreetmap.org) and it comes with a later update.

## Flood data

The flood areas and flood warnings for England come from the Environment Agency: © Environment Agency copyright and/or database right 2026. All rights reserved. [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). This uses Environment Agency flood and river level data from the real-time data API (Beta). Warnings can be late or incomplete, so always go by what you see on the road.

## Uninstalling

Uninstall NeonNav like any other app. If you're done with UnknownAuto and Shizuku too, uninstall them and turn off **Developer options** in your phone's Settings.
