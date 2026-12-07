# Phone Projection

Wireless CarPlay, a steadier Android Auto, directions on the cluster and HUD, and EV routing in Apple Maps and Google Maps. Each feature is its own NEMESIS package, with its own repository. Install them from the [NEMESIS Package Store](https://xwtk.cloud/services/nemesis#package-store).

> [!NOTE]
> The full set needs **NEMESIS 1.17.3 or later**. The packages use [LivePatch](LivePatch), so nothing under `/system` is rewritten and uninstalling one restores the stock files.

---

## 1. Packages

| Package | ID | What It Does | Needs | Source |
|---------|----|--------------|-------|--------|
| Enable Wireless Features | `wireless.projection` | The built-in Wi-Fi and the stock wireless Android Auto. | NEMESIS | [xwtk/wireless.projection](https://github.com/xwtk/wireless.projection) |
| Wireless CarPlay and Improved Android Auto | `projection.carplay-aa` | Wireless CarPlay, plus CarPlay and Android Auto sessions that recover from drops and freezes. Every package below builds on it. | `wireless.projection` | [xwtk/projection.carplay-aa](https://github.com/xwtk/projection.carplay-aa) |
| Turn-by-Turn Navigation Projection | `projection.turn-by-turn` | The next turn, distance, lanes and arrival from CarPlay and Android Auto navigation, on the cluster and HUD. | `projection.carplay-aa` | [xwtk/projection.turn-by-turn](https://github.com/xwtk/projection.turn-by-turn) |
| Phone Projection after Wi-Fi Use | `projection.wifi-recovery` | Joining a Wi-Fi network turns off the hotspot that wireless CarPlay and Android Auto use. This brings it back once Wi-Fi is off. | `projection.carplay-aa` | [xwtk/projection.wifi-recovery](https://github.com/xwtk/projection.wifi-recovery) |
| EV Routing | `projection.ev-routing` | The car's battery level and charging stops in Apple Maps (CarPlay) and Google Maps (Android Auto). Warms the battery on the way to a fast charger. | `projection.carplay-aa` | [xwtk/projection.ev-routing](https://github.com/xwtk/projection.ev-routing) |
| CarPlay Ultra (Experimental) | `projection.carplay-ultra` | The car's climate controls, the vehicle panel and themes in CarPlay. Needs iOS 26 or later. Only confirmed to work on the Ioniq 6. | `projection.carplay-aa` | [xwtk/projection.carplay-ultra](https://github.com/xwtk/projection.carplay-ultra) |
| Enhanced Phone Projection (EPP) 4 | `enhanced.projection` | The control app: each feature and add-on on or off, its status, and logs to USB. | `projection.carplay-aa`, `projection.turn-by-turn`, `projection.wifi-recovery` | [xwtk/enhanced.projection](https://github.com/xwtk/enhanced.projection) |

> [!WARNING]
> CarPlay Ultra is experimental and only confirmed to work on the Ioniq 6. If it causes problems, turn it off in the EPP app or uninstall `projection.carplay-ultra`.

The build and test tools for EV Routing and CarPlay Ultra live in [xwtk/projection-tools](https://github.com/xwtk/projection-tools). For how an add-on plugs into EPP, see [enhanced.projection's ADDONS.md](https://github.com/xwtk/enhanced.projection/blob/main/ADDONS.md).

---

## 2. Install

1. Uninstall what these packages replace: `enhanced.projection` 3.x, `wireless.carplay.aa` and HU Logger (`hu.logger`). NEMESIS refuses to install next to them.
2. Install in this order. Each package patches on top of the one before it, and NEMESIS won't install a package whose base is missing.
   1. `wireless.projection`
   2. `projection.carplay-aa`
   3. Any of `projection.turn-by-turn`, `projection.wifi-recovery`, `projection.ev-routing`, `projection.carplay-ultra`
   4. `enhanced.projection`, for the app. It needs `projection.turn-by-turn` and `projection.wifi-recovery`. EV Routing and CarPlay Ultra work without it, but the app is where you turn them off and record logs.
3. Restart the head unit once everything is installed.

To uninstall, go in reverse order. NEMESIS won't remove a package that another one still needs.

EV Routing, CarPlay Ultra and Turn-by-Turn switch on as soon as they're installed. You can turn each one off in the EPP app; the change takes effect at the next head unit start.

---

## 3. EV Routing

### 3.1 What You See

- **Apple Maps (CarPlay):** the car's battery level, the charge left on arrival, and charging stops when the trip needs them.
- **Google Maps (Android Auto):** the same battery level and charging stops.
- **Battery preconditioning:** when the next stop is a DC fast charger, the car warms its battery on the way there. On Android Auto this also needs `projection.turn-by-turn` installed and on.

> [!TIP]
> Charging stops only appear when the trip needs one, so a short trip with plenty of charge just shows the battery on arrival. To test EV Routing, pick a destination beyond your range.

### 3.2 First Connection After Installing: Set Up Apple Maps

Before Apple Maps uses the car's battery, it needs a one-time setup on the iPhone.

1. Install EV Routing and restart the head unit.
2. Connect the iPhone to CarPlay.
3. Open Apple Maps on the iPhone (not on the car's screen). It shows a setup prompt for the car.
4. Follow the prompt to the end.

That's it. The prompt only appears the first time.

> [!NOTE]
> If the setup prompt never appears, or Apple Maps doesn't pick up the car's EV data, unpair the iPhone from the head unit and pair it again. CarPlay sends the EV flags on a fresh pairing, so re-pairing makes Apple Maps pick them up.

### 3.3 Which Cars

EV Routing reads the car's own data: its model name, battery capacity, and the charge ports for the head unit's market. It only works on an EV or plug-in hybrid that reports its battery capacity. After the head unit starts, CarPlay can wait up to 2 minutes for that data.

---

## 4. Reporting a Problem

1. In the EPP app (`enhanced.projection`), turn on **Record Logs** (Settings), restart the head unit, and drive until the problem happens.
2. Plug in a USB drive and press **Export Logs to USB**. The logs are saved to an `EPP-logs-<date>` folder on the drive.
3. Open an [issue](https://github.com/xwtk/hmg_nemesis/issues) with:
   - the car, model year and market
   - the head unit firmware (General Settings › SW Info)
   - the phone and its iOS or Android version
   - the whole `EPP-logs-<date>` folder (every `seg-*` file), starting from when the car was turned on. The first lines show which packages loaded and what they found

EV Routing's log lines start with `[EV Routing]`. If `CarPlayEV native_send=0` shows up every 5 seconds, the iPhone has asked for the battery data and the head unit is sending it.
