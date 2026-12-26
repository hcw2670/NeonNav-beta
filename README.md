# NeonNav beta

**Neon, game-style navigation for Android Auto.** Real turn-by-turn directions on a glowing night map, made to feel like driving through a video game. Free, no account, no ads.

- **Neon map** with 3D buildings, NeonNav's own business icons and a game-style font
- **Natural voices:** 10 voices with names, American and British (in English), that sound like a real person, made right on your phone so they work with no signal, plus speed limits and lane hints
- **Just ask:** tap the microphone and say "coffee along my route" or "take me home", on your phone and on your car's screen, in all 12 languages
- **Your own recordings:** let your own voice give the directions ([how to make a voice pack](#make-your-own-voice-pack))
- **Live traffic** in orange and red right on your route (with a free TomTom key)
- **Live weather radar** from the National Weather Service in the US and RainViewer everywhere else, and it can stay on while you drive
- **Live weather on the map:** rain, snow, a winter mix, freezing rain, hail and storms, each with its own look, as they really fall where you are, on your phone and on your car's screen
- **A way without tolls:** shown beside the fastest one, with how much longer it takes, and your trip stays off toll roads when you pick it
- **Your next turn over the music:** when another app fills your car's screen, the next turn comes up there as the voice says it
- **Fuel prices** in France, Italy and Spain, with the cheapest station one tap away
- **Warnings on your route:** severe weather in the US and the UK, and floods in England
- **Works outside the US:** km/h or mph, speed signs that match the country, and roundabouts that go the right way in left-side countries like Australia and the UK
- **Your car's screens:** the main Android Auto screen, and the one behind the steering wheel in cars that support it
- **Quick Go:** press and hold the map to start driving there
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

**Latest version: 3.24**

## Download

**[Download NeonNav-3.24.apk](https://github.com/hcw2670/NeonNav-beta/raw/main/NeonNav-3.24.apk)**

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
On your phone, tap **[Download NeonNav-3.24.apk](https://github.com/hcw2670/NeonNav-beta/raw/main/NeonNav-3.24.apk)**. Don't tap the file to install it yet.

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
1. In UnknownAuto, tap **Load APK or XAPK…** and pick `NeonNav-3.24.apk` (usually in Downloads).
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

**Updating from 3.13.2 or older, or prefer to do it by hand?** Download **[NeonNav-3.24.apk](https://github.com/hcw2670/NeonNav-beta/raw/main/NeonNav-3.24.apk)**, then in UnknownAuto tap **Load APK or XAPK…** and pick the file with the newest version number.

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

## What's new in 3.24

- **Moonlight, a calm night map**: A new look for the map: gray roads in the light of the moon, quiet shadows and no neon. Your route is blue. Pick it in Settings > Map > Map theme > Moonlight. It's a night map, so it stays dark by day too, like Midnight and Black. Go back to another theme, and the color your app had comes back with it.
- **Sunset on the map**: With the Neon theme, the light map no longer turns into the dark one from one second to the next. It darkens softly with the light outside, and brightens again in the morning. On your phone that happens by itself. On the vehicle's screen, pick Settings > Map > Day or night map > By the sun. With Auto, your vehicle still says when it's day or night, but as long as it's light outside, the dark map is easier to read now.
- **Five sounds for cameras**: Pick what you hear right before a camera warning: Settings > Speed & cameras > Camera sound. There's a beep, two tones, a hint of a siren, a radar ping and a neon chime, and each one plays when you tap it. With the beep, everything stays as it was, and most of the time you just hear the voice.
- **Move everything on your phone**: The box with your next turn and the trip bar can be moved now too, just like the buttons. Drag them where you want them, make them bigger or smaller, and Reset puts everything back. It's in Settings > Screen layout > Move the buttons. Upright, sideways and unfolded: each keeps a layout of its own. On the vehicle's screen, Android Auto decides where these two go.
- **Radar that's always up to date**: On the vehicle's screen, the radar now shows the newest picture while you drive. It renews itself, comes along on long trips and tells you how old it is. When you're parked, the last 50 minutes play as before.
- **The arrow turns first**: In a corner, the arrow or the vehicle on the map can now turn first, and the map follows a moment later. It's off until you turn it on: Settings > Map > Arrow turns first. On the vehicle's screen it takes a phone with Android 14 or newer.
- **Warnings without the voice**: Rather read them than hear them? For weather warnings, speed limit drops, sharp curves, crashes and traffic, low fuel and the spots you marked, you can now choose: Voice and screen, Screen only or Off. Each one is where it belongs, for example Settings > Weather radar > Weather warnings and Settings > Speed & cameras > Speed limit drops. Turns and camera warnings stay as they are.
- **The next gas station, even if it's far**: Ask for gas within 5 miles where there is none, and NeonNav no longer leaves it at that. It tells you which station is the nearest and how far it is, and asks if you want to go there.
- **Winter weather you can tell apart**: Snow, a winter mix, freezing rain and hail each have a look of their own now, day and night. Snow falls in soft flakes, with a real crystal now and then. A winter mix is short white streaks with flakes in between, hail is round white stones that bounce, and in freezing rain frost grows in from the edges of the map. By day the light map turns gray in heavy weather, so you can see it all. See it any time: Settings > Map > Preview the weather.
- **A way without tolls**: When the fastest way has tolls, NeonNav now also shows you one without, if there's a good one, and how much longer it takes. You don't need a traffic key for it. Pick it, and the whole trip stays off toll roads, even after a missed turn.
- **Your next turn, over the music**: When your music or another app fills the vehicle's screen, your next turn now comes up there right when the voice says it. A few seconds later the screen is yours again.
- **Finds the right place**: Ask for a place by voice, and NeonNav gets the right one far more often: towns with a new name, streets with a number for a name, the nearest store of a chain, a food court. And when it isn't sure, it asks you before it sets off.
- **Home is where you park**: Does your trip home end a few houses too early? If you park a little way from your saved Home, NeonNav offers to move it there. The same goes for Work and your other saved places. It only asks while you're standing still, and a no is a no.
- **Talk the way you talk at home**: NeonNav understands much more everyday English from Britain, Ireland, Australia, New Zealand, India, South Africa and Singapore. "The nearest A&E" is a hospital in Britain, and a "garage" in South Africa is where you fill up. In Spanish it now knows many more everyday words from Spain and Latin America.
- **Parking lots and side streets**: Out of a parking lot, on side streets and on the road beside a highway, NeonNav follows you better and jumps to the wrong street less often. High performance runs evenly now, and when your phone can't keep up, it takes a break by itself. And if the map on the vehicle's screen should ever stand still, it starts again by itself within seconds.
- **You asked for it**: Buttons you put at the bottom of the vehicle's screen stay there during a trip, beside the arrival box. Day and night can follow the sun instead of your headlights: on the vehicle's screen, Settings > Map > Day or night map > By the sun. Pick one word for every roundabout in Settings > Voice & sounds > Word for roundabouts. In the US, distances are in feet up to a thousand. And at a red light, or with your phone's screen off, NeonNav has less to do, which is easier on the battery.

**Earlier:** 3.22: A steadier map, Live weather from the radar, Sharper radar, Directions at the right moment, Ask by voice, Midnight theme and camera signs, The vehicle's screen, Small things · 3.21: New voices, Just ask, Your own recordings, Fuel prices, Your word for it, The vehicle's screen, Small things, Nicer and lighter · 3.20.1: Pinch to zoom, Re-center · 3.20: Battery, Roundabouts, Camera warnings, Zoom, Nicer rain, Flood warnings in England, Screenshot button, Small things · 3.19: Settings in your vehicle, Cameras, Routes your way, Turns, New looks, UK weather warnings, Crashes and closures near you, Small things · 3.18: Your own screen layout, Speed cameras, Speed sign, Vehicle screen, Small things · 3.17: Tap a business, More to mark on the road, Zoom, A livelier map, 3D vehicles, Smaller speed sign, Phone held sideways, Clearer street names · 3.16: Sedan, SUV or pickup, EV mode, Clearer exits, Better store search · 3.15.2: Smoother, quicker arrow, Smooth in busy cities, Easier street names, Weather on the vehicle screen, Easier updates, Speed sign on tablets · 3.15.1: Live weather shows light rain, Preview the weather · 3.15: Live weather, New Settings, Search settings, Easier traffic key, Eight new languages, Voice on time, Cooler on long drives · 3.14.5: Cruise on and off in one tap · 3.14.4: Crash fix, Stops on the way, Faster rerouting · 3.14.3: Other routes while you drive · 3.14.2: Easier on your battery, Better on foot · 3.14.1: Stays on your part of the route, Home and Work buttons, New in Settings · 3.14: Now in German and Hungarian, Updates in one tap, A living sky in cruise, Grass in parks and lawns, Tidier map · 3.13.2: Speed sign stays clear of the arrow, Easier-to-see arrow, Cruise looks more like a driving game · 3.13.1: Demo cruise

## Found a bug?

1. In NeonNav, go to **Settings → Help & feedback → Report a bug**.
2. Your email app opens with the details already filled in. Say what happened at the top and tap Send.

If NeonNav ever closes by itself, the next time you open it you'll get a **Send report** button that does the same. You can also email **neonnavsupport@gmail.com** directly.

The report has your NeonNav and Android version, your phone model, a few technical details (like how NeonNav was installed and whether you've added a traffic key) and any crash details. You see all of it before you send it. It doesn't include your location or saved places.

## Privacy

There's no account, and nothing is sent to the developer unless you send a bug report yourself. Maps, routes, search and weather come from free public services, and from TomTom if you add a traffic key. For directions, speed limits, searches and the weather on your route they get your exact position, where you're going and your route; while you drive without a route, your last few positions and a point up to 20 km ahead on your road are looked up for the speed limits there. The [privacy policy](PRIVACY.md#the-beta-version) names every service and what it gets. If you pick a natural voice, NeonNav downloads it once from Hugging Face (or this page as a backup), and your directions are then spoken entirely on your phone. Recordings you add yourself stay on your phone. If you tap the microphone, NeonNav listens until you've finished your sentence or answered its question, never by itself. Your phone's own speech recognition turns it into words. Depending on your phone and its settings, that happens on the phone or at the company that makes it, such as Google; NeonNav keeps neither the sound nor the words. A place you ask for is looked up like one you type. When you look for fuel in France, the official price list is asked for the map squares you look in (about 11 by 8 km), never for your exact position; Italy's and Spain's lists come as one file for the whole country, so your position isn't sent. With Live weather on (Settings → Map), the rain and snow on the map come from Open-Meteo and MET Norway, looked up only by area (about 10 km across), never by your exact position, about every 15 minutes. When you tap a business, its hours, address and phone are looked up on OpenStreetMap and a street photo on Mapillary, by the business's name and spot, never yours. Spots you mark on the road stay on your phone, and so does the place where you parked when NeonNav offers to move your saved Home, Work or another saved place there. Speed cameras are built into the app, so nobody is asked where you're driving to find them, and a camera file you add yourself stays on your phone. Railroad crossings and speed bumps on your route are looked up by map square (about 9 km across). Weather warnings in the UK and flood warnings in England come as one list each for the whole country, so your route isn't sent for them. Screenshots you take with NeonNav's own button have the place, time, direction and speed in them, and stay on your phone until you share them. With a traffic key, TomTom gets your position, your destination and your route too. Only crashes and closures around you are looked up by an area (about 25 km across). If you pick someone for arrival texts, NeonNav sends them from your own number. If Android's own backup is switched on, your phone can keep a copy of your settings and saved places in your own Google account. When you open NeonNav (at most every half hour), it also checks this page to see if there's a newer version. It only reads the version number and sends nothing about you. If you tap Download update, the new version is downloaded from this page.

## Make your own voice pack

A voice pack is a ZIP (or TAR.GZ) file with a short sound for each phrase, as MP3, M4A, OGG or WAV. Record what you like and leave out what you don't: for everything that's missing, NeonNav's own voice steps in, and it adds the street names too. Then add it in **Settings → Voice & sounds → Voice → Add a voice pack**. Only use recordings you made yourself or are allowed to use. They stay on your phone.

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
