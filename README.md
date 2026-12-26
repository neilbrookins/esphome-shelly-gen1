# ESPHome for the Gen1 Shelly Dimmer and Shelly 1, converted over the air

Shelly stopped releasing firmware for its first-generation (Gen1) devices years ago. This repository
shows how I moved all 20 of my Gen1 Shellys to [ESPHome](https://esphome.io) **over the air, without
opening a wall box or soldering**, and shares the ESPHome configuration they now run.

The Shelly 1 conversion is well documented elsewhere. The **original Shelly Dimmer (SHDM-1, "Dimmer 1")**
is not: ESPHome's own [Shelly Dimmer page](https://esphome.io/components/light/shelly_dimmer/) covers
the Dimmer 2, and when I started I couldn't find anyone describing an over-the-air conversion of a
Dimmer 1. Four of them now run ESPHome in my house, with every feature I used on the Shelly firmware
and some it never had. If you own a Dimmer 1 and wonder whether ESPHome will work on it: it does, and
this is how.

## What has been tested

| Device | Model | Units converted | Wall inputs |
|---|---|---|---|
| Shelly 1 (Gen1) | SHSW-1 | 16 (13 on 120 V AC, 3 on 12 V DC) | toggle switch, push button, garage door reed switch |
| Shelly Dimmer (Gen1) | SHDM-1 | 4 (120 V, 60 Hz, LED bulbs) | one push button; two push buttons (up/down) |

That is the whole list. **Nothing else has been tested**: not the Dimmer 2, Shelly 1PM, Shelly 2.5 or
any other Gen1 device, and not 230 V / 50 Hz mains. The Shelly 1 configuration here should work on any
SHSW-1; the dimmer settings that depend on your bulbs (see [Tuning a dimmer](#tuning-a-dimmer)) will
need adjusting for yours.

My network: Home Assistant with the ESPHome Device Builder app, and an ASUS RT-AX86U Pro router (which
needed one workaround, below).

## Before you start: read this

- **The Dimmer change can't be undone.** The Dimmer has two chips: an ESP8266 (Wi-Fi) and an STM32
  that does the actual dimming and power metering. On its first boot, ESPHome replaces the STM32's
  Shelly firmware with the open-source
  [jamesturton/shelly-dimmer-stm32](https://github.com/jamesturton/shelly-dimmer-stm32) firmware.
  There is no known way back to stock Shelly firmware afterwards. The Shelly 1 has only the ESP8266.
- **Over-the-air flashing can brick a device.** If a step fails badly, the only recovery is a wired
  (serial) connection, which means taking the device out of the wall. All 20 of mine went through
  without one, but plan for the possibility.
- **Step 1's original download server is gone: don't use it.** The converter in Step 1,
  [yaourdt/mgos-to-tasmota](https://github.com/yaourdt/mgos-to-tasmota), was downloaded from its own
  server, dl.dasker.eu. That worked for my first 18 devices in early December 2026, but by December 25
  the address redirected to an unrelated website and my next Shelly failed to download it. A Shelly
  installs whatever firmware that address hands it, so don't point one there even if it seems to work
  again. Step 1 below uses the files from the project's GitHub release instead, served from your own
  network. The maintainer has said he can no longer maintain the project, so keep a copy of the files.
- **Write down your Shelly settings first.** Before converting each device, note its settings in the
  Shelly web page: input/button mode, power-on default, and for a dimmer the dimming type
  (leading/trailing edge), minimum brightness, transition time and night mode. You'll carry them into
  the ESPHome file. Once converted, the Shelly page is gone.
- **Work on mains devices safely.** Nothing here requires opening the wall box, but the devices are
  live. If you need to get at one, turn the breaker off.

## The conversion: three over-the-air steps

Each device goes **stock Shelly → Tasmota → Tasmota-minimal → ESPHome**. Each arrow is one firmware
upload over Wi-Fi.

You'll need the device's IP address throughout (from the Shelly app or your router).

### Step 1: Stock Shelly firmware → Tasmota

The converter's own download server no longer works (see above), so you serve its file yourself, from
a computer on your network that the Shelly can reach with an `http://` address. I used Home Assistant,
which serves the files in its `www` folder at `http://HA_IP:8123/local/`.

1. Download the converter for your device from the project's GitHub release
   ([release-v0.4.6](https://github.com/yaourdt/mgos-to-tasmota/releases/tag/release-v0.4.6)), and
   check its SHA-256 matches:

   | Device | File | SHA-256 |
   |---|---|---|
   | Shelly 1 | [mg2tasmota-Shelly1.zip](https://github.com/yaourdt/mgos-to-tasmota/releases/download/release-v0.4.6/mg2tasmota-Shelly1.zip) | `8bead8a34b5b1adcb20372122f3fb159344e1575f0a85fdfddb1024f0a0973da` |
   | Shelly Dimmer (Dimmer 1) | [mg2tasmota-ShellyDimmer1.zip](https://github.com/yaourdt/mgos-to-tasmota/releases/download/release-v0.4.6/mg2tasmota-ShellyDimmer1.zip) | `3cf9b5c26ce8f0c52d4f4084f64c6e02fad754a6dcf7853b44a7998f69c64ebe` |

2. Put the file, still zipped, in Home Assistant's `www` folder, for example in `www/shelly-ota/`
   (the File editor app can upload it). It's then at
   `http://HA_IP:8123/local/shelly-ota/mg2tasmota-Shelly1.zip`.
3. Make sure the Shelly is connected to a Wi-Fi network with internet access, then open this address
   in a browser, replacing `SHELLY_IP` and `HA_IP`:

   `http://SHELLY_IP/ota?url=http://HA_IP:8123/local/shelly-ota/mg2tasmota-Shelly1.zip`

   For a Dimmer, use `mg2tasmota-ShellyDimmer1.zip` instead.

The device downloads an intermediate firmware, restarts once or twice, then installs Tasmota and
restarts again. Give it a few minutes. It then opens its own Wi-Fi hotspot, named `tasmota-...`.

Join that hotspot, browse to `http://192.168.4.1`, and enter your Wi-Fi name and password. **Mine
needed the Wi-Fi details entered twice on every device before Tasmota joined the network** (pasted
both times, so not a typo). If it doesn't join after the first try, enter them again.

Find the device's new IP address (from your router) and open it in a browser: you should see Tasmota.
You don't need to configure Tasmota; it's only a stepping stone.

### Step 2: Tasmota → Tasmota-minimal

The ESPHome firmware is larger than 500 KB, and on these 1 MB devices full Tasmota doesn't leave
enough room to upload it. Tasmota's documentation says to install the minimal build first in that case
([Tasmota: Upgrading](https://tasmota.github.io/docs/Upgrading/)).

In Tasmota's web page: **Firmware Upgrade**, put this in the OTA URL box and choose **Start upgrade**:

```
http://ota.tasmota.com/tasmota/release/tasmota-minimal.bin.gz
```

When it restarts, the page shows the minimal version, with only the upgrade page left. Don't upgrade
from minimal to minimal; go straight to step 3.

### Step 3: Tasmota-minimal → ESPHome

1. In the ESPHome Device Builder, create the device's configuration file (start from one of the
   [examples](examples/), described below) and let it compile.
2. Download the firmware: on the device, **⋮ → Install → Advanced options → Download firmware
   binary → Firmware image → Download**. For an ESP8266, ESPHome's own
   [Tasmota migration guide](https://esphome.io/guides/migrate_sonoff_tasmota/) also says to use the
   "Firmware image" download. **In Chrome, check the download:** Chrome may flag the file as possibly
   unsafe (it's an unfamiliar binary) and won't save it until you choose **Keep** in its download
   notice at the top right.
3. In Tasmota-minimal's **Firmware Upgrade** page: **Choose File**, pick the file you downloaded,
   and choose **Start upgrade**.

The device restarts into ESPHome and joins your Wi-Fi with the details in your configuration.
**On a Dimmer, this first boot also flashes the STM32 chip**, automatically (`firmware: update: true`
in the package). Leave it powered while it does.

### Step 4: Home Assistant

The goal of this step is that nothing else in Home Assistant notices the swap. Automations, scripts,
scenes, dashboards and voice commands find a device by its **entity ID** (like `light.hall_bath_light`),
so if the new ESPHome entities end up with the old IDs, all of them keep working unchanged.

**1. Before removing anything, write down what the old Shelly device has.** For each of its entities
(the relay or light, the button event, power and so on), open its settings and note:

- The **entity ID**.
- The **icon**, the **area**, any **aliases**, and which **voice assistants** it's exposed to.
- Whether the relay shows up as a **light** or a **switch**. A Gen1 Shelly relay is a switch in
  Home Assistant unless its **Appliance type** is set to light in the Shelly's own settings. Many of
  mine were, so they were lights in Home Assistant, and my automations and voice commands use
  `light.` IDs for them.

The device's **Related** tab lists the automations, scripts, scenes and dashboards that use it, so
you know what to check afterwards.

**2. Remove the old device from the Shelly integration.** This frees its entity IDs for reuse.

**3. Add the new ESPHome device.** Home Assistant discovers it; enter the API key from the device's
configuration file, and give it the same area.

**4. Rename the new entities to the old entity IDs, and restore their icons, aliases and voice
settings.** The Shelly 1 package always makes the relay a **switch**. If yours was a light:

1. Open the new switch's settings and set **Show as** to **Light**. Home Assistant makes a light
   entity on the same device and hides the switch.
2. Rename that light to the old `light.` ID.
3. Put the icon, aliases and voice settings on the light, not the hidden switch.

(The Dimmer is already a light.)

**5. Check.** Go back through the automations, scripts and dashboards from the **Related** tab and
try your voice commands. Finally, remove the device from the Shelly app.

If your browser shows the old Shelly page at the device's address afterwards, it's a cached copy:
reload the page.

## How the configuration is organized

Every device shares the same core configuration, so there is nothing to copy from one device file to
the next. Each device file is short: it sets that device's own values, then picks two **packages**
from this repository: one **base** package for the hardware, and one **input** package for how the
wall switch behaves.

| Package | What it does |
|---|---|
| [`shelly1-base.yaml`](packages/shelly1-base.yaml) | Shelly 1: relay, input, Wi-Fi, API, web page, diagnostics |
| [`shelly1-input-edge.yaml`](packages/shelly1-input-edge.yaml) | Toggle (rocker) switch: every flip toggles the relay (Shelly "edge" mode) |
| [`shelly1-input-momentary.yaml`](packages/shelly1-input-momentary.yaml) | Push button: toggles on press, plus `single` and `long` press events (Shelly "momentary" mode) |
| [`shelly1-input-garage.yaml`](packages/shelly1-input-garage.yaml) | Garage door opener: 0.5 s relay pulse, input reads the door's reed switch |
| [`shelly-dimmer1-base.yaml`](packages/shelly-dimmer1-base.yaml) | Dimmer: light, power metering, temperature, night mode, overheat and overload trips, diagnostics |
| [`shelly-dimmer1-input-one-button.yaml`](packages/shelly-dimmer1-input-one-button.yaml) | One push button (Shelly "one button" mode) |
| [`shelly-dimmer1-input-two-button.yaml`](packages/shelly-dimmer1-input-two-button.yaml) | Two push buttons, up and down (Shelly "dual button" mode) |

A device file looks like this (a Dimmer with one button):

```yaml
substitutions:
  name: breakfast-table
  friendly_name: Breakfast table
  api_key: "REPLACE_WITH_YOUR_API_KEY"
  ap_password: "XXXXXXXXXXXX"
  wifi_ssid: !secret wifi_ssid
  wifi_password: !secret wifi_password
  restore_mode: RESTORE_DEFAULT_OFF
  leading_edge: "false"
  min_brightness: "50"
  max_brightness: "600"
  transition: 5s
  max_power: "60"
  max_temp: "80"
  temp_resume: "70"

packages:
  base: github://neilbrookins/esphome-shelly-gen1/packages/shelly-dimmer1-base.yaml
  input: github://neilbrookins/esphome-shelly-gen1/packages/shelly-dimmer1-input-one-button.yaml
```

ESPHome fetches the packages from GitHub when it compiles; the devices themselves never need the
internet. If you'd rather not depend on GitHub at all, copy the packages into your ESPHome folder and
use `!include` instead.

### Staying up to date, or pinning a version

As written above, with no version on the end, your devices get the latest packages from this
repository whenever ESPHome rebuilds them. That's how I run my own devices: fixes and improvements
arrive with the next rebuild. The trade-off is that a change arrives without you choosing it. If a
change ever breaks your build, the build stops and the device keeps its current firmware until you
fix it; but a change that builds fine and behaves differently installs like any other.

If you'd rather decide when to take changes, pin a release by adding its version to the end:

```yaml
packages:
  base: github://neilbrookins/esphome-shelly-gen1/packages/shelly-dimmer1-base.yaml@v1.0.0
  input: github://neilbrookins/esphome-shelly-gen1/packages/shelly-dimmer1-input-one-button.yaml@v1.0.0
```

Nothing then changes until you edit the version number. ESPHome won't tell you about a new release,
so to hear about them, use **Watch → Custom → Releases** on this repository's GitHub page, and read
what changed before moving to the new version.

Remote packages can't read `secrets.yaml` (an ESPHome rule), so the device file reads your Wi-Fi
details with `!secret` and passes them in. Put them in your ESPHome folder's `secrets.yaml`, as in
[`examples/secrets.yaml`](examples/secrets.yaml).

### Settings

| Setting | Shelly 1 | Dimmer | What it is |
|---|---|---|---|
| `name` | ✓ | ✓ | ESPHome device name (lowercase, dashes) |
| `friendly_name` | ✓ | ✓ | Name shown in Home Assistant |
| `api_key` | ✓ | ✓ | API encryption key; also encrypts firmware updates. Unique per device |
| `ap_password` | ✓ | ✓ | Password for the fallback hotspot, at least 8 characters. Unique per device |
| `wifi_ssid`, `wifi_password` | ✓ | ✓ | Your Wi-Fi, from `secrets.yaml` |
| `restore_mode` | ✓ | ✓ | What happens after a power cut: `RESTORE_DEFAULT_OFF` (back to its last state; off if unknown), `RESTORE_DEFAULT_ON` (last state; on if unknown), `ALWAYS_ON` or `ALWAYS_OFF` |
| `leading_edge` | | ✓ | `"true"` for leading edge, `"false"` for trailing edge |
| `min_brightness` | | ✓ | Output at 1 %, on a 0–1000 scale |
| `max_brightness` | | ✓ | Output at 100 %, 0–1000 (default 1000) |
| `transition` | | ✓ | Fade time for on/off from Home Assistant, e.g. `5s` |
| `max_power` | | ✓ | Watts: turns the light off after two readings in a row above this |
| `max_temp`, `temp_resume` | | ✓ | °C: turns off above `max_temp`; can turn on again below `temp_resume` |
| `dim_speed` | | optional | Hold-to-dim speed (default `1.0`; lower is slower) |
| `night_mode`, `night_start`, `night_end`, `night_brightness` | | optional | Night mode's starting values; all adjustable later from Home Assistant |
| `hard_max_power` | | optional | Watts: turns off at once above this (default 200, the Dimmer's rated maximum) |

The [examples](examples/) folder has seven complete device files from my house, with the keys and
passwords replaced by placeholders: three one-button dimmers (one trailing edge, two leading edge with
night mode), a two-button dimmer, a toggle switch, a push button and a garage door opener.

## What the Dimmer does

Everything my Dimmers did on Shelly firmware, plus a few things they didn't:

- **Wall button, Shelly-style:** a short press toggles; holding dims, reversing direction on each hold
  (or up/down buttons with the two-button package); the light blinks once when a hold reaches full or
  minimum. On/off fades from the button are proportional to brightness, so a press at minimum acts at
  once instead of seeming to do nothing.
- **Double click** goes to full brightness, ignoring night mode.
- **Night mode:** during set hours, turning the light on goes to the night brightness instead of the
  remembered one, with no bright flash first. Hours and brightness are adjustable in Home Assistant.
- **Button events** (`single`, `double`, `long`) in Home Assistant, for automations, like the Shelly 1's.
- **Overheat trip:** turns the light off above `max_temp`, and won't turn on again until it cools.
- **Overload trip in two tiers,** like a circuit breaker: instantly above `hard_max_power`, or after
  two readings in a row above `max_power`. Readings in the first 10 seconds after a restart are
  ignored, because the first one can be garbage: I saw 959 W from a 21 W light. An **Overpowering
  trip** sensor records which tier fired and the reading, for your alerts.
- **Power, energy, voltage, current and temperature** sensors.
- **A maximum-brightness cap,** for bulbs that flicker near full.

## Tuning a dimmer

These took the most time. If you're converting a Dimmer, they'll save you some.

- **Brightness is linear.** The output follows `min_brightness + (max_brightness − min_brightness) ×
  slider`, on a 0–1000 scale. Setting `gamma_correct` made no visible difference on mine.
- **Use the Power sensor to find the minimum.** Lower `min_brightness` until the bulbs go dark at 1 %,
  then raise it a little. Watch the power: 0 W means the bulbs dropped out. Very low readings aren't
  reliable (one read 1 W while dark), so trust your eyes too. Check with the bulbs both cold and
  warm. With mixed bulbs, one brand may stay lit long after the others go dark.
- **Flicker through the range? Try the other edge.** Two of my four dimmers flickered on trailing edge
  (the Shelly setting) and were steady on leading edge.
- **Flicker near full brightness can take a while to appear.** One set of bulbs was fine for a few
  seconds at 780, flickered after 25 seconds, and at 700 flickered only after 45 minutes. Test the top
  end with a long soak, then set `max_brightness` below where it starts.
- **Shelly percentages don't carry over.** A Shelly night brightness of 10 % was far too bright here,
  because 1 % here is already the lowest level the bulbs show. Pick values by eye.
- **The wall inputs see raw mains.** The SW terminals read 60 Hz half-waves while a button is
  pressed, so the base package bridges the gaps with a short `delayed_off` filter. Too long a filter
  merges the two taps of a double click into one press; 25 ms works.

## Other things I ran into

- **ESP8266 devices dropping off an ASUS router.** On my ASUS RT-AX86U Pro, ESP8266 devices
  intermittently missed DHCP replies and fell off the network. Limiting them to 802.11g
  (`phy_mode: 11G`, in both base packages) fixed it. If your router doesn't need it, you can remove it.
- **The fallback hotspot has a password.** If an ESPHome device can't reach your Wi-Fi for about a
  minute, it opens its own hotspot. Without a password, anyone nearby could join it and upload their
  own firmware through the setup page. Each device here gets its own `ap_password`.
- **The device web page works without internet** (`local: true`). On these 1 MB devices it adds about
  13 KB and still leaves room for updates.
- **Garage door openers get extra protection.** The [garage example](examples/garage.yaml) puts
  a login on the device's web page (`digest`, so the password never crosses the network) and removes
  the setup page from its hotspot. That keeps a way to open the door from a browser when Home
  Assistant or the router is down, without leaving it open to anyone on the network.

## Limitations

- Tested only on the Shelly 1 (SHSW-1) and Shelly Dimmer Gen1 (SHDM-1), on 120 V / 60 Hz, with LED
  bulbs. Other models may need different pins or packages.
- The Dimmer's STM32 firmware change is permanent.
- Step 1 depends on yaourdt/mgos-to-tasmota, which is no longer maintained: keep a copy of its files.
- Dimmer tuning depends on your bulbs; my values are starting points, not answers.

## License

[MIT](LICENSE). Use it, adapt it, share it.
