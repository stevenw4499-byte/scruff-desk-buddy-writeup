# Scruff, a desk buddy

Scruff is a little black fuzzball who lives on my desk. You see him through a window
with blinds: when he's switched on the blinds roll up, and when he's off they come down.
He sits at his own desk in a tiny pixel-art office, and he gets on with his day while I get
on with mine. He's a friendly face, a timer, a weather report, and a bit of company.

This repo is the build write-up. It has pictures, what he does, and the plan for the
hardware side. The app's code isn't published here.

**Where he is today:** Scruff hasn't run on real hardware yet. So far he only runs in an
Android emulator on my PC. Putting him on real devices is the next step.

**About the pictures:** every picture here is a frame from that emulator, cropped into a
480x480 circle to preview how he might look on the round CrowPanel 2.1" display. None of
them are photos of real hardware.

![Scruff at his desk (emulator frame, round crop)](images/office.png)

*Emulator frames in a round crop, previewing the 2.1" round panel. Not real hardware.*

## What he does

- **His room.** A desk with a laptop, a bookshelf, a reading chair, a floor lamp, a plant,
  a mini fridge, and an antique flip clock on the wall. He reads, naps in his chair, waters
  the plant, wipes his desk, tidies the shelf and grabs drinks, all on his own.
- **The window.** It shows the real weather (rain, snow, storms, fog, clouds), and day and
  night follow sunrise and sunset. Ask about the weather and he walks over, looks out, and
  tells you.
- **Voice.** Say "Hey Scruff" or "Yo Scruff", then ask for anything. Speech recognition runs
  offline, with nothing sent online. He answers out loud with a recorded voice.
- **Trivia game show.** Scruff puts on a bow tie, grabs a mic, and hosts. It has its own
  original theme music, a drumroll before each answer, and confetti at the end.
- **Workouts.** Push-ups, sit-ups, pull-ups on a bar he drags in, and curls with
  dumbbells. He counts the reps out loud and gets sweaty halfway through.
- **Whole scenes.** "Hit a workout" drags a full gym in from the edge of the screen. "Make
  me breakfast" drags in a kitchen, where he cooks pancakes and serves them. Afterwards he
  drags his office back.
- **Little routines.** He hauls in an espresso machine, shotguns an energy drink (with a
  burp), takes photos with his camera, and does tricks: cartwheels, jumping jacks and yoga.
- **Useful stuff.** Focus and break timers on the flip clock, a calculator, unit
  conversions, the time and date, and jokes.
- **Optional PC link.** On wifi he can see which app I'm in on my PC, using local info
  only, and react to it. He fetches his 3D printer when the slicer is open, for example.
  Nothing on my screen is ever sent anywhere unless I ask him directly.

| | |
|---|---|
| ![Energy drink](images/energy_drink.png) | ![Gym](images/gym.png) |
| ![Kitchen](images/kitchen.png) | ![Game show](images/game_show.png) |
| ![Taking a photo](images/photo.png) | ![Heading off behind the blinds](images/blinds.png) |

![Scruff grabbing an energy drink (emulator clip, round crop)](images/energy_drink.gif)

*Emulator clip in a round crop. Not real hardware.*

## Hardware plan (not built yet)

Scruff started life in a round-dial simulator on my PC. Today he runs in an Android
emulator. Neither of these devices has been built yet; they're the plan:

1. **Lenovo Smart Clock 2 (planned).** A 4" 800x480 screen with a mic and a speaker, and
   it's cheap. The plan is to run Scruff on it as a standalone Android app, with the wide
   screen giving his room space on both sides. So far he's only been tested in an emulator
   set up to match it.
2. **Elecrow CrowPanel 2.1" round knob display (planned).** A round screen with a rotary
   knob suits Scruff's original round-window look. The idea is that turning the knob
   scrolls his menu and adjusts timers, and pressing it asks him something.

I'll add photos and clips of the real builds here once they exist.

## Thanks to Elecrow

Big thanks to [Elecrow](https://www.elecrow.com/), who are sending a CrowPanel 2.1" round
knob display for this project.

- CrowPanel 2.1" knob display: **[product page link goes here](TODO-add-the-CrowPanel-product-page-link)**

Elecrow is welcome to reuse the photos and clips from this write-up.

## Privacy

- Scruff's moods and lines run locally in the app. Speech recognition is offline.
- The optional PC helper only ever looks at local info (which app is active, and idle time).
- Nothing from my screen goes to any online service unless I ask him.
