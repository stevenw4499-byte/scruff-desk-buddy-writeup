# Scruff, a desk buddy for the Elecrow CrowPanel 2.1" knob display

Scruff is a little black fuzzball who lives on my desk. You see him through a round window
with blinds: when he's switched on the blinds roll up, and when he's off they come down.
He sits at his own desk in a tiny pixel-art office, and he gets on with his day while I get
on with mine. He's a friendly face, a timer, a weather report, and a bit of company.

Scruff was designed round from the start: his first version lived in a round-dial
simulator on my PC. The Elecrow CrowPanel 2.1" round knob display is the hardware I'm
building him for. This repo is the build write-up for it: what Scruff does, and how he'll
fit on the panel and be driven by its knob. The app's code isn't published here.

**Where he is today:** Scruff hasn't run on the CrowPanel yet. So far he only runs in an
emulator on my PC.

**About the pictures:** every picture here is a frame from that emulator, cropped into a
480x480 circle to preview how he'll look on the round panel. None of them are photos of
real hardware. I'll add real photos and clips once he's on the panel.

![Scruff at his desk (emulator frame, round crop)](images/office.png)

*Emulator frames in a round crop, previewing the 2.1" round panel. Not real hardware.*

## What he does

- **His room.** A desk with a laptop, a bookshelf, a reading chair, a floor lamp, a plant,
  a mini fridge, and an antique flip clock on the wall. He reads, naps in his chair, waters
  the plant, wipes his desk, tidies the shelf and grabs drinks, all on his own.
- **The window.** It shows the real weather (rain, snow, storms, fog, clouds), and day and
  night follow sunrise and sunset. Ask about the weather and he walks over, looks out, and
  tells you.
- **Trivia game show.** Scruff puts on a bow tie, grabs a mic, and hosts. It has its own
  original theme music, a drumroll before each answer, and confetti at the end.
- **Workouts.** Push-ups, sit-ups, pull-ups on a bar he drags in, and curls with
  dumbbells. He counts the reps and gets sweaty halfway through.
- **Whole scenes.** A workout drags a full gym in from the edge of the screen. Breakfast
  drags in a kitchen, where he cooks pancakes and serves them. Afterwards he drags his
  office back.
- **Little routines.** He hauls in an espresso machine, shotguns an energy drink (with a
  burp), takes photos with his camera, and does tricks: cartwheels, jumping jacks and yoga.
- **Useful stuff.** Focus and break timers on the flip clock, a calculator, unit
  conversions, the time and date, and jokes.
- **Optional PC link.** Over wifi he can see which app I'm in on my PC, using local info
  only, and react to it. He fetches his 3D printer when the slicer is open, for example.
  Nothing on my screen is ever sent anywhere unless I ask him directly.

| | |
|---|---|
| ![Energy drink](images/energy_drink.png) | ![Gym](images/gym.png) |
| ![Kitchen](images/kitchen.png) | ![Game show](images/game_show.png) |
| ![Taking a photo](images/photo.png) | ![Heading off behind the blinds](images/blinds.png) |

![Scruff grabbing an energy drink (emulator clip, round crop)](images/energy_drink.gif)

*Emulator clip in a round crop. Not real hardware.*

## Scruff on the CrowPanel 2.1" (the plan)

None of this is built yet. It's how I plan to fit Scruff to the panel.

### The round 480x480 screen

- **A round window.** The circle of the screen becomes his window frame, and the blinds
  roll up and down inside it, the way his first round-dial version worked.
- **His room, framed on him.** His office is wider than a circle, so the view follows
  Scruff, keeping him and whatever he's doing in the middle. The previews above show the
  framing.
- **Speech bubbles and panels.** Text stays near the middle of the circle, where it's
  widest, and menus and the trivia answers are laid out to fit the round edge.

### The knob

- **Turn** to scroll through his menu (weather, a joke, trivia, timers, his routines),
  to set a timer's minutes, and to pick a trivia answer.
- **Press** to choose. When no menu is open, a press says hello, or asks him to do
  whatever is picked.
- **Turn with nothing open** to look around his room: panning left to his reading chair
  and lamp, or right to the plant and the mini fridge.

### Touch

- Tap Scruff to get his attention or tickle him, and tap menu items and trivia answers
  directly, as a second way to do what the knob does.

## Thanks to Elecrow

Big thanks to [Elecrow](https://www.elecrow.com/), who are sending a CrowPanel 2.1" round
knob display for this project.

- CrowPanel 2.1" knob display: **[product page link goes here](TODO-add-the-CrowPanel-product-page-link)**

Elecrow is welcome to reuse the photos and clips from this write-up.

## Privacy

- Scruff's moods and lines run locally, with nothing sent online.
- The optional PC helper only ever looks at local info (which app is active, and idle time).
- Nothing from my screen goes to any online service unless I ask him.
