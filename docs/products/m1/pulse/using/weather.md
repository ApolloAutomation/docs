---
title: Weather (Apollo Automation Pulse)
description: "The weather at home on the main board or in the second area: now, the next hours and days, an animated radar, air quality, and, in the US, the National Weather Service's warnings."
---
# Weather (Apollo Automation Pulse)

Weather is a display the panel can show in place of the scoreboard: the weather at the home you set for the [Flight Tracker](../flights/), page by page. Pick it for the main board under **Showing** in the Panel card on the device page, or for the [second area](../panel-sizes/#the-second-area) under **Shows**. There's nothing to sign up for: the weather comes from free services that need no account or key.

Home Assistant's entities keep following the scoreboard's game while Weather is on the panel.

## Set it up

The device page has a **Weather** card. Weather and the Flight Tracker share one home: set it in either card and both use it.

1. Under **Home location**, type a town, a ZIP or postal code, or a latitude and longitude like **40.64, -73.78**, and tap **Find**.
2. For a town or a code, your browser looks it up and lists what it found, like **Brooklyn, New York, United States** and **Brooklyn, Iowa, United States**. Tap the right one. When there's only one, it's picked for you.
3. Choose **Weather** under **Showing** in the Panel card, or under **Shows** for the second area.

With [Rotate displays](../device-page/#rotate-displays) on, Weather is skipped with no home location and while its forecast reads fail. A short turn starts at its first screen each time, so give it **1 minute** or more to reach the radar.

**Home** shows the spot the panel has, with **Clear** to remove it (from the Flight Tracker too). The line at the bottom of the card says what the panel has, like **31°F, Cloudy, from Open-Meteo. 1 alert: Winter Storm Warning. Air quality 41.**

![The Weather card](/assets/m1-pulse-page-weather.png)

*The Weather card on the device page.*

The panel uses your time zone's units: Fahrenheit in the US time zones and Celsius elsewhere, and wind in mph in the US and UK time zones and km/h elsewhere.

Canada has its own Pacific, Mountain, Central, and Eastern time zones, so a panel on a Canadian zone shows Celsius and km/h. See [Timezone](../device-page/#timezone).

**Weather warnings in the ticker** is a switch, off to start. See [Warnings in the ticker](#warnings-in-the-ticker).

## What the panel shows

Weather takes turns through its pages, about 10 seconds each, starting over each time it comes on screen:

- **Warning** (12 seconds, first, only while the National Weather Service has an alert for home): a band of moving weather across the top shows what the alert is about, over a stripe in the alert's color, red for a warning, orange for a watch, yellow for an advisory, and blue for a statement: a thunderstorm with lightning for thunderstorm and tornado alerts, driving snow for winter storms and blizzards, freezing rain for ice storms, heavy rain for floods, hurricanes, and tropical storms, a hot orange haze for heat, a smoky sky for red flag, smoke, and air quality alerts, fog for fog, racing clouds and streaks of wind for wind, and a clear, frosty sky for freezes. Any other alert shows the weather now. The band moves like the Now page's scene and holds still the same way.

    Under it come the alert's name in its color, in the biggest letters it fits in two lines of, when it ends, like **Until 10a Sat**, and as many lines of its own words as fit. On one 64x64 panel a long name like **Severe Thunderstorm Warning** takes three lines, so **Warning**, **Watch**, or **Advisory** always shows. With more than one alert the most urgent shows, and the band gets thinner to leave room for **+1 more** and the next alert's name, or just **+1 more** on one 64x64 panel. On three or four panels in a row the band is 128 wide and fades out at its right edge, with the alert's words beside it, a long word split with a hyphen.

<div class="grid" markdown>

<figure markdown="span">
![A weather warning page](/assets/m1-pulse-weather-warning-128x64.webp)
<figcaption>A winter storm, with the warning in the ticker too</figcaption>
</figure>

<figure markdown="span">
![A thunderstorm warning with its scene](/assets/m1-pulse-weather-warning-storm-128x64.gif)
<figcaption>A thunderstorm</figcaption>
</figure>

</div>

*Two warnings, 128x64. The warnings are samples, with the scenery picked for the thunderstorm. Drawn by the panel's software.*

- **Now**: the temperature in big digits, colored from blue when it's cold to orange when it's hot, over a moving scene of the weather:
    - **The sky** follows the sun at your home: blue by day, gold and rose near sunrise and sunset, and dark at night with stars and the moon in its phase. The sun turns slowly on a clear day.
    - **The land** is your home's view, the same one the [Flight Tracker](../flights/) draws: rolling hills, mountains with snowy peaks, a city skyline with lit windows, a coast whose water mirrors the sky with the sun's path on it, or plains. Pine trees stand on the hills. The grass follows the season, and some trees turn orange in autumn; near the equator it's always summer.
    - **The weather** moves over it. Clouds drift, faster when it's windy, and an overcast sky rolls under a low deck. Rain falls in streaks that lean with the wind and splash on the ground, more and longer in heavy rain, with bits of ice in freezing rain. Snow drifts down, bigger flakes in front, and lies on the ground and the tips of the trees on a freezing, snowy day. Fog lies in gray bands that drift both ways. In a thunderstorm the sky darkens and lightning strikes every 6 to 14 seconds with a soft flash, at a different moment and place each time the page comes back. Streaks of wind cross a gusty dry day.
    - **The temperature** sits at the left of the scene, which darkens behind the digits so they stay easy to read. The sun, the moon, lightning, trees, and buildings keep to the right of it.

    Below the scene come the sky in words, today's high and low, what it feels like, the wind, and the humidity. On one 64x64 panel the scene fills the top 30 rows and the last line shows what it feels like when that's 3 degrees or more off the temperature, or the wind otherwise. On 128 wide it fills the top 36 rows, and on two rows of two with **Full screen** on the top 48, with the table below. On three or four panels in a row the scene is 128 wide and fades out at its right edge, with the extra columns beside it. The sky's words are never cut short: a long one like **Partly cloudy** becomes **Pt cloudy** where it doesn't fit, and **Freezing drizzle** becomes **Frz drizzle**.

<div class="grid" markdown>

<figure markdown="span">
![Weather now on one 64x64 panel](/assets/m1-pulse-weather-now-64x64.webp)
<figcaption>One panel, 64x64</figcaption>
</figure>

<figure markdown="span">
![Weather now: temperature, sky and wind](/assets/m1-pulse-weather-now-128x64.webp)
<figcaption>Wide, 128x64</figcaption>
</figure>

<figure markdown="span">
![Weather now filling a 2x2 panel](/assets/m1-pulse-weather-now-128x128.webp)
<figcaption>Two rows of two with Full screen on, 128x128</figcaption>
</figure>

</div>

*The Now page with its scene on three layouts, with a sample forecast.*

During the [night hours](../brightness-and-clock/#night-hours), and while **Off or dim** has dimmed the panel, the scene holds still, with no lightning.

<div class="grid" markdown>

<figure markdown="span">
![A thunderstorm over a city on the Now page](/assets/m1-pulse-weather-scene-storm-128x64.gif)
<figcaption>A thunderstorm over a city, 128x64</figcaption>
</figure>

<figure markdown="span">
![A clear evening on the coast](/assets/m1-pulse-weather-scene-coast-128x64.webp)
<figcaption>A clear evening on the coast</figcaption>
</figure>

<figure markdown="span">
![Snow at night in the mountains](/assets/m1-pulse-weather-scene-snow-128x64.webp)
<figcaption>Snow at night in the mountains</figcaption>
</figure>

<figure markdown="span">
![Fog on one 64x64 panel](/assets/m1-pulse-weather-scene-fog-64x64.webp)
<figcaption>Fog on one panel, 64x64</figcaption>
</figure>

</div>

*The Now page's scene in four kinds of weather. Sample weather, with the scenery picked for each picture.*

- **Hours**: a bar for each hour, as tall as it's warm and colored from blue when it's cold through green and yellow to red when it's hot, under a lit curve that traces the temperature. Small pictures and the temperatures sit over the bars, and the chance of rain or snow, when it's 10% or more, under them. The bars share one scale at least 6°C (about 11°F) tall, so a change of a degree or two stays a gentle slope. One 64x64 panel shows three times four hours apart, with a bar for each of the next 9 hours. 128x64 shows six times two hours apart, three panels in a row eight two hours apart, and four panels eight three hours apart. On two rows of two with **Full screen** on, the hours from now to 20 hours ahead fill the panel as tall bars, with the time, picture, and temperature every four hours.

<div class="grid" markdown>

<figure markdown="span">
![Hourly forecast with the temperature curve](/assets/m1-pulse-weather-hourly-128x64.webp)
<figcaption>Wide, 128x64</figcaption>
</figure>

<figure markdown="span">
![Hourly forecast across four panels](/assets/m1-pulse-weather-hourly-256x64.webp)
<figcaption>Four panels, 256x64</figcaption>
</figure>

<figure markdown="span">
![Hourly forecast filling a 2x2 panel](/assets/m1-pulse-weather-hourly-128x128.webp)
<figcaption>Two rows of two, 128x128</figcaption>
</figure>

</div>

*The Hours page. A sample forecast.*

- **Days**: a row a day with its picture, then the low, a bar, and the high. The bar shows the week's range from its coldest low to its warmest high, dark, with the day's own part lit in cool to warm colors, so warmer and cooler days stand out at a glance. The chance of rain or snow comes last where there's room. One 64x64 panel shows five days with two-letter day names, like **Mo** and **Tu**, to leave the bar room; 128x64 shows five days; three or four panels in a row show all seven in two columns; and two rows of two with **Full screen** on show seven in bigger letters.

<div class="grid" markdown>

<figure markdown="span">
![Daily forecast](/assets/m1-pulse-weather-daily-128x64.webp)
<figcaption>Wide, 128x64</figcaption>
</figure>

<figure markdown="span">
![Daily forecast across four panels](/assets/m1-pulse-weather-daily-256x64.webp)
<figcaption>Four panels, 256x64</figcaption>
</figure>

</div>

*The Days page. A sample forecast.*

- **Radar** (12 seconds): the rain and snow around home on a dark map, about 150 miles (240 km) across in the middle of the US, with home as a white dot in the middle and a gray ring at a round distance, like **25mi**, at the bottom right. It plays the last hour, a frame every half second, and holds the newest for two seconds. The time of the frame on screen is at the top left, white for the newest. Until the first frame comes in it says **Loading radar** at the bottom left, clear of the towns.

![The weather radar page](/assets/m1-pulse-weather-radar-128x64.webp)

*The radar, 128x64, with roads and borders under the rain. The storm is made up.*

- **Air quality** (8 seconds): a band of sky across the top, hazier and browner the worse the air, moving like the Now page's scene. Under it comes the scale of bands in their colors, this one lit with a white marker where the number falls in it, then the US Air Quality Index in big digits in its band's color, the band's name (Good, Moderate, Unhealthy for sensitive groups, Unhealthy, Very unhealthy, or Hazardous), the pollutant behind it, like **Mostly Ozone**, and the fine particles (PM2.5) in micrograms per cubic meter. One 64x64 panel leaves the fine particles out.

<div class="grid" markdown>

<figure markdown="span">
![Air quality](/assets/m1-pulse-weather-air-128x64.webp)
<figcaption>Wide, 128x64</figcaption>
</figure>

<figure markdown="span">
![Air quality across four panels](/assets/m1-pulse-weather-air-256x64.webp)
<figcaption>Four panels, 256x64, with the whole scale</figcaption>
</figure>

<figure markdown="span">
![Unhealthy air on the Air quality page](/assets/m1-pulse-weather-air-unhealthy-128x64.webp)
<figcaption>Unhealthy air, its sky hazy</figcaption>
</figure>

</div>

*The Air quality page. A sample forecast and reading.*

![Weather pages taking turns](/assets/m1-pulse-weather-pages-128x64.gif)

*The pages in turn, 128x64, sped up. The radar is still loading here. A sample forecast.*

Under the rain, the radar can show landmarks to keep you oriented: nearby towns and cities as small dots with their names in small capitals, the biggest first and as many as fit without covering home, the time, or the ring's label; state and province lines as dotted lines; coastlines; and, on maps 128 wide or more, the motorways as thin brown lines. On a 64-wide area the map is too small for highways, so only cities and the borders show. Everything is dim gray, with brown highways, so it never looks like rain, and rain draws over it. The biggest city and the nearest city get their names first. Each name sits beside its dot or off one of its corners, never right over or under it, so a dot never looks like an accent on a letter. Two names on the same row keep a wide gap so they never read as one place, and a dot stays well clear of other names and dots, so it's always plain which name it belongs to. Names stay a pixel in from the edges of the map. The town or city home is in, the nearest one within a few miles, gets its name beside, over, or under the white dot, or past a small ring, when it's big enough for the map's size and there's room; a bigger town farther off never takes its place. Names keep off the ring, and the ring stays on top of the rain, so heavy rain never hides it. Long names are shortened the usual way, like **COLORADO SPGS** or **WEST PALM BCH**, and a name that still doesn't fit is left out rather than cut. Landmarks come from Natural Earth and GeoNames, worldwide: towns and cities of about 500 people and more, country and state or province lines, coastlines and large lakes' shores, and motorways (outside the US, Canada, and Mexico, major highways only). Your browser reads them from the site that hosts the [Apollo Automation Pulse docs](https://apolloautomation.github.io/gameday-scoreboard-main/docs/) when you set the home on the device page, or when you tap **Add landmarks** there, and hands them to the panel, which keeps them through restarts and updates. Until then the radar shows the rain on a dark map without them. See [The Weather card](../device-page/#the-weather-card).

| Area | What it shows |
| --- | --- |
| 64x64 (one panel, or the right panel of three wide) | **Now**: the scene and the temperature in the top 30 rows, then the sky, the high and low, and what it feels like or the wind. **Hours**: three times four hours apart, with a bar for each of the next 9 hours. **Days**: five, with two-letter day names. **Radar**: the whole area. **Air quality**: without the fine particles. |
| 128x64 (one 128x64 panel, the right two panels of four wide, either half of two rows of two) | **Now**: the scene and the temperature in the top 36 rows, then the sky in words, the high and low, what it feels like, the wind, and the humidity. **Hours**: six, two hours apart. **Days**: five. **Radar**: the whole area. **Air quality**: the sky, the scale and the number, its band, pollutant, and fine particles. |
| Three or four panels in a row, with no second area | The 128-wide pages with more beside them: **Warning**: the alert's words beside the band. **Now**: the scene fades out at its right edge, and beside it the next sunrise and sunset and the air quality, and on four panels today's chance of rain and the gusts. **Hours**: eight, two hours apart on three panels, three on four. **Days**: seven, in two columns. **Radar**: the map on the left, now in brief and the radar's source beside it, and on four panels the next hours' chance of rain. **Air quality**: the whole scale, its band lit. |
| Two rows of two with **Full screen** on | **Now**: the scene and the temperature in the top 48 rows, the sky in big letters, the high and low, and a grid of what it feels like, the humidity, the wind, the gusts, sunrise, sunset, the chance of rain, and the air quality. **Hours**: tall bars from now to 20 hours ahead, with the time, picture, and temperature every four hours. **Days**: a row a day for seven days in bigger letters. **Radar**: all 128 by 120. **Warning**: the alert's words below it. |

The ticker along the bottom keeps the same words through the pages: any alerts first, in their colors, with what each one says, then home's temperature, sky, and what it feels like, today's high and low with the chance of rain, sunrise and sunset, the wind and gusts, the humidity, and the air quality in its band's color.

On three or four panels in a row, with Weather in the second area beside the board, this ticker holds still instead of scrolling: it shows one item at a time in small letters, a new one every few seconds, behind a small cloud, in a softer, tinted color than the board's white. The board's ticker stops a few dots short of it, behind a dim divider. On two rows of two it scrolls. See [The second area's ticker](../ticker/#the-second-areas-ticker).

On a day of snow the ticker says the chance of snow instead, like **99% chance of snow**, and the **Now** page's label reads **Snow** or **Snow today** in place of **Rain** or **Rain today**. The radar page's column of the next hours says **Snow** when the first of them is snowy.

The panel shows a message instead when it has no weather to show:

- **Set your home on the device page**: there's no home yet.
- **Loading weather**: the first answer hasn't come in yet, or the home changed.
- **Can't reach weather data**: three forecast reads in a row failed, and the panel has no forecast from the last 3 hours. The panel keeps trying.

At night, with [night hours](../brightness-and-clock/#night-hours) on, the clock takes Weather's place until they end, and the device page says so.

With the **Idle display** on **Off or dim** and Weather on the main board, the panel stays dark or dim except while the National Weather Service has a warning or a watch out for home. It keeps reading while it's dark, so an alert lights it.

## Warnings in the ticker

With **Weather warnings in the ticker** on in the Weather card, the National Weather Service's warnings and watches for home lead the main board's ticker in red or orange whatever it shows, the scoreboard or any display, like **Winter Storm Warning until 10a Sat**. Advisories and statements stay on Weather's own pages. While it's on, the panel checks for alerts every 5 minutes, even with Weather off the panel; it reads nothing else for it. With it off, as it starts, the panel checks only while Weather is on screen.

This needs a home in the US: the National Weather Service covers the 50 states and the territories. For a home elsewhere the panel never asks.

## Where the data comes from

- **Forecast**: [Open-Meteo](https://open-meteo.com) (api.open-meteo.com), about every 10 minutes while Weather is on screen: the weather now, the next 24 hours and the next 7 days, about 2 KB a read. When it fails three times in a row, or turns the panel away, the panel reads [MET Norway](https://api.met.no)'s forecast (api.met.no) instead, about 40 KB, and goes back to Open-Meteo after 30 minutes, longer each time it fails again. MET Norway's forecast has no chance of rain and no sunrise or sunset, so those leave the pages while it's in use.
- **Air quality**: Open-Meteo's air quality service (air-quality-api.open-meteo.com), about every 30 minutes, under 1 KB. Its page shows only with an answer from the last 2 hours.
- **Alerts**: the National Weather Service (api.weather.gov), every 5 minutes, for a home in the US. When it says home isn't in its area, the panel stops asking for that home.
- **Radar**: the list of the last radar frames from [RainViewer](https://www.rainviewer.com) (api.rainviewer.com), every 10 minutes, then each frame's image (tilecache.rainviewer.com), about 20 KB. A frame is downloaded once and kept while it's in the last hour, so after the first minute on screen the panel downloads about one image every 10 minutes. When RainViewer or its images can't be reached and home is in the US, the radar comes from Iowa State University's Iowa Environmental Mesonet (mesonet.agron.iastate.edu), the National Weather Service's NEXRAD radars put together, a few KB a frame. Outside the US, with RainViewer out, the radar page is left out until it's back. When the images won't load from either, the radar page is left out for 10 minutes before the panel tries again.
- **Landmarks**: towns and cities, country and state or province lines, coastlines and large lakes' shores, and motorways, from [Natural Earth](https://www.naturalearthdata.com) (public domain) and [GeoNames](https://www.geonames.org) (towns, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), read by your browser from the site that hosts the Apollo Automation Pulse docs, not by the panel, once when you set the home or tap **Add landmarks**: a small file for each 4-degree square (about 440 km, 275 miles, across) around the square the home is in, usually under 200 KB in all. Your browser keeps at most 8 KB of it for the panel.
- **Nothing while it's off screen**: Weather reads only while it's on the main board or in the second area, besides the alert checks above when the switch is on. Off screen, the device page says it isn't reading.

When a service fails, the panel waits longer each time before asking it again, and as long as it asks when it turns the panel away.

## Your location

Weather uses the home the Flight Tracker keeps on the panel. Each weather service gets that spot rounded to two decimal places, about a kilometer, never the exact one. Radar images are centered on that rounded spot too.

For the radar's landmarks, your browser asks the site that hosts the Apollo Automation Pulse docs for the same files for every home in the home's 4-degree square (about 440 km across), so only which square the home is in leaves your browser, never the home itself, rounded or not. The panel itself never contacts a map service. **Clear** leaves the panel's landmarks in place but stops drawing them, and a factory reset removes them. Map landmarks from [Natural Earth](https://www.naturalearthdata.com) and [GeoNames](https://www.geonames.org) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).

Looking up a town or a ZIP code goes from your browser to Open-Meteo's place search, not from the panel. **Clear** removes the home from the panel, and a [factory reset](../buttons-and-resets/) does too.
