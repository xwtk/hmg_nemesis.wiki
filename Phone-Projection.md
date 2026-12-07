# Phone Projection

Wireless CarPlay, a steadier Android Auto, directions on the cluster and HUD, and EV routing in Apple Maps and Google Maps. Each feature is its own NEMESIS package, with its own repository. Install them from the [NEMESIS Package Store](https://xwtk.cloud/services/nemesis#package-store).

> [!NOTE]
> The full set needs **NEMESIS 1.17.3 or later** and use [LivePatch](LivePatch): nothing under `/system` is rewritten, and uninstalling a package restores the stock files.

---

## 1. Packages

| Package | Id | What it does | Needs | Source |
|---------|----|--------------|-------|--------|
| Enable Wireless Features | `wireless.projection` | The built-in Wi-Fi and the stock wireless Android Auto. | NEMESIS | [xwtk/wireless.projection](https://github.com/xwtk/wireless.projection) |
| Wireless CarPlay and Improved Android Auto | `projection.carplay-aa` | Wireless CarPlay. CarPlay and Android Auto sessions that recover from drops and freezes. The base for every package below. | `wireless.projection` | [xwtk/projection.carplay-aa](https://github.com/xwtk/projection.carplay-aa) |
| Turn-by-Turn Navigation Projection | `projection.turn-by-turn` | The next turn, distance, lanes and arrival from CarPlay and Android Auto navigation, on the cluster and HUD. | `projection.carplay-aa` | [xwtk/projection.turn-by-turn](https://github.com/xwtk/projection.turn-by-turn) |
| Phone Projection after Wi-Fi Use | `projection.wifi-recovery` | Joining a Wi-Fi network turns off the hotspot wireless CarPlay and Android Auto use. With this, it comes back once Wi-Fi is off. | `projection.carplay-aa` | [xwtk/projection.wifi-recovery](https://github.com/xwtk/projection.wifi-recovery) |
| EV Routing | `projection.ev-routing` | The car's battery level and charging stops in Apple Maps (CarPlay) and Google Maps (Android Auto). Warms the battery on the way to a fast charger. | `projection.carplay-aa` | [xwtk/projection.ev-routing](https://github.com/xwtk/projection.ev-routing) |
| CarPlay Ultra (experimental) | `projection.carplay-ultra` | The car's climate controls, the vehicle panel and themes in CarPlay. Needs iOS 26 or later. Only confirmed to work on the Ioniq 6. | `projection.carplay-aa` | [xwtk/projection.carplay-ultra](https://github.com/xwtk/projection.carplay-ultra) |
| Enhanced Phone Projection (EPP) 4 | `enhanced.projection` | The control app: each feature and add-on on or off, its status, and logs to USB. | `projection.carplay-aa`, `projection.turn-by-turn`, `projection.wifi-recovery` | [xwtk/enhanced.projection](https://github.com/xwtk/enhanced.projection) |

> [!WARNING]
> CarPlay Ultra is experimental. It is only confirmed to work on the Ioniq 6. If it causes problems, turn it off in the EPP app or uninstall `projection.carplay-ultra`.

Build and test tools for EV Routing and CarPlay Ultra are in [xwtk/projection-tools](https://github.com/xwtk/projection-tools). How an add-on plugs into EPP is in [enhanced.projection's ADDONS.md](https://github.com/xwtk/enhanced.projection/blob/main/ADDONS.md).

---

## 2. Install

1. Uninstall what these packages replace: `enhanced.projection` 3.x, `wireless.carplay.aa` and HU Logger (`hu.logger`). NEMESIS refuses to install next to them.
2. Install in this order. Each package patches what the one before it left, and NEMESIS refuses a package whose base is missing.
   1. `wireless.projection`
   2. `projection.carplay-aa`
   3. Any of `projection.turn-by-turn`, `projection.wifi-recovery`, `projection.ev-routing`, `projection.carplay-ultra`
   4. `enhanced.projection`, for the app. It needs `projection.turn-by-turn` and `projection.wifi-recovery`. EV Routing and CarPlay Ultra work without it; the app is where you turn them off and record logs.
3. Restart the head unit once everything is installed.

To uninstall, go in the reverse order: NEMESIS refuses to remove a package another one still needs.

EV Routing, CarPlay Ultra and Turn-by-Turn are on once installed. Turn one off in the EPP app. A change takes effect at the next head unit start.

---

## 3. EV Routing

### 3.1 What you see

- **Apple Maps (CarPlay):** the car's battery level, the charge left on arrival, and charging stops when the trip needs them.
- **Google Maps (Android Auto):** the same battery level and charging stops.
- **Battery preconditioning:** when the next stop on the route is a DC fast charger, the car warms its battery on the way. Android Auto also needs `projection.turn-by-turn` installed and on.

> [!TIP]
> Charging stops only appear when the trip needs one. A short trip with plenty of charge shows only the battery on arrival. To check that EV Routing works, pick a destination farther than your range.

### 3.2 First connection after installing: set up Apple Maps

Apple Maps needs a one-time setup on the iPhone before it uses the car's battery.

1. Install EV Routing and restart the head unit.
2. Connect the iPhone to CarPlay.
3. Open Apple Maps on the iPhone (not on the car's screen). It shows a setup prompt for the car.
4. Follow the prompt to the end.

After that, Apple Maps uses the car's battery. The prompt only comes up the first time.

### 3.3 Which cars

EV Routing reads the car's own data: the model name, the battery's capacity and the charge ports for the head unit's market. Only an EV or plug-in hybrid that reports its battery's capacity gets EV routing. After a head unit start, CarPlay waits up to 2 minutes for the car's data.

---

## 4. Reporting a problem

1. In the EPP app (`enhanced.projection`), turn on **Record Logs** (Settings), restart the head unit, and drive until the problem happens.
2. Insert a USB drive and press **Export Logs to USB**. The logs land in an `EPP-logs-<date>` folder on the drive.
3. Open an [issue](https://github.com/xwtk/hmg_nemesis/issues) with:
   - the car, model year and market
   - the head unit firmware (General Settings › SW Info)
   - the phone and its iOS or Android version
   - the whole `EPP-logs-<date>` folder (every `seg-*` file), starting from when the car was turned on. The first lines show which packages loaded and what they found.

For EV Routing, the log lines start with `[EV Routing]`. A line `CarPlayEV native_send=0` every 5 seconds means the iPhone asked for the battery data and the head unit is sending it.
