# NeonNav privacy policy

Effective December 28, 2026. Contact: neonnavsupport@gmail.com

This policy covers NeonNav from Google Play. The beta from this GitHub page has no ads and no purchases and uses other services: see [The beta version](#the-beta-version). NeonNav is a navigation app for phones and Android Auto. There's no account, and NeonNav has no servers of its own that store information about you.

## Your location

NeonNav uses your phone's location to show where you are, give directions and reroute you. To plan routes and fetch map information, it sends locations (where you are, where you're going and points along the route; while you drive without a route also your last few positions and a point 3 to 20 km ahead on your road, for the speed limits there) to these services:

- Stadia Maps: routes, speed limits, search and parking. And if you search with your own TomTom key, the spot of a place you drive to or save, for its name and spot on the open map (TomTom doesn't let apps keep its own)
- OpenFreeMap: map tiles
- Amazon Web Services: pictures of the hills, looked up by map squares of about 5 km or bigger
- Open-Meteo: weather at points along your route, the start and the destination included, and, with Live weather on, the current weather where you are, looked up by area (about 10 km across) about every 15 minutes, never by your exact position
- Rainbow Weather: the weather radar outside the US
- US National Weather Service: the radar in the US (or Iowa State University when it doesn't answer) and weather alerts at points along your route there
- MeteoAlarm (EUMETNET): the Met Office's weather warnings in the UK, downloaded as one list for the whole country, so your location and route aren't sent
- Environment Agency: flood warnings in England, also one list for the whole country
- Overpass.ch and Private.coffee (OpenStreetMap data): railroad crossings and speed bumps along your route, looked up by map square (about 9 km across), never by your exact position. When you ask for them, also gas, charging, hospitals, pharmacies, rest areas, car washes and train stations farther away when there are none near you, for a spot rounded to about 10 km. Speed and red-light cameras are built into the app and aren't looked up. When you tap a business on the map, its hours, address, phone and website are looked up here too, by the business's name and spot, never yours
- Mapillary: a street photo of a business you tap, looked up by the business's spot, never yours
- The official fuel price lists of France, Italy and Spain: only when you look for fuel in one of these countries. The French list gets the map squares you look in (about 11 by 8 km), never your exact position; Italy's and Spain's are downloaded as one list for the whole country, so your location isn't sent
- Missouri Department of Transportation: road conditions in Missouri, also one list for everybody
- MET Norway: with Live weather or the radar zoom-out on, the hourly forecast (to see rain, snow or storms near you), looked up by area (about 10 km across), never by your exact position
- TomTom, only if you add your own TomTom key: where you are, where you're going and your route (without a route also a point 3 to 20 km ahead on your road), for live traffic, parking, stops on the way (and what you look for there) and speed limits; crashes and closures near you, for an area about 25 km across; and, if you leave it switched on, place searches (what you type or say, and where you are so nearby places come first)

These services also see your phone's IP address, as any website does. NeonNav never sells your location.

## Ads

The free version shows ads from Google AdMob on the phone. AdMob collects your IP address (which suggests a general area), your phone's advertising ID, how you interact with ads, and diagnostic information, and uses them for advertising, analytics and fraud prevention. In the EU, UK and Switzerland, NeonNav asks for your consent first, and you can change your choice any time in Settings → Ad privacy choices. You can reset or delete your advertising ID in your phone's settings. Plus, Pro and Lifetime have no ads. See [how Google uses information from apps that use its services](https://policies.google.com/technologies/partner-sites).

## Purchases

Google Play handles all payments. NeonNav only learns which plan you have, never your card details.

## Voices

If you pick a natural voice, NeonNav downloads the voice files once from Hugging Face (or GitHub as a backup). Directions are then spoken entirely on your phone. Recordings you add yourself (a voice pack) stay on your phone and aren't part of its backups.

## Speaking to NeonNav

NeonNav uses the microphone only after you tap its microphone button, until you've finished your sentence or answered its question, and never by itself. Your phone's own speech recognition turns what you say into words. Depending on your phone and its settings, this happens on the phone or at the company that makes the speech recognition, such as Google, under that company's privacy policy. NeonNav passes along only general words to listen for (such as "gas station"); names of your saved places and recent destinations are used only when the recognition happens on the phone. NeonNav keeps neither the sound nor the words. A place you ask for is looked up like one you type, so its name goes to the place search.

## Kept on your phone

Your settings, saved places, recent destinations, parking spot, the place where you parked when that's 50 to 400 meters from a saved place you had driven to (so NeonNav can offer to move the saved place there; it's dropped once you've answered, or after about two weeks) and the saved places you said no for, the spots you mark on the road, drives you record in Settings → Performance (they leave your phone only when you share them yourself), the name and number of the person you pick for arrival texts, a speed camera file you add, screenshots you take with NeonNav's own button (each has the place, time, direction and speed in it, so sharing one shares those too), downloaded voices, voice recordings you add and offline maps are kept on your phone. If Android's own backup is switched on, your phone can also keep a copy in your own Google account, except of the screenshots and voice recordings. Uninstalling NeonNav or clearing its data deletes them from your phone. Screenshots you save to your phone's gallery are ordinary pictures there: other apps and your photo backup can see them, and they stay when you uninstall NeonNav.

The roads you drive without a destination, with their names, speed limits and the day, but not the time, are remembered on your phone for seven days, so NeonNav has to look up less on roads you drive often. They're never sent anywhere and never part of a backup. After seven days they're no longer used, and they're deleted the next time you open NeonNav. You can delete them sooner with "Clear cache" in your phone's settings for NeonNav.

If you allow it, NeonNav reads your vehicle's speed and its fuel or battery level through Android Auto. They're only used on your phone.

## Bug reports

Only if you choose to send one, your email app sends us NeonNav's version, your phone model, your Android version, a few technical details (the Android Auto version, how NeonNav was installed, the map engine, whether your vehicle's screen is connected, whether you've added a traffic key and TomTom's last error) and any crash details. You see all of it before you send it. It doesn't include your location or saved places. We use reports only to fix problems, and will delete yours if you ask.

## Children

NeonNav is meant for drivers and isn't directed at children.

## Security

NeonNav connects to these services over encrypted connections (HTTPS).

## Your choices

Email neonnavsupport@gmail.com to ask what we hold about you (usually nothing beyond a bug report email) or to have it deleted.

## Changes

If this policy changes, the new version will be posted at this same link with a new effective date.

## The beta version

The beta from this GitHub page has no ads and no purchases. Voices, Speaking to NeonNav, Kept on your phone, Bug reports and Security above apply to it too. It uses these services:

**These get your exact location**

- FOSSGIS (valhalla1.openstreetmap.de, routing.openstreetmap.de) and the OSRM project (router.project-osrm.org), free servers with OpenStreetMap data: where you are, where you're going and points along the route, for directions, lanes, traffic lights and speed limits. While you drive without a route, or where its speed limit isn't known, your last few positions and a point 3 to 20 km ahead on your road go there, for the names and speed limits of the road ahead: when you set off, turn off or get to the end of that stretch, and every few seconds while it isn't clear which road you're on
- Photon by komoot: what you type or say in a search, and where you are so nearby places come first. Also a spot you pick on the map, your destination when you look for parking, and where you are when you set Home or Work on your phone while standing still, for the address of that spot. And if you search with your own TomTom key, the spot of a place you drive to or save, for its name and spot on the open map (TomTom doesn't let apps keep its own)
- Open-Meteo: points along your route, the start and the destination included, for the weather there
- US National Weather Service: points along your route in the US, for weather alerts
- TomTom, only if you add your own TomTom key: where you are, where you're going and your route (without a route also a point 3 to 20 km ahead on your road), for traffic, parking, stops on the way (and what you look for there) and speed limits. Also what you type or say in the main search, unless you switch that off

**These only get an area**

- OpenFreeMap: the map itself, in squares of about 1 to 2.5 km or bigger
- Amazon Web Services: pictures of the hills, in squares of about 5 km or bigger
- Open-Meteo and MET Norway: the weather where you are, for an area about 10 km across
- The US National Weather Service (or Iowa State University when it doesn't answer) in and near the US, RainViewer everywhere else: the weather radar, in squares of about 50 km or bigger. With Live weather on, one such square is also looked up now and then while you drive, so the rain on the map is the rain that's really there
- overpass-api.de and overpass.kumi.systems (OpenStreetMap data): railroad crossings and speed bumps along your route, for map squares about 9 km across, and gas, charging, hospitals, pharmacies, rest areas, car washes and train stations farther away when there are none near you, for a spot rounded to about 10 km
- France's official fuel price list, only when you look for fuel there: map squares of about 11 by 8 km
- TomTom, only with your own key: crashes and closures near you, for an area about 25 km across, and the colors of slow roads, by map squares

**These get a business you tap, never where you are**

- Nominatim, OpenStreetMap's own search, or one of the two OpenStreetMap servers above if it finds nothing: its name and spot
- Mapillary: its spot, for a street photo

**These get nothing about you**, only a request for the same list or file everybody gets

- MeteoAlarm, the Environment Agency, the Missouri Department of Transportation, Italy's and Spain's fuel price lists, Hugging Face and GitHub (voices and updates)

All of them see your phone's IP address, as any website does.

If you pick someone for arrival texts, the beta sends them from your own number as normal texts: your arrival time and the name of the place you're going to. The first one of a trip only goes out when you say so. If you then run 5 minutes late or more, up to two updates follow by themselves, unless you switch that off.
