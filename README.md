<p align="center">
  <img src="docs/screenshots/face.png" width="300" alt="Encore watch face">
</p>

<h1 align="center">Encore</h1>

A clean, black Wear OS watch face with a big clock, animated weather, tomorrow's forecast, your
steps, and a "now playing" line that appears while music plays.

Built and tested on a Galaxy Watch7. It pairs with **[Now Playing](https://github.com/desolationno1/Now-Playing)**,
which supplies the song line.

<p align="center"><sub>Screenshots use demo data: steps, heart rate, weather and song are made up.</sub></p>

## Tomorrow's weather and the song

Under the date is one line. While no music plays it shows tomorrow's weather: a tiny animated
icon and "Tomorrow 81° / 63° · Rain 20%", the whole line coloured by the weather (gold for sun,
blue for rain, ice for snow and so on). When a song starts, it cross-fades into the song with four
little bars bouncing beside it, and back again when the music stops. Nothing else on the face
moves. Tap the song to open the Now Playing player, or tomorrow's weather to open your weather app.

<p align="center">
  <img src="docs/screenshots/no-music.png" width="260" alt="No music playing">
  <img src="docs/screenshots/face.png" width="260" alt="Music playing">
</p>
<p align="center"><sub>No music · Playing</sub></p>

## Colours

Pick one of 15 colours in **Customise**. It colours the date, the seconds dot that sweeps round the edge,
and the music line. Weather, steps, heart rate and battery keep their own colours, because those
colours mean something.

<p align="center">
  <img src="docs/screenshots/face.png" width="150" alt="White">
  <img src="docs/screenshots/theme-coral.png" width="150" alt="Coral">
  <img src="docs/screenshots/theme-mint.png" width="150" alt="Mint">
  <img src="docs/screenshots/theme-gold.png" width="150" alt="Gold">
  <img src="docs/screenshots/theme-cobalt.png" width="150" alt="Cobalt">
</p>
<p align="center"><sub>White · Coral · Mint · Gold · Cobalt</sub></p>

The others: Ice, Lilac, Tangerine, Ruby, Rose, Orchid, Aqua, Lime, Sand and Silver.

Want the song in a different colour? **Music colour**, also in Customise, gives the song line
any of the 15 colours on its own. It starts on "Same as colour", which follows the colour above.

## Animated weather

Every condition the watch reports has its own icon that moves the way the weather does: the
sun's rays turn, clouds drift, rain and snow fall, lightning flashes and the wind blows. After
sunset, clear and partly cloudy skies switch to the moon, with twinkling stars.

<p align="center">
  <img src="docs/screenshots/weather-clear.png" width="200" alt="Clear">
  <img src="docs/screenshots/weather-partly-night.png" width="200" alt="Partly cloudy at night">
  <img src="docs/screenshots/weather-storm.png" width="200" alt="Thunderstorm">
  <img src="docs/screenshots/weather-windy.png" width="200" alt="Windy">
</p>
<p align="center"><sub>Clear · Partly cloudy at night · Thunderstorm · Windy</sub></p>

## Features

- Big, easy-to-read clock (12 or 24 hours, following your watch) and the date
- Animated weather icon and temperature, with a moon after sunset; tap it to open your weather
  app. While the watch charges, the weather shrinks a little to fit under the charging icon
- Tomorrow's forecast (high, low and chance of rain) coloured by tomorrow's weather; when there's
  no forecast for tomorrow yet, today's shows in grey instead. Tap it to open your weather app
- Galaxy watches open Samsung Weather automatically; on other watches, pick your weather app once
  in **Customise** under "Weather app"
- Steps circle with a green ring that fills towards your daily goal; tap it to open Samsung Health
- Two circles you choose in Customise (heart rate and battery to start with)
- "Now playing" line with bouncing bars while music plays, from the Now Playing app; it takes
  the place of tomorrow's forecast, so nothing else moves
- 15 colours: White, Coral, Ice, Mint, Lilac, Gold, Tangerine, Ruby, Rose, Orchid, Cobalt, Aqua,
  Lime, Sand and Silver, plus a separate colour for the song line if you like
- A seconds dot that sweeps round the edge, with 60 minute marks (every fifth one bigger)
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
(version 1.3 for the smooth fade when the music stops; 1.2 works too) on your phone and watch.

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
