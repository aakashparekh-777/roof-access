# What's new

## 0.1.84 (December 2026)

- **Alarm shield fix:** with more than one alarm panel, the shield over the house now follows the one that's armed, so it shows whenever your home is armed.

## 0.1.83 (December 2026)

- **Widgets apps add themselves:** apps that put their own widget on your home screen, like Claude's made widgets, now work. You'll be asked to add it, and it goes on the page you're looking at.
- **Live widget previews:** the widget picker shows what a widget really looks like, where the app offers a live preview.
- **Widget settings:** long-press a widget that has its own settings to open them again.

## 0.1.81 (December 2026)

- **Room widgets:** in Make a widget with AI, pick a room for a ready-made widget straight away, no AI needed: its lights and switches, TV, temperature and camera.
- **Colour & shape:** long-press an AI widget to choose its colour, icon shape and background yourself.
- **Older AI widgets** get the new look automatically.
- **Smarter AI widgets:** quicker, better-aimed device picks, and anything you asked for that the AI left out (like an All off button) is added for you.

## 0.1.78 (December 2026)

- **AI widgets, rebuilt:** each widget gets its own colour, a header icon in a playful shape, and sections laid out as grids, rows or columns.
- **New widget parts:** big toggle tiles, rings for batteries and percentages, bars, readings with today's graph, sliders, a media card with artwork and play/pause, camera pictures and people.
- **Always fits:** widgets size themselves to what's in them, so nothing is cut off or left half empty, and names stay readable on small tiles.
- **Changing a widget with AI** resizes it on the home screen when there's room.

## 0.1.75 (December 2026)

- **A fresh look (Material 3 Expressive):** colours from your wallpaper everywhere, rounder shapes, buttons and tiles that change shape when pressed or switched on, and springy, fluid motion throughout.
- **Settings** follow your phone's light or dark mode, with shaped section icons, and pages slide with the back gesture.
- **Make a widget with AI:** long-press the home screen and describe a widget; Home Assistant's AI (Claude first) designs it from your devices. Change it later by describing the change.
- **Tap the house to set it up:** in Settings > Your house, tap a garage door, the front door, the lamp, the car, a parcel or a window to choose its device.
- **On the house:** a garage door left open after dark glows amber, a bar under the car fills while it charges, and whoever gets home appears in their window for a moment.
- **Tiles** for doors, garages and locks say how long they've been that way ("Locked · 2 h").
- **Doorbell:** a Talk button opens the Reolink app.
- **Easier to read:** a faint shade behind the clock over bright wallpapers and snowy days.
- **Calmer at night:** after bedtime the home screen dims when left alone; touch it to bring it back (Settings > Home).

## 0.1.72 (December 2026)

- **Alarm on the house:** a small shield over the roof while the alarm is armed; tap it for the alarm.
- **Tapping the house:** the garage, front door or car glows when you tap it, and a one-time hint shows what you can tap.
- **"Home Assistant offline"** shows in the header when it can't be reached.
- **Doorbell picture:** when the doorbell rings, the camera's picture appears on the home screen.
- **Snow and holidays:** snow settles on the roof after it snows; holiday lights go up in December, lit after dark (with an off switch).
- **TV glow:** your TV is found automatically, and you can choose which window flickers while it's on.
- **Setup** shows what your house found in Home Assistant.

## 0.1.70 (December 2026)

- **Winter wallpaper:** snowflakes now fall only when it is actually snowing (or sleeting). The snowy hills stay all season.

## 0.1.69 (November 2026)

- **Fixed: signed-in phones lost their connection.** After the phone slept, Home Assistant could reject the app until it
  was signed in again, so commands such as Disarm failed, especially away from home. Signing in now stays working, and
  the app reconnects by itself if Home Assistant ever rejects it.
- **Alarm banner:** when your alarm goes off, a red banner with one big Disarm button appears on every home page.
- **Quick Settings tiles:** put up to three Home Assistant devices in your phone's pull-down panel.
- **Away-from-home address:** Roof Access offers to fill it in from Home Assistant (asking you first).
- **Server addresses are locked once saved,** so they can't be changed by accident. Tap Change addresses to edit them.

## 0.1.64 (November 2026)

- **Fixed: disarming could fail.** Right after the fingerprint prompt, a Home Assistant command (such as Disarm) could be
  lost. Commands now always get through, and if Home Assistant can't be reached you'll see a message instead of nothing.
- **Easier to tap the car** outside your house.
- **Keep the house clear:** icons and widgets stay off the house, so it's easy to see and tap (on by default).

## 0.1.62 (November 2026)

- **Sign in to Home Assistant:** log in on your Home Assistant's own page; nothing to copy or paste, and it stays signed in.
- **Find Home Assistant automatically:** Roof Access can find your server on your Wi-Fi.
- **Car battery:** tap the car outside your house to see its battery level for a few seconds.
- **About page:** the version, what's new, and ways to get help, in Settings.
- **What's new:** a short card on your home screen after an update.
- **Accessibility:** shortcut buttons under the clock now tell TalkBack whether they're on, and settings fit tablets better.

## 0.1.58 (November 2026)

- **Car charging on the house:** while your car charges, the house now shows a green glow, a wall charger, energy flowing along the cable and a large pulsing bolt.
- **Works with more cars:** charging is detected from the car's charging power (1 kW or more), and from statuses like IN_PROGRESS, so it works across carmakers.
- **Smaller and faster:** the app download is much smaller and starts a little quicker.

## 0.1.53 (November 2026)

- **Favorite devices:** the devices you've chosen now sit in their own section at the top of the list.
- **Your house settings:** the sensor you've picked is shown on its own at the top, with a Clear button to choose a different one.

## 0.1.41: first test release (November 2026)

The first version for testers.

- **Home screen:** a paged icon grid with a dock, folders, widgets and your choice of gestures.
- **Search:** apps, contacts and the web from one box, with optional Ask Claude / Ask Gemini.
- **Look:** seasonal live wallpaper with real weather, icon shapes and packs, notification badges, and a choice of animations with a live preview.
- **Home Assistant (optional):** device tiles, alerts under the clock, fingerprint confirmation for locks, garage and alarm, and your own house on the wallpaper, with windows, garage doors, car and visitors that follow your devices.
- **Moving in:** import your Nova Launcher layout, and back up to a file or Google Drive.
