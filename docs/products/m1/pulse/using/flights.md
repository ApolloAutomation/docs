---
title: Flight Tracker (Apollo Automation Pulse)
description: "The planes flying near a spot you pick, on the main board or in the second area: the nearest plane's flight, airline, route, type, height, speed, distance, and direction, and a list of the nearest."
---
# Flight Tracker (Apollo Automation Pulse)

The Flight Tracker is a display the panel can show in place of the scoreboard: the planes in the sky near a spot you pick. Pick it for the main board under **Showing** in the Panel card on the device page, or for the [second area](../panel-sizes/#the-second-area) under **Shows**. There's nothing to sign up for: the flight data comes from free services that need no account or key.

Home Assistant's entities keep following the scoreboard's game while the Flight Tracker is on the panel.

## Set it up

The device page has a **Flight Tracker** card. It needs a home location before it shows any planes.

1. Under **Home location**, type a town, a ZIP or postal code, or a latitude and longitude like **40.64, -73.78**, and tap **Find**.
2. For a town or a code, your browser looks it up and lists what it found, like **Brooklyn, New York, United States** and **Brooklyn, Iowa, United States**. Tap the right one. When there's only one, it's picked for you. A latitude and longitude goes straight to the panel.
3. Pick how far from home a plane can be under **Within**: 5 to 100 miles, or 5 to 150 km outside the US and UK. A new panel starts at 10 miles.
4. Choose **Flight Tracker** under **Showing** in the Panel card, or under **Shows** for the second area.

With [Rotate displays](../device-page/#rotate-displays) on, the Flight Tracker is skipped with no home location, with no planes near even at the widest distance it reads, and while it can't reach any of its sources. It reads planes just before its turn.

The home is [Weather](../weather/)'s too: setting or clearing it in the Flight Tracker card or the Weather card changes both.

**Planes near** shows the spot the panel has, with **Clear** to remove it. The line at the bottom of the card says what the panel is doing, like **12 planes nearby, from Flightradar24.**

![The Flight Tracker card](/assets/m1-pulse-page-flight-tracker.png)

*The Flight Tracker card on the device page.*

Under that line, the card shows a photo of the plane on the panel's card, from Planespotters.net, with its callsign and the photographer's name. Tap the photo or the name to open the photo's page on Planespotters.net. Your browser looks the photo up itself, by the plane's address and then its registration, and keeps what it found while the page is open. A plane with no photo there shows none.

The panel uses your time zone's units: in the US and UK time zones feet, mph, and miles, and elsewhere meters, km/h, and km.

**Your own receiver** is optional: an ADS-B receiver on your home network. For tar1090 its address is enough, like **192.168.1.50**; for PiAware, give its whole aircraft.json address. See [Your own receiver](#your-own-receiver).

## What the panel shows

The nearest plane's card has:

- its callsign, like **DAL2503**, or its registration when it has no callsign, in red during an emergency (squawk 7500, 7600 or 7700, or an emergency the plane declares; an air ambulance's lifeguard flag or low fuel isn't one)
- the airline, like **Delta**, or the aircraft type for a private plane
- the route, like **ORD-LGA**, in gold, when it's known; otherwise the flight number, like **DL2503**, when it isn't the same as the callsign, or else the registration, like **N123AB**, when the top line isn't already showing it, and nothing when there's neither
- the aircraft type, like **Airbus A220-300** (the code alone, like **BCS3**, on one 64x64 panel)
- the altitude and the ground speed
- how far away it is and in which direction, like **2.4 mi SW**
- except on a 64x64 area, whether it's climbing, descending, or level

On a card 128 wide or more, a plane with a known route still shows its flight number, like **WN1678**, in gray under the airline's name, or its registration when the flight number would only repeat the callsign.

![Nearest plane: callsign, airline, route, type, height](/assets/m1-pulse-flights-card-128x64.webp)

*The nearest plane's card, 128x64. The airline's code stands in for its logo. A sample plane. Drawn by the panel's software.*

The route names its airports' places, the way the ticker says it. On a card 128 wide or more (one 128x64 panel, either half of two rows of two, three or four panels in a row, and the full-screen card), the route takes two gold lines, and both always take the same form, the fullest one that fits on both. First the city, with the airport's own name where a city has more than one busy airport, and the code, like **Louisville (SDF)** and **to Chicago O'Hare (ORD)**, or **to London Heathrow (LHR)** on the full-screen card; then the city and the code, like **Louisville (SDF)** and **to Chicago (ORD)**; then the city alone, like **Los Angeles** and **to Tokyo**, with the codes left to the ticker. One line never shows a code while the other shows a place that would have fit alone.

When a city alone is still too long, the second line leaves off its **to** first, like **Atlanta** and **Fort Lauderdale**. A city too long for its line even then drops a last word that only says what kind of place it is (**Island**, **Islands**, **Atoll**, or **City**), or everything after its last hyphen, like **Dallas** for Dallas-Fort Worth or **to Hilton Head** for Hilton Head Island. A word is never cut, and a name never shrinks to a lone word like **Fort** or **Saint**. Only when that still doesn't fit does that line show its code, like **to ECP** for Panama City Beach on a 128-wide card; the route shows both codes, like **SDF-ORD**, only when neither line has room for a place. When both ends are in the same city, the lines name the airports the same way rather than repeating the city, like **Boeing Field (BFI)** and **to Sea-Tac (SEA)**, or **Boeing Field** and **to Sea-Tac**.

The two lines keep a clear row between them, and the second ends a row above the aircraft type, so the parentheses and letters that hang below a line, like **g**, **p**, and **y**, never touch the line under them. To make room for the names, the plane's picture beside them gets a little narrower, with a small gap so its scene never touches the words. The names come first: when a big jet's picture, like a 777 or a 747, would cost a name, the card draws a smaller airliner's picture instead, and the type line still says what the plane is. On the full-screen card, the flight number sits after the airline's name, or with a clear gap after the route's first or second line when the airline's name is long, and is left off when neither has room. On a 64x64 area the card keeps the codes. The ticker always names the places in full, like **Louisville (SDF) to Chicago O'Hare (ORD)**, and the full-screen list of nearby planes keeps the codes.

The place is the city people know the airport by, from a table of about 4,000 airports with scheduled flights built into the panel, so it needs no internet and asks no one: **Louisville** for SDF, **Chicago** for ORD, **Tokyo** for Narita. Most accented letters show as they're written, like **São Paulo** or **Reykjavík**; a name with letters the panel can't draw is spelled in plain letters, like **Lodz** for Łódź. An airport that changed its code, like West Palm Beach (PBI, now DJT), is found by either. An airport the table doesn't have, or a code the panel doesn't know, shows its code alone, like **to QQQ**.

The card also shows the airline's logo and a picture of the plane.

- **The logo** is the airline painted on the plane, like Delta's red triangle. A flight that Republic flies for American shows American's logo, with **Republic** as the airline's name, when Flightradar24 says so. Until the logo comes in, or for an airline whose logo is only a long name or can't be found, the airline's code shows in its place, like **WN** for Southwest or **EJA** for NetJets.
- **The picture** is the plane's shape from the side, bigger for bigger planes: a four-engine jumbo, a twin-aisle jet, a single-aisle jet, a regional jet, a turboprop airliner, a business jet, a small twin or single propeller plane, a helicopter, a fighter, a military transport, or a plain plane when the type isn't known. It faces the way the plane is flying, and its tail is in the airline's color. A glider gets the small propeller plane. A balloon, an airship, a drone, or skydivers get no picture.
- **On a 64x64 area** the logo and a smaller callsign share the top, with the route or flight number under the callsign, then the picture, then the type code and the speed, the altitude, and where it is. The airline's name is left to the ticker. A plane with no airline the panel knows, like a private plane, has no logo: its callsign is small with the route or flight number under it, or big when it has neither, and the picture is under that.
- **On 128 wide and more**, the logo is at the top right, after the airline's name, and the picture is right of the route and the type. A type name too long for its space leaves off its maker, like **737 MAX 8**.

![Nearest plane on one 64x64 panel](/assets/m1-pulse-flights-card-64x64.webp)

*The card on one panel, 64x64. The airline's code stands in for its logo. A sample plane.*

The list of the nearest planes, nearest first, has each one's callsign, type code, altitude, and distance, or only the callsign and the distance where the list is one panel wide. Its first line says how many planes are nearby.

<div class="grid" markdown>

<figure markdown="span">
![Planes nearby on one 64x64 panel](/assets/m1-pulse-flights-list-64x64.webp)
<figcaption>One panel, 64x64</figcaption>
</figure>

<figure markdown="span">
![Planes nearby, as a list](/assets/m1-pulse-flights-list-128x64.webp)
<figcaption>Wide, 128x64</figcaption>
</figure>

</div>

*The list of the nearest planes.*

**The picture has a scene behind it.** Every card shows the plane's picture, in the airline's color, flying over a small landscape under a sky colored for the time of day at your home. On the full-screen card the picture is the same plane two or three times as big, flying over a scene as wide as the panel.

- **The time of day** comes from how high the sun is over your home. At midday the sky runs from deep blue at the top to a paler blue at the horizon. Toward sunset it turns purple, then red, then gold at the horizon, with the glow on the side the sun is setting; sunrise is rose and peach, with the glow on the other side. After dusk the sky goes dark blue, the stars and the moon (in its phase) come out, and the land turns to a dark outline with a few warm lights. On the full-screen card and the tall band over a note, the sun itself shows, low near sunrise and sunset and high at midday, and it moves aside so the plane never covers it.
- **The weather** follows [Weather](../weather/) when it's set up and has read the forecast for the same home: clear, partly cloudy, or overcast, with rain, snow, or fog. Partly cloudy days have a few thin streaks of cloud, lit orange or rose when the sun is low. Overcast greys the whole sky under a low cloud deck and hides the sun, moon and stars. Rain and snow fall over that, and fog pales the lower half of the scene. Wind streaks show on a gusty day. Without Weather the clouds are made up, and they change every ten minutes.
- **The scenery** is one of five, picked from your home's location so the same home always has the same view: rolling hills, mountains, a city skyline with lit windows and a red light on a mast at night, a coast with water that mirrors the sky and, while the sun is low, catches a few glints that drift with the shore, or plains with a few trees. Larger boxes add a hazy second ridge in the distance. The land slides slowly past under the plane, the far ridge more slowly than the near one.

**The picture moves.** The plane rides a slow wave up and down where there's room, a helicopter's rotor and a propeller plane's propellers turn, and a jet leaves a short dashed contrail as clouds drift past it. A few birds glide across now and then by day. A plane whose type isn't known keeps a still picture.

![Plane card with the drawn plane flying](/assets/m1-pulse-flights-sky-128x64.gif)

*The card at night, 128x64, with the plane riding its wave. The airline's code stands in for its logo. A sample plane.*

Everything moves slowly and stays dim, so the plane is always the brightest thing in the picture and nothing flashes. A thin dark outline keeps the plane clear of the scene, and the sky high up is never as bright as the plane's body. A rotor or a propeller takes a small step four times a second, the mast light is on for a second and off for a second, and a star dims a little for a moment every few seconds. During the night hours, and while **Off or dim** has dimmed the panel, the whole scene holds still.

The notes the Flight Tracker shows instead of a plane, like **Looking for planes**, have a band of the same scene, with no plane in it, above their words when the area is at least 64 LEDs tall.

![Looking for planes](/assets/m1-pulse-flights-looking-128x64.webp)

*Looking for planes, 128x64, under a band of the night scene.*

On three panels in a row, when the plane on the card is the only one nearby, the list beside it says **No others**.

On a card 128 wide or more, an airline's name too long for the room beside a long callsign is left off rather than cut (the logo still shows), and a plane whose type isn't known shows its registration on the type's line, like **N123AB**, or **Type unknown** when there's none.

A plane with no airline, like a private plane, shows its type once on a card 128 wide or more. The spot for the airline's name stays empty, and the type, like **Cirrus SR22**, is on the type's line only. When the registration isn't already on the card, it takes the airline's spot. On the full-screen card the type moves up into the airline's line.

| Area | What it shows |
| --- | --- |
| 64x64 (one panel, or the right panel of three wide) | The card and the list take turns, about 8 seconds each. A speed too wide for the card, like 1185 km/h, shows as the number alone. |
| 128x64 (one 128x64 panel, the right two panels of four wide, either half of two rows of two, and the main board beside a second area on three or four wide) | The card and the list take turns, about 8 seconds each. |
| Three panels in a row, with no second area or with **Full screen** on | The card on the left and the list beside it, together. |

![Plane card and list side by side](/assets/m1-pulse-flights-card-list-192x64.webp)

*The card and the list together on three panels, 192x64. The airline's code stands in for its logo. A sample plane.*

**A radar on the extra panels.** When the Flight Tracker has the whole of four wide (with **Nothing** picked, or **Full screen** on) or of two rows of two (with **Full screen** on), half the panels show a radar of the planes around your home:

- On four wide, the nearest plane's card stays on the left two panels, and the right two panels show the radar and the nearby list in turn, about 8 seconds each.
- On two rows of two, the top half shows the 128x64 card, with its picture, and the bottom half shows the radar and the nearby list in turn. The list shows six planes with their type, altitude and distance, and the routes of the nearest three stay in the ticker.
- When the plane on the card is the only one nearby, the radar stays on screen rather than an empty list.

<div class="grid" markdown>

<figure markdown="span">
![Plane card over the radar on a 2x2 panel](/assets/m1-pulse-flights-radar-128x128.webp)
<figcaption>Two rows of two, 128x128</figcaption>
</figure>

<figure markdown="span">
![Plane card beside the radar](/assets/m1-pulse-flights-radar-256x64.webp)
<figcaption>Four panels, 256x64</figcaption>
</figure>

</div>

*The card with the radar. The plane and the towns are made up, and the airline's code stands in for its logo.*

On the radar, your home is the white dot in the middle, north is up (the **N** on the ring), and the ring is your **Within** distance, labeled at the bottom right, like **10MI**. When the distance is an even number, a dotted ring marks half of it. Each plane is a small arrow pointing the way it's flying, or a dot when its heading isn't known; a short dash is a plane on the ground. The plane on the card is yellow with brackets around it, so the two halves read together, and a plane in an emergency is red. Planes farther than your distance are left out.

The town or city your home is in is named near the white dot, clear of the planes' labels, when there's room for it. The nearest plane has its callsign beside it (its registration when it has no callsign), even while the card stays a little longer on a plane that's no longer the nearest; the card's plane is the yellow one in brackets. The others carry the number of their row in the nearby list, which is numbered **1** to **6** on these two layouts, so a row in the list can be found on the radar. A number with no room beside its plane is left off.

Under the planes, the radar shows the same [map landmarks](../weather/#what-the-panel-shows) as Weather's radar, when your browser has added them: nearby towns, state lines, coastlines, and highways, dim so the planes stand out. A home by the 180th meridian sees planes on both sides of it, but its landmarks stop at the meridian. Without them the radar shows the rings and the planes on black. Map landmarks from [Natural Earth](https://www.naturalearthdata.com) and [GeoNames](https://www.geonames.org) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).

Every other size, and the Flight Tracker in a second area, shows the card and the list as in the table above.

The ticker along the bottom says how many planes are nearby, then the nearest three, with the airline, the type, the route, the altitude, the speed, and where each one is.

On three or four panels in a row, with the Flight Tracker in the second area beside the board, this ticker holds still instead of scrolling: it shows one item at a time in small letters, a new one every few seconds, behind a small plane, in a softer, tinted color than the board's white. The board's ticker stops a few dots short of it, behind a dim divider. On two rows of two it scrolls. See [The second area's ticker](../ticker/#the-second-areas-ticker).

The card stays on the same plane until another one is clearly nearer, so it doesn't flip between two planes at about the same distance. When nothing nearby is in the air, planes on the ground show instead, when the flight data lists them.

The panel shows a message instead of planes when it has none to show. On an area 192 wide or more, two of them are longer: **Looking farther for planes** and **No planes nearby right now**.

- **Set your location on the device page**: there's no home location yet.
- **Looking for planes**: the first answer hasn't come in yet, or the Flight Tracker has come back on screen.
- **Looking farther**, with the distance it found empty under it, like **Nothing within 10 mi**: nothing is flying within your **Within** distance right now, so the panel looks farther, as below. A plane the flight data has no recent position for doesn't count as nearby.
- **No planes nearby**, with **Checked out to 250 mi** under it: nothing is flying even 250 miles out.
- **Can't reach flight data**: three reads in a row failed, and the panel has no planes from the last 3 minutes. The panel keeps trying.

![Set your location on the device page](/assets/m1-pulse-flights-no-location-128x64.webp)

*No home location yet, 128x64.*

**The Flight Tracker always has something to show.** When a read finds no plane within your **Within** distance, the next read looks all the way out to 250 miles (400 km, or 200 nautical miles), at the usual pace. Meanwhile it shows **Looking farther**, with the distance it found empty under it, like **Nothing within 10 mi**. From what that read finds, the panel picks the smallest distance past your own **Within** distance that holds the nearest plane, from the steps 5, 10, 15, 25, 50, 100, 150, and 250 miles (5, 10, 25, 50, 100, 150, 250, and 400 km, or 5, 10, 15, 25, 50, 100, 150, and 200 nautical miles), so with **Within** at 10 mi the first step is 15 mi, shows the planes within it, and keeps reading one distance wider so a plane drifting out stays found.

Once it finds a plane, it shows the nearest ones it found and says plainly that they're farther than your distance:

- every distance is in yellow instead of green;
- the list's first line says how far it looked, like **Within 50 mi**, in place of **Nearby**;
- the ticker starts with **No planes within 10 mi. Nearest: 42 mi SW**;
- on the radar the ring is the wider distance, its label in yellow, like **50MI**, and a dotted ring with a small label, like **10**, marks your own distance (left out when it would be a tiny circle).

![A plane found past the chosen distance](/assets/m1-pulse-flights-wider-256x64.webp)

*A plane 21 miles out with Within at 10 miles, 256x64. The plane and the towns are made up.*

Your **Within** distance never changes. As soon as a plane is inside it again, the panel shows only the planes inside it, as usual; it keeps reading the wider circle for 5 minutes after the last plane it found farther out, so a plane passing through doesn't make it flip back and forth, then reads your distance again. A new home, distance or receiver starts over at your distance.

When there's nothing at all out to 250 miles (400 km, 200 nautical miles), the panel shows a calm sky with **No planes nearby** and **Checked out to 250 mi**, and reads every 2 minutes until a plane shows up. The device page's line says so too, like **No planes nearby right now, out to 250 mi, from Flightradar24.** While the panel shows planes from the wider read, the line says that instead, like **No planes within 10 mi; showing the nearest, up to 50 mi away, from Flightradar24.**

A wider read asks the flight data service for a bigger circle, so it's a larger download, and it only happens while the sky near you is empty.

At night, with [night hours](../brightness-and-clock/#night-hours) on, the clock takes the Flight Tracker's place until they end, and the device page says so.

With the **Idle display** on **Off or dim** and the Flight Tracker on the main board, any plane the panel shows keeps it lit, a farther one from the wider read included, so near busy airspace it stays lit almost all the time. It goes dark or dim only when the sky is empty all the way out to 250 miles (400 km, 200 nautical miles), when there's no home set, or when it has no planes from the last 3 minutes, and lights up again when a plane shows up. It keeps reading while it's dark, so a plane, not a game, lights it.

## Where the data comes from

- **Flightradar24**: the panel reads Flightradar24's public live map feed about every 20 seconds while the Flight Tracker is on screen. It has each plane's route and flight number too. One read for the planes near a city is about 5 KB, about 1 MB an hour.
- **adsb.fi, then adsb.lol**: when Flightradar24 fails twice in a row, or turns the panel away, the panel switches to adsb.fi on its own, and to adsb.lol if adsb.fi is out too. adsb.lol is read at most every 3 minutes. The panel goes back to Flightradar24 once its wait is over, longer each time it fails again, and as long as it asks when it turns the panel away. A read from adsb.fi is larger, about 30 KB for 50 planes, about 5 MB an hour.
- **Routes**: for an airline flight whose source has no full route (adsb.fi, adsb.lol, your own receiver, and some Flightradar24 flights), the panel looks the route up from adsb.im, at most every 30 seconds, over plain HTTP, or from adsbdb while adsb.im is failing or turning the panel away. It shows a route only when it fits where the plane is and the way it's heading, and keeps each route for 3 hours.
- **Airport names**: the places a route names come from [OurAirports](https://ourairports.com/data/) (public domain), built into the panel's firmware, so they need no lookup.
- **Nothing while it's off screen**: the Flight Tracker reads only while it's on the main board or in the second area. Off screen, the device page says it isn't reading planes, rather than an old count.
- **Near the 180th meridian**: Flightradar24's box can't reach across it, so for a home whose circle crosses it, like in Fiji, the panel reads adsb.fi first. The card's line then names adsb.fi without saying Flightradar24 is out.

The card's line says which source the planes on the panel came from.

**Airline logos** come from Google Flights' logo images (www.gstatic.com) or FlightAware's (www.flightaware.com), whichever reads better at 16 pixels, with the other as a backup. The panel downloads an airline's logo, a few KB, the first time one of its planes is on the card, and keeps it until it restarts or needs the room for newer logos. A logo that's missing, or can't be read at 16 pixels, isn't asked for again for 6 hours; the airline's code shows meanwhile.

**Plane pictures** need no download: the panel draws the plane's picture and its scene itself, and asks Planespotters.net for nothing. Only the device page's Flight Tracker card shows a photo, which your browser reads from Planespotters.net.

## Your own receiver

With an ADS-B receiver on your network, the panel reads it first, every 10 seconds. When it fails twice in a row, the panel reads Flightradar24 and the backups above until the receiver answers again. A changed address is read right away.

The receiver's file lists every plane it hears, some with no recent position; those aren't counted as nearby.

- A bare address, like **192.168.1.50** or **piaware.local**, reads tar1090's planes at `/tar1090/data/aircraft.json`.
- A whole address ending in `.json` is read as it is, like `http://192.168.1.50/skyaware/data/aircraft.json` for PiAware's SkyAware or `http://192.168.1.50/dump1090-fa/data/aircraft.json`.
- readsb's own API, an address with port 30152, `/re-api`, or a `?` in it, gets the circle around your home added: your exact home, to four decimal places, and the distance. Only your own receiver on your network gets that, not the online services.

The receiver's planes need no internet, but their routes still come from adsb.im or adsbdb.

## Your location

The home location stays on the panel, to four decimal places (about 10 meters), with the place's name if you looked one up. Each read sends the flight data service a box around it, not the spot itself: the center is rounded to about a kilometer first, and the box reaches a little past your **Within** distance all around it. adsb.fi and adsb.lol get that rounded center and the distance. The panel still works out each plane's distance and direction from your exact spot. Route lookups send only the planes' callsigns and positions, over plain HTTP to adsb.im. A logo download sends only the airline's code, never your location.

Looking up a town or a ZIP code goes from your browser to Open-Meteo's place search, not from the panel.

Setting the home on the device page also has your browser read map landmarks for [Weather's radar](../weather/#what-the-panel-shows), and for the flight radar on four panels in a row or two rows of two, from the site that hosts the [Apollo Automation Pulse docs](https://apolloautomation.github.io/gameday-scoreboard-main/docs/): the same files for every home in the home's 4-degree square (about 440 km across), so only which square the home is in leaves your browser, never the home itself. The card's **Radar map** row shows how that went, with **Add landmarks** whenever the panel has no landmarks for the home yet, and **Try again** after a load that failed; see [The device page](../device-page/). Map landmarks from [Natural Earth](https://www.naturalearthdata.com) and [GeoNames](https://www.geonames.org) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).

**Clear** removes the location from the panel, and a [factory reset](../buttons-and-resets/) does too.
