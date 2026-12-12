<p align="center">
  <img src="docs/screenshots/face.png" width="300" alt="Encore watch face">
</p>

<h1 align="center">Encore</h1>

<p align="center"><b>A simple, black watch face that shows the time, the weather and the song you're playing.</b></p>

Encore is a watch face for Wear OS watches. It was made on a Galaxy Watch7.

At a glance you see:

- **The time**, big and easy to read, and the date
- **The weather right now**, with a small moving picture (the sun's rays turn, rain falls, and so on)
- **Tomorrow's weather**, on one line under the date
- **The song you're playing**, if you also use the free [Now Playing](https://github.com/desolationno1/Now-Playing) app
- **Your steps, heart rate and battery**, in three circles at the bottom

<p align="center"><sub>The pictures use made-up numbers, not real ones.</sub></p>

## Music or weather, on the same line

When nothing is playing, the line under the date shows **tomorrow's weather**. Its colour matches
the weather: gold for sun, blue for rain, and so on.

When you play a song, that line changes to **the song's name**, with little bars bouncing next to it.
When the song stops, tomorrow's weather comes back. Nothing else on the face moves.

Tap the song to open the music player. Tap the weather to open your weather app.

<p align="center">
  <img src="docs/screenshots/no-music.png" width="260" alt="No music playing">
  <img src="docs/screenshots/face.png" width="260" alt="Music playing">
</p>
<p align="center"><sub>Nothing playing · A song playing</sub></p>

## Pick your colour

Choose one of 15 colours. It changes the date, the song and the small mark at the top of the edge.

To change it, press and hold the watch face, then tap **Customise**.

<p align="center">
  <img src="docs/screenshots/face.png" width="200" alt="White">
  <img src="docs/screenshots/theme-coral.png" width="200" alt="Coral">
  <img src="docs/screenshots/theme-cobalt.png" width="200" alt="Cobalt">
</p>
<p align="center"><sub>White · Coral · Cobalt</sub></p>

The colours are White, Coral, Ice, Mint, Lilac, Gold, Tangerine, Ruby, Rose, Orchid, Cobalt, Aqua,
Lime, Sand and Silver. You can also give the song its own colour, under **Music colour**.

## Weather that moves

Every kind of weather has its own small moving picture: sun, clouds, rain, snow, storms, fog and
wind. At night, the sun turns into a moon with twinkling stars.

<p align="center">
  <img src="docs/screenshots/weather-partly-night.png" width="220" alt="Partly cloudy at night">
  <img src="docs/screenshots/weather-windy.png" width="220" alt="Windy">
</p>
<p align="center"><sub>A cloudy night · A windy day</sub></p>

## Easy on your battery

- The edge of the face is kept simple, with just two small marks, so the watch has less to draw.
- When your watch dims (with Always On Display turned on), it shows only the time, the date and a
  thin ring in your colour.
- While the watch charges, the weather moves down a little so it doesn't sit under the charging icon.

## How to install it

1. Download `Encore-vX.apk` from the **[Releases](../../releases/latest)** page.
2. Put it on your watch. Watches can't install apps from a download by tapping them, so use a phone
   app that does it for you (for example **Wear Installer** or **Bugjaeger**), or
   [ADB](https://developer.android.com/tools/adb): `adb install Encore-vX.apk`.
3. On the watch, press and hold the current watch face, swipe to the end, tap **Add watch face**
   and choose **Encore**.

For the song line, also install **[Now Playing](https://github.com/desolationno1/Now-Playing)** on
your phone and watch.

Only download Encore from this page. Copies from other places could have been changed.

Found a problem or have an idea? Open an [issue](../../issues).

## Good to know

- Your watch needs Wear OS 6 or newer.
- Tapping the steps circle opens Samsung Health, so that only works on Galaxy watches.
- On other watches, choose your weather app once under **Customise** → **Weather app**.

## Made with AI

This watch face was designed and built with the help of AI: [Claude](https://claude.com/claude-code)
wrote the face, tested it on a real watch and took the pictures, working from my ideas, feedback
and testing.
