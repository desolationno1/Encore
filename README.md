<p align="center">
  <img src="docs/screenshots/face.png" width="300" alt="Encore watch face">
</p>

<h1 align="center">Encore</h1>

A clean, black Wear OS watch face with a big clock, animated weather, today's forecast, your
steps, and a "now playing" line that appears while music plays.

Built and tested on a Galaxy Watch7. It pairs with **[Now Playing](https://github.com/desolationno1/Now-Playing)**,
which supplies the song line.

<p align="center"><sub>Screenshots use demo data: steps, heart rate, weather and song are made up.</sub></p>

## While music plays

With nothing playing, the three circles sit just under the forecast. When a song starts they
glide down and the song appears above them, with four little bars bouncing beside it. Tap the
song to open the Now Playing player. When the music stops, the circles glide back up.

<p align="center">
  <img src="docs/screenshots/no-music.png" width="260" alt="No music playing">
  <img src="docs/screenshots/face.png" width="260" alt="Music playing">
</p>
<p align="center"><sub>No music · Playing</sub></p>

## Colours

Pick a colour in **Customise**. It colours the date, the seconds dot that sweeps round the edge,
and the music line. Weather, steps, heart rate and battery keep their own colours, because those
colours mean something.

<p align="center">
  <img src="docs/screenshots/face.png" width="170" alt="White">
  <img src="docs/screenshots/theme-coral.png" width="170" alt="Coral">
  <img src="docs/screenshots/theme-ice.png" width="170" alt="Ice">
  <img src="docs/screenshots/theme-mint.png" width="170" alt="Mint">
  <img src="docs/screenshots/theme-lilac.png" width="170" alt="Lilac">
</p>
<p align="center"><sub>White · Coral · Ice · Mint · Lilac</sub></p>

## Animated weather

Every condition has its own icon that moves the way the weather does: the sun's rays turn,
clouds drift, rain and snow fall, stars twinkle and lightning flashes.

<p align="center">
  <img src="docs/screenshots/weather-clear.png" width="200" alt="Clear">
  <img src="docs/screenshots/weather-night.png" width="200" alt="Clear night">
  <img src="docs/screenshots/weather-partly.png" width="200" alt="Partly cloudy">
  <img src="docs/screenshots/weather-cloudy.png" width="200" alt="Cloudy">
</p>
<p align="center"><sub>Clear · Clear night · Partly cloudy · Cloudy</sub></p>
<p align="center">
  <img src="docs/screenshots/weather-rain.png" width="200" alt="Rain">
  <img src="docs/screenshots/weather-snow.png" width="200" alt="Snow">
  <img src="docs/screenshots/weather-storm.png" width="200" alt="Thunderstorm">
  <img src="docs/screenshots/weather-fog.png" width="200" alt="Fog">
</p>
<p align="center"><sub>Rain · Snow · Thunderstorm · Fog</sub></p>

## Features

- Big, easy-to-read clock (12 or 24 hours, following your watch) and the date
- Animated weather icon and temperature, and today's forecast (high, low and chance of rain);
  tap either to open your weather app. Galaxy watches use Samsung Weather automatically; on
  other watches, pick your weather app once in **Customise** under "Weather app"
- Steps circle with a green ring that fills towards your daily goal; tap it to open Samsung Health
- Two circles you choose in Customise (heart rate and battery to start with)
- "Now playing" line with bouncing bars while music plays, from the Now Playing app
- Five colours: White, Coral, Ice, Mint and Lilac
- A seconds dot that sweeps round the edge, with 60 minute marks
- Always-on mode kept to a dim clock and date, to save battery

## Download

Get the latest version from the **[Releases](../../releases/latest)** page: `Encore-vX.apk`.

Wear OS can't install apps by tapping them, so use
[ADB](https://developer.android.com/tools/adb) with Wi-Fi debugging turned on, or a phone app
that does it for you (e.g. Wear Installer or Bugjaeger). With ADB:
`adb install Encore-vX.apk`.

Then long-press your current watch face, swipe to the end, tap **Add watch face** and pick
**Encore**.

For the song line, also install **[Now Playing](https://github.com/desolationno1/Now-Playing)**
(version 1.1 or newer) on your phone and watch.

Only download Encore from this page. Copies from anywhere else may have been tampered with.

Found a bug or have an idea? Open an [issue](../../issues).

## Requirements and known limits

- Needs Wear OS 6 or newer (Watch Face Format 4).
- Tapping the steps circle opens Samsung Health, so that tap only works on Galaxy watches.
- Always-on mode hasn't been tested on a real watch yet.
- Samsung's watches redraw faces at about 20 frames a second, so the seconds dot moves a little
  less smoothly than it would on a phone.

## Built with AI

This watch face was designed and built with the help of AI: [Claude](https://claude.com/claude-code)
wrote the face, tested it on a real watch and took the screenshots, working from my ideas,
feedback and testing.
