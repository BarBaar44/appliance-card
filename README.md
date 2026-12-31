# Appliance Card

![Appliance Card](https://raw.githubusercontent.com/BarBaar44/appliance-card/main/shot.png)

One Lovelace card for the washing machine and the dishwasher, side by side: what each machine is doing, when it starts or finishes, how far along it is, and whether it needs attention. One JavaScript file, no build step, no dependencies, no card_mod, no Jinja.

* **Status at a glance:** icon, colour and status line per machine, worked out in the card from the machines' own entities. No template sensors needed.
* **Times:** "Start" while waiting for the cheapest electricity hour, "Finish" (washer) or "Ready" (dishwasher) while running, in Home Assistant's time zone.
* **Progress:** bar, percentage and time left while running, with the phase (Rinse, Spin, Main wash, Drying, ...) and the programme (Eco 40-60, Eco 50°, ...) in readable words.
* **Attention:** one badge per machine, most important first, shown only while the machine is not running, since supplies and cleaning can only be dealt with then. It uses the progress bar's place, so the card does not grow. Tap it for the sensor behind it.
* **Unload** blinks softly until the machine is emptied. The washer shakes while running, faster while spinning; the dishwasher bobs. All animations stop when the system asks for reduced motion.
* **Actions:** tap and hold per machine use Home Assistant's own actions, so a tap can open a pop-up (`navigate`) or run a script (`perform-action`). The card never calls services on the machines: start and stop logic stays in your scripts and automations.
* Re-renders only when one of its own entities changes.

![Animations](https://raw.githubusercontent.com/BarBaar44/appliance-card/main/animation.gif)

## Install

HACS > three dots > Custom repositories > add `https://github.com/BarBaar44/appliance-card`, type **Dashboard**. Install, then reload the browser.

Needs HA 2024.11 or newer.

## Use

```yaml
type: custom:appliance-card
```

That shows the washer and the dishwasher with the default entities and actions below. To change anything, list the machines. Each takes a `profile` and overrides only what differs:

```yaml
type: custom:appliance-card
machines:
  - profile: washer
    name: Laundry
    tap_action:
      action: navigate
      navigation_path: "#laundry"
  - profile: dishwasher
    entities:
      salt: null          # null switches that part off
```

A full example with every entity is in [appliances.yaml](appliances.yaml).

Or use the card editor: one section per machine with its profile, name, every entity in use (the profile's defaults included), tap and hold actions and the more-info entity, plus the title and colours. An empty slot after the last machine adds one (up to three); setting a machine to None removes it and the ones after it. Clearing an entity switches that part off. Changing a machine's profile starts it from the new profile's defaults. Only values that differ from the defaults are written to the YAML, and options the editor does not show, such as `grid_options`, are kept.

### Card options

| Option     | Default                                    |
| ---------- | ------------------------------------------ |
| `machines` | washer and dishwasher. One to three machines, one column each |
| `title`    | none                                       |
| `colors`   | see below                                  |

### Machine options

| Option        | Default                                                               |
| ------------- | --------------------------------------------------------------------- |
| `profile`     | required: `washer` or `dishwasher`                                    |
| `name`        | `Laundry` / `Dishwasher`                                              |
| `entities`    | the profile's entities, see below                                     |
| `tap_action`  | washer: `navigate` to `#laundry`. Dishwasher: `perform-action` `script.diashwasher_script` |
| `hold_action` | `more-info`                                                           |
| `entity`      | the target for more-info: machine state (washer), operation state (dishwasher) |
| `auto_start_delay` | washer only: `10`. Minutes the door must stay closed before your auto-start automation sets a programme; `0` switches the countdown off. YAML only |
| `ignore_alarms` | washer only: none. Alarm codes the card never shows, e.g. `[DispenserAbnormal]` for a dispenser that reports a false fault after every dose. YAML only |
| `start_now_action` | washer only: `perform-action` `script.washing_machine_start_now`. The "Start now" button during the auto-start countdown; any Home Assistant action, `null` removes the button. YAML only |

A misspelled entity role shows an error card instead of being ignored.

### Washer

| Role             | Default entity (`…` = `samsung_washer_da_wm_tp2_20_common_`) |
| ---------------- | ---------------------------------------------- |
| `power`          | `binary_sensor.…power`                         |
| `running`        | `binary_sensor.…running`                       |
| `smart_control`  | `binary_sensor.…smart_control` (remote start armed) |
| `machine_state`  | `sensor.…machine_state` (idle, active, pause)  |
| `phase`          | `sensor.…progress`                             |
| `progress`       | `sensor.…progress_percent`                     |
| `remaining`      | `sensor.…completion_time` (minutes)            |
| `program`        | `select.…cycle`                                |
| `start_time`     | `sensor.laundry_start_time`                    |
| `unload`         | `input_boolean.laundry_state_helper`           |
| `door`           | `binary_sensor.laudry_door_sensor_contact` (on = open) |
| `detergent_low`  | `binary_sensor.…detergent_low`                 |
| `drum_clean_due` | `sensor.…drum_clean_due_in` (cycles, 0 or less = due) |
| `alarm`          | `sensor.…alarm_code` (`none` = no alarm)       |
| `auto_start`     | `automation.auto_start_laundry_after_door_closed` (the auto start the countdown follows) |
| `setup_script`   | `script.washing_machine_program_set` (switches the washer on, sets the programme and arms remote control) |

First match wins:

| When                        | Colour    | Status            | Shows                  |
| --------------------------- | --------- | ----------------- | ---------------------- |
| `unload` on                 | unload    | Unload (blinks)   | badge                  |
| machine state `pause`       | attention | Paused            | phase, finish, progress |
| `running` on                | running   | the phase         | programme, finish, progress |
| `smart_control` on          | waiting   | Waiting           | Start time, badge      |
| `smart_control` on, planned start passed | error | Start failed | "Did not start at 03:00", badge |
| `setup_script` running      | starting  | Program start     | "Starting…", badge     |
| `setup_script` ran, remote control never came on | error | Start failed | "Check washer display", badge |
| `setup_script` ran, remote control came on and went off | error | Won't start | "Remote control went off", badge |
| the same, washer switched off | off     | Off               | "Planned start cancelled", badge |
| door closed and power off   | starting  | Program start     | auto-start countdown, Start now (else badge) |
| power on                    | attention | No remote control | badge                  |
| otherwise                   | off       | Off               | badge                  |

Badge: alarm (red, flashes), then detergent low, then drum clean due.

Auto-start countdown: while the door is closed and the washer is off, the line under "Program start" counts down to the auto start, e.g. "Auto start in 8:30", from the moment the door closed (the door entity's `last_changed`) plus `auto_start_delay`. That matches an automation that triggers on the door being closed `for:` that many minutes. Setting a programme by hand switches the washer on, so the countdown stops. The card only shows the countdown; the auto start itself is your automation.

When the time is up, the card follows the `auto_start` automation through its `current` (running) and `last_triggered` attributes:

| Automation                                      | Shows             |
| ----------------------------------------------- | ----------------- |
| switched off                                    | Auto start off (no countdown) |
| running                                         | Starting…         |
| ran, but the washer is still off                | Start failed, "Check washer display" (error colour) |
| no run within 15 s after the delay (its conditions blocked it) | Start missed, "Auto start did not run" (error colour) |

Without an `auto_start` entity (`auto_start: null`) it shows "Starting…" for 2 minutes after the delay and then nothing, so it never claims a start that isn't happening.

Failed starts: the card compares when `setup_script` last ran (`last_triggered`) with when `smart_control` last changed. If remote control never came on, nothing can start the washer, and the washer itself often knows why: some washers wait for a button press on a message such as "detergent low" and ignore remote control until then, without reporting it. Hence "Check washer display". The error stays, also after the washer switches itself off, until remote control comes on, the script runs again, a wash runs or the door opens or closes. `setup_script: null` switches these checks off. A planned start counts as failed when the washer is still not running 5 minutes after `start_time` (or after arming, if that was later). After a Home Assistant restart the history is gone: a failed start then no longer shows as "Start failed", but with the door closed the countdown starts over.

While the countdown runs, a **Start now** button takes the badge's place. It runs `start_now_action` through Home Assistant's own action handler (so `confirmation:` works too), shows "Starting…" and stays disabled while its script runs (a `script.…` behind `perform-action` is watched) or for 30 seconds after the press; after that, e.g. after a cancelled confirmation or a failed script, it can be pressed again. An alarm badge wins over the button. The card itself calls nothing on the washer: point the action at a script that sets the programme and presses Start.

Alarm: when the washer reports an alarm code during a wash (running or paused), the icon turns red and the alarm replaces the programme or phase on the progress bar in red (the % goes to make room; the bar still shows it), e.g. "Dispenser fault" for `DispenserAbnormal` (the auto-dose detergent dispenser). `ErrorCode_DC` shows as "Door not closed"; other Samsung display codes keep the code (`ErrorCode_UE` → "Error UE"), and other codes are spelled out (`WaterSupplyError` → "Water supply error"). An alarm that is still there after the wash becomes the first badge. `none`, `unknown` and `unavailable` are no alarm. Several codes at once (`DispenserOpen, DispenserAbnormal`) are each labelled (`DispenserOpen` → "Auto-dose tank removed"); codes in `ignore_alarms` are left out, so a reading with only ignored codes is no alarm.

### Dishwasher

| Role              | Default entity                                    |
| ----------------- | ------------------------------------------------- |
| `operation_state` | `sensor.siemens_dishwasher_operation_state`       |
| `power`           | `switch.siemens_dishwasher_power`                 |
| `door`            | `binary_sensor.siemens_dishwasher_door` (on = open) |
| `progress`        | `sensor.siemens_dishwasher_program_progress`      |
| `remaining`       | `sensor.siemens_dishwasher_remaining_program_time` (hours) |
| `phase`           | `sensor.siemens_dishwasher_program_phase`         |
| `program`         | `sensor.siemens_dishwasher_active_program`        |
| `rinse_aid`       | `sensor.siemens_dishwasher_rinse_aid`             |
| `salt`            | `sensor.siemens_dishwasher_salt`                  |
| `machine_care`    | `binary_sensor.siemens_dishwasher_machine_care`   |
| `start_time`      | `sensor.dishwasher_start_time`                    |

First match wins:

| When                               | Colour    | Status          | Shows                     |
| ---------------------------------- | --------- | --------------- | ------------------------- |
| operation state unavailable        | off       | Unavailable     |                           |
| `error` or `aborting`              | error     | Error           |                           |
| `actionrequired`                   | attention | Action required |                           |
| `run`                              | running   | the phase       | programme, ready, progress |
| `pause`                            | attention | Paused          | phase, ready, progress    |
| `finished`                         | unload    | Unload (blinks) | badge                     |
| door closed                        | waiting   | Waiting         | Start time, badge         |
| otherwise                          | off       | Door open       | badge                     |

`finished` wins over the door, because the dishwasher opens its own door near the end of a programme. Badge: rinse aid empty, salt empty, rinse aid nearly empty ("Refill rinse aid"), salt nearly empty ("Refill salt"), then machine care due. Rinse aid empty and salt empty show red and flash; the other badges stay amber. The dishwasher reports `nearly_empty` as its refill warning; `empty` is rare in practice. Sensors that are `unknown` while the dishwasher is off are normal.

Remaining time follows the sensor's own unit (`min`, `h` or `s`) when it has one, else minutes for the washer and hours for the dishwasher. A timestamp works too.

### Colors

Each key takes any CSS color (`"#ff9800"`, `orange`, `var(--orange-color)`).

```yaml
colors:
  running: teal
```

| Key         | Used for                                         | Default               |
| ----------- | ------------------------------------------------ | --------------------- |
| `running`   | running                                          | `var(--green-color)`  |
| `waiting`   | waiting for the planned start                    | `var(--orange-color)` |
| `starting`  | washer door closed, auto start coming            | `var(--yellow-color)` |
| `attention` | paused, action required, washer on without remote control | `var(--amber-color)` |
| `unload`    | finished, waiting to be emptied                  | `var(--red-color)`    |
| `error`     | dishwasher error, washer start failed            | `var(--error-color)`  |
| `off`       | off, door open, unavailable                      | `var(--disabled-color)` |
| `badge`     | attention badges                                 | `var(--amber-color)`  |
| `badge_empty` | rinse aid or salt empty, washer alarm (flashes) | `var(--red-color)`    |

## Layout

With two machines the right one is mirrored: icon on the far right, text aligned right. Progress bars always fill from left to right. With one or three machines every column is left aligned.

## Sizing

Full width by default (12 columns, height follows the content). The card is at most 118px high, so it fits 2 rows (120px) like the Heating Control Card with one room, and 62px when both machines are off without badges.

## Development

The card needs nothing to run. Tests use jsdom:

```sh
npm install
npm test
```

A release is made by bumping `VERSION` in `appliance-card.js`, adding a `## vX.Y.Z` section to [CHANGELOG.md](CHANGELOG.md), committing, and pushing a matching tag. The Release workflow checks the tag against `VERSION`, runs the tests and publishes the GitHub release with that changelog section as its notes.

## Licence

MIT
