# Gear

Draco and Naos are named after stars. What I train in, how far it's gone, and when to replace it. Each session's front matter has a `gear:` field with one of the IDs below, and the totals table is rebuilt from those fields every time the site builds.

*Last updated 2026-12-09.*

## Strava mileage
Updated from Strava's gear totals after every activity. Strava totals include everything logged to that gear, including sessions from before this journal.

*As of 2026-12-06 (after the first 5 km).*

| Gear | Type | Strava name | Brand / model | Strava distance | Status | Replace / service at |
|---|---|---|---|---|---|---|
| [Winflo 12](#winflo-12) | Shoe | Winflo 12 | Nike Winflo 12 | 21.3 km | Active | 600–800 km (~3% used) |
| [Moab](#moab) | Shoe | — | Merrell Moab | 6.4 km | Active (walking/hiking) | — |
| [FuzionFit+](#fuzionfit-plus) | Shoe | not in Strava | Puma FuzionFit+ | — (45.4 km in this journal) | Retired from running | — |
| [Naos](#naos) | Bike | Naos | Decathlon Triban RC520 (road) | 160.0 km | Active | Repaired 12-09 after the 12-08 crash; cosmetic chips on derailleur and shifter |
| [Draco](#draco) | Bike | Draco | Cosmic Eldorado 1.0L (MTB) | 92.2 km | Active | — |
| [Arrow](#arrow) | Bike | Arrow | Road bike | 828.8 km | Retired (sold) | — |

## Distance logged in this journal

<!-- gear-totals -->

*Built from each session's `gear:` field. Run distances include warm-up and cool-down walking.*

## Shoes

### Nike Winflo 12 · `winflo-12` {#winflo-12}
- **Status:** active, main running shoe
- **Bought:** 2026-11-28
- **Why:** the most cushioned of the shoes I tried (Puma Darter Pro, adidas Adizero and Questar, Nike Pegasus 42, ASICS Gel Pulse 17). At my easy pace, protection matters more than weight or a responsive feel.
- **Replace at:** ~600–800 km, or earlier if the midsole feels flat or the outsole wears through
- **Notes:** first run 11-30: felt much better and faster than the FuzionFit+. Both calves ached, so ease in. Added to Strava as gear.

### Puma FuzionFit+ · `fuzionfit-plus` {#fuzionfit-plus}
- **Status:** retired from running 2026-11-28; walking only
- **Used for:** every run from 2026-11-03 to 2026-11-28
- **Why retired:** compressed midsole, worn outsole, soft heel counter. Feet were the limiter on 11-26 and 11-28.

### Merrell Moab · `moab` {#moab}
- **Status:** active, walking and hiking (not for running)

## Bikes

### Naos · Triban RC520 · `naos` {#naos}
- **Bike:** Decathlon Triban RC520, size S
- **Name:** after Naos (Zeta Puppis), a hot blue supergiant star in the constellation Puppis
- **Status:** active, new
- **Weight:** 12 kg in Strava, which includes about 1 kg of added gear (so roughly 11 kg for the bike itself)
- **Use:** longer road rides and Zone 2 base
- **Fit:** first long ride 11-29 (~50 km). Left shoulder blade, outer arm and outer palms sore, plus lower left back on the hard last leg; the hoods feel set too high on the bars. To do: level the hoods with the bar tops, check the saddle is level and the height is right (no hip rocking), recheck after the next ride. 12-01: wrist fine, left arm sore again, brief knee pain eased by pointing the toes slightly outward. 12-02: the saddle had twisted; realigning it fixed the left-arm pain.
- **Professional fit (2026-12-05, at ~160 km):**
    - Saddle height raised a lot
    - Saddle moved slightly forward
    - Hoods angled inward
    - Stem swapped from the stock 80 mm to 70 mm (shorter reach)
    - To check over the next rides: knee pain gone? palms, shoulder and lower back? any new back-of-knee or hamstring soreness from the higher saddle?
    - Record the saddle height (centre of the crank axle to the top of the saddle) and setback, so the position can be restored if the seatpost slips.
- **Crash (2026-12-08):** hit a pothole about 1 km from home and slid. Right shifter and handlebar scratched; rear derailleur knocked out of alignment (likely a bent derailleur hanger). Rode home.
    - Before the next ride: shop check of the derailleur hanger alignment, rear derailleur, right shifter/brake lever function, bar and stem (alignment and bolts), wheels (true, spokes) and tyres.
    - Don't shift into the largest cog until the hanger is checked; a bent hanger can push the derailleur into the spokes.
    - Damage seen in photos: right shifter hood and lever blade scuffed, bar tape torn through to the bar on the right drop, rear derailleur (Shimano 105) scuffed and out of line.
    - **Helmet cracked and dented: retired.** Replace before the next ride.
    - Bar tape: replace (it was due to come off anyway to level the hoods).
    - **Repaired 2026-12-09:** shop straightened the derailleur hanger and adjusted the rear derailleur at no charge, and fitted new bar tape (paid). New helmet bought (paid). Cosmetic chips remain on the rear derailleur and right shifter; check shifting through all 11 cogs and brake feel on the first ride.

### Draco · Cosmic Eldorado 1.0L · `draco` {#draco}
- **Bike:** Cosmic Eldorado 1.0L, green, 26" MTB
- **Name:** after WD J1330+6435, a greenish white dwarf in the constellation Draco
- **Status:** active
- **Weight:** 15 kg (Strava)
- **History:** restored after sitting abandoned for 7 years. Every ride from 2026-11-07 to 2026-11-19.
- **Maintenance:** bolts back out (lost the bottle cage on 11-12). Check stem, seatpost, saddle clamp, brakes and cage mounts, and use threadlocker.
- **Calories:** Strava undercounts this bike. Estimate from power (kJ ≈ kcal) plus ~0–20%.

### Arrow · road bike · `arrow` {#arrow}
- **Status:** retired (sold)
- **Weight:** 9.5 kg (Strava)
- **Notes:** frame was too big and the bars too wide; fixed partly with a shorter, lower stem.

## Rules
- After every activity: refresh the Strava mileage table from Strava's gear totals and update the "As of" date.
- Tag every session with `gear:`. Use a list if a session used more than one item, e.g. `gear: [winflo-12, moab]`.
- Shoes: note the date when they start to feel flat, as well as the distance.
- Bikes: log maintenance here (date + what was done), not in session entries.
