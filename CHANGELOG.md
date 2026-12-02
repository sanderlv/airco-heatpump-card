# Changelog

All notable changes to this card are listed here.
Versions follow [Semantic Versioning](https://semver.org): MAJOR.MINOR.PATCH.

- **MAJOR**: a change that breaks existing card configurations.
- **MINOR**: new features, existing configurations keep working.
- **PATCH**: bug fixes only.

## [0.7.0] - 2026-12-02

### Added

- A third indoor unit on the same outdoor unit (multi-split with three units): add it under `indoor`,
  or in the card editor under **Third indoor unit**. The middle unit sits level with the outdoor unit.

## [0.6.2] - 2026-11-30

### Fixed

- No more impossible COP values (below 1) at low load. When the coil of a running indoor unit is less than
  8 °C warmer (or colder) than the room, the COP tile shows `–`: the estimate is too unreliable there.

## [0.6.1] - 2026-11-27

### Changed

- Tiles follow the width of the card, like the drawing: four next to each other, three with smaller text
  on a narrow card (phone).

Release `v0.6` contains the same code as 0.5.3.

## [0.5.3] - 2026-11-27

### Changed

- Smaller outdoor unit, so the indoor units are wider and closer to it.
- The settings icons are larger and spread over the full width of the indoor unit.

## [0.5.2] - 2026-11-27

### Added

- Tap a settings icon to change it: 3D AUTO on/off, next fan speed, next up/down or left/right vane position
  (with the MHI-AC-Ctrl vane selects; without them swing on/off). Hold an icon to open its entity.
- Vane select entities are found automatically (`vanes_select`, `vanes_lr_select`); they also provide the vane
  position when there is no vane sensor.
- MHI drawing: a blue lamp next to the green one while 3D AUTO is on.

### Changed

- 3D AUTO icon: filled in the text color when on (clear in every status, also in standby), outline when off.
- Smaller tiles: four next to each other on a normal card.
- Larger tap areas around the settings icons.

## [0.5.1] - 2026-11-27

### Changed

- Visual editor: the sensor fields now show the sensors the card found by itself (marked "✓ Found automatically")
  instead of empty fields. They are still left out of the YAML; only sensors you choose or change are stored.

## [0.5.0] - 2026-11-27

### Added

- Option `indoor_style`: `standard` (plain box, the default) or `mhi`, a white MHI wall unit with a display
  showing the set temperature, a run lamp, a flap that follows the up/down vanes and a turning cross-flow fan.
  Also in the visual editor.
- Under the air streaks: the status in its color and the settings as icons: fan speed (A or 1–4, bars for the
  speed it runs at), 3D AUTO, up/down vanes and left/right vanes. Swing animates the icons.
- 3D AUTO switch is found automatically (`auto_3d`).
- The compressor color follows the discharge gas temperature (grey, orange, red).

### Changed

- Indoor unit: the set temperature is now the big number, the room temperature is shown small below it.
- More space between two indoor units on one card.
- Help panel and README explain the new icons and colors.

## [0.4.1] - 2026-11-27

### Security

- The card title and the indoor unit names (from the card config or the climate entity's friendly name)
  are now escaped before they go into the card's markup. Before, a name containing HTML could run as script on the dashboard.

### Changed

- README: installation starts with searching for the card in HACS; the custom repository is the fallback.

## [0.4.0] - 2026-11-26

### Added

- Left/right vanes (`vanes_lr`, found automatically for MHI-AC-Ctrl): the air streaks tilt left, center or right,
  fan out with *Wide*, bundle with *Spot* and sweep from left to right with swing.

### Changed

- Up/down vanes now set how far the air streaks reach: short for *Up*, long for *Down*.
  With swing the streaks get longer and shorter in turn. Before, up/down was shown as a sideways tilt.
- Animated preview shows both vane directions.

## [0.3.4] - 2026-11-26

### Fixed

- Two indoor units on one outdoor unit: refrigerant only flows to an indoor unit that is on.
  Each line now has the color and direction of its own unit.
- The grey pipe of the second indoor unit no longer hides the flow of the first on the shared part.

## [0.3.3] - 2026-11-26

### Fixed

- Mobile: the header wraps neatly on narrow screens. The title and the ⓘ button stay together,
  the status moves to the next line when there is not enough room.

### Changed

- Notices have their own row under the title. A protection control (the unit limits itself, usually normal in cold weather)
  is shown in amber; red is kept for real faults (error code, "... anomaly", "Current cut", "Stop by ...").
- The ⓘ explanation includes what the amber and red notices mean.

## [0.3.2] - 2026-11-26

### Fixed

- Title hidden behind the ⓘ button in a narrow card with a long alert chip
  (for example *Protection: Low pressure protection control*). The chips now move to their own line.

## [0.3.1] - 2026-11-26

### Changed

- Editor: the help text of *Airflow per fan speed* explains how the values map to the fan speeds (MHI-AC-Ctrl: 2 = ULo … 5 = Hi).
- README: animated preview, step-by-step filter counter guide with cleaning interval and reminder automation,
  and how to take the airflow from the datasheet.

## [0.3.0] - 2026-11-26

### Added

- ⓘ button next to the title: shows an explanation of the colors and the drawing inside the card (English and Dutch).
  Can be turned off with `help: false` or in the editor.
- Thermostat button on the corner of every indoor unit that opens the climate controls.
  Its thermometer shows the color of the unit's status.

## [0.2.0] - 2026-11-26

### Added

- Visual editor: set everything in the dashboard editor. Under every sensor field it shows
  which sensor was found automatically.
- Tapping the indoor unit (including its temperatures), the title or the status chip opens the climate dialog.
- HACS validation workflow.

### Changed

- README: explanation of the colors, air streaks, refrigerant lines, all values, tiles, timeline and alerts,
  plus a troubleshooting section.

## [0.1.0] - 2026-11-26

### Added

- First release.
- Animated outdoor unit: spinning fan, humming compressor, frosted coil and snowflake during defrost.
- Refrigerant flow between outdoor and indoor unit, reversing when cooling or defrosting.
- Indoor units with a spinning fan and air streaks that follow fan speed and vane position.
- Tiles: power, energy today, estimated COP, compressor, defrosts today and filter counters.
- Timeline of the last 24 hours: heating, cooling, defrost and standby.
- Up to two indoor units on one outdoor unit.
- Automatic entity discovery for MHI-AC-Ctrl (ESPHome).
- English labels, with a Dutch translation (`language: nl`).
