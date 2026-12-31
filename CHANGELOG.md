# Changelog

## v0.5.0

### Added
* **Washer start failures:** when a wash can't start, the washer column turns to the error colour with an alert icon and says why:
  * "Start failed, Check washer display": the programme was sent but remote control never came on, e.g. because the washer waits for a button press on a detergent warning. It stays after the washer switches itself off.
  * "Won't start, Remote control went off": the washer was armed and then lost remote control, e.g. because the detergent tray was opened.
  * "Start failed, Did not start at 03:00": armed, but not running 5 minutes after the planned start.
* New washer role `setup_script` (default `script.washing_machine_program_set`), the script that sets the programme and arms remote control. While it runs the card shows "Starting…". `null` switches the first two checks off.

### Changed
* "Auto start failed" and "Auto start missed" were a small line under "Program start"; they are now the status, in the error colour: "Start failed" and "Start missed".
* Armed and then switched off shows "Off, Planned start cancelled" instead of a failed auto start.

## v0.4.0

### Added
* **Washer auto-start countdown:** while the door is closed and the washer is off, "Program start" now shows a live countdown, e.g. "Auto start in 8:30", instead of the fixed "Auto start in ~10 min". It counts from the moment the door closed plus the new washer option `auto_start_delay` (default 10 minutes, `0` switches it off), shows "Starting…" when the time is up, and stops as soon as the washer is switched on, e.g. by setting a programme by hand.
* **Auto start followed, not guessed:** new washer role `auto_start` (default `automation.auto_start_laundry_after_door_closed`). After the delay the card shows "Starting…" while it runs, "Auto start failed" when it ran but the washer stayed off, "Auto start missed" when it never ran, and "Auto start off" (no countdown) when it is switched off. Without it, "Starting…" shows for 2 minutes and then nothing.
* **Ignore alarms:** new washer option `ignore_alarms`, a list of alarm codes the card never shows (e.g. `[DispenserAbnormal]`). Several codes at once are now split and labelled one by one; `DispenserOpen` shows as "Auto-dose tank removed".
* **Start now:** during that countdown a "Start now" button (in place of the badge) runs the new washer option `start_now_action`, default `perform-action` `script.washing_machine_start_now`; `null` removes it. One press, then "Starting…" while its script runs or for 30 seconds, then pressable again. An alarm badge wins over the button.

## v0.3.1

### Added
* **Washer alarm labels:** `ErrorCode_DC` shows as "Door not closed". Other Samsung display codes show as "Error <code>" (`ErrorCode_UE` → "Error UE") instead of "Error code ue".

## v0.3.0

### Added
* **Washer alarm:** new washer role `alarm` (default `sensor.…alarm_code`). During a wash an alarm turns the icon red and replaces the programme or phase on the progress bar in red (without the %, the bar shows it), e.g. "Dispenser fault" for `DispenserAbnormal`; other codes are spelled out. An alarm still active after the wash is the first badge, red and flashing. Set `alarm: null` to switch it off.

## v0.2.1

### Fixed
* **Dishwasher refill warnings:** the badge now also shows "Refill rinse aid" and "Refill salt" when the dishwasher reports `nearly_empty`. That is the refill warning the dishwasher actually sends; `empty` hardly ever arrives, so the badge never showed. `empty` still comes first, then the nearly-empty warnings, then machine care.

### Changed
* **Empty supplies flash red:** "Rinse aid empty" and "Salt empty" now show red and flash, so they stand out from the amber refill and maintenance badges. New colour key `badge_empty` (default red). The flashing stops under reduced motion.

## v0.2.0

### Added
* **Visual editor:** the title, colours and one section per machine: profile, name, every entity (the profile's defaults shown), tap and hold actions and the more-info entity. An empty slot after the last machine adds one (up to three); None removes a machine. Clearing an entity switches that part off; changing a profile starts the machine from that profile's defaults. Only values that differ from the defaults are written to the YAML (the default washer and dishwasher pair not at all), and options the editor does not show are kept.

## v0.1.0

First release. One card for the washing machine and the dishwasher, side by side, replacing two mushroom template cards and their helper template sensors.

### Added
* **Washer and dishwasher in one card.** The washer on the left, the dishwasher mirrored on the right with its icon on the far right. Fits 2 rows (at most 118px), the same height as the Heating Control Card with one room.
* **Status worked out in the card** from the machines' own entities: colour, icon, status, programme and phase. No Jinja, no template sensors.
* **Times:** Start while waiting for the cheapest hour, Finish (washer) or Ready (dishwasher) while running, in Home Assistant's time zone.
* **Progress** while running: bar, programme, percentage and time left. The remaining time follows the sensor's own unit.
* **Readable names** for programmes and phases (Eco 40-60, Eco 50°, Main wash, Spin, ...), whatever form the raw value arrives in.
* **Attention badge** per machine, only while it is not running: detergent low, drum clean due, rinse aid empty, salt empty, machine care due. It takes the progress bar's place, so the card never grows. Tap it to open the sensor behind it.
* **Animations:** Unload blinks softly until the machine is emptied. The washer shakes while running, faster while spinning; the dishwasher bobs. All stop under reduced motion.
* **Dishwasher states** pause, action required and error. Unknown sensors while the dishwasher is off are treated as normal.
* **Actions:** tap and hold per machine through Home Assistant's own actions (navigate, perform-action, more-info, ...). The card never calls services on the machines.
* **Colours:** every colour configurable with `colors`.
