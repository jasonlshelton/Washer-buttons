# Washer Buttons

A five-button box next to the washer that tells [Home Assistant](https://www.home-assistant.io/) **who** started the load, so only the people who pressed a button get pinged when it's done, each in their own way.

## How it works

1. A **power-monitoring smart plug** on the washer lets Home Assistant see when a cycle starts and ends.
2. Next to the washer is a box with **5 light-up arcade buttons**, one per person in the house.
3. Start your load and press your button; it lights up. Press it again to un-claim. Several people can claim the same load.
4. When the washer finishes, **only the people whose buttons are lit get notified**, each through their own notification script (phone notification, an Alexa announcement in their room, or both).
5. **Forgot to start the washer?** If you press your button and the washer doesn't start within about 5 minutes, you get a reminder. About 5 minutes after that, your claim clears (sticky claims stay until the idle release, below).
6. No button pressed means no notification.

### Sticky claims (for people who'd miss a one-time ping)

Some people need more than one notification. Mark them **sticky** and:

- Their claim **stays on after the load finishes**, until they press their button again.
- While their laundry sits there, a color light **blinks in their color** (3 s on, 3 s off). If two sticky people are waiting, it alternates between their colors.
- The blinking stops when they **press their button**, or when **anyone starts a new load** (their claim stays on, so they're notified again when that load finishes).
- It picks up again if Home Assistant restarts.

### Idle release

If the washer sits idle for **an hour**, every claim is released and any blinking stops, because people forget.

## Hardware

| Part | Notes |
|---|---|
| Unexpected Maker FeatherS2 (ESP32-S2) | runs ESPHome |
| 5× 30 mm 5 V LED arcade buttons with built-in microswitch | EG Starts style |
| ULN2803 Darlington array | drives the 5 V button LEDs from the 3.3 V GPIO |
| Power-monitoring smart plug | on the washer, e.g. a Shelly Plug |
| 3D-printed enclosure | see [Enclosure](#enclosure) |

### Wiring

The FeatherS2's 3.3 V GPIO can't drive the buttons' 5 V LEDs directly, so a ULN2803 does the switching: GPIO high pulls that LED's negative leg to ground.

| Person | Button input (to GND) | LED GPIO → ULN2803 input | ULN2803 output → LED− |
|---|---|---|---|
| 1 | GPIO5 | GPIO1 → 1B | 1C |
| 2 | GPIO6 | GPIO3 → 2B | 2C |
| 3 | GPIO12 | GPIO7 → 3B | 3C |
| 4 | GPIO18 | GPIO10 → 4B | 4C |
| 5 | GPIO17 | GPIO11 → 5B | 5C |

- **Buttons:** one side of each switch to its GPIO, the other side to GND. ESPHome enables the internal pull-ups, so no resistors are needed.
- **LEDs:** every LED+ to the Feather's **USB** (5 V) pin, and each LED− to its ULN2803 output. The EG Starts style 5 V buttons have their resistors built in.
- **Ground:** the ULN2803's GND to the Feather's GND.

## ESPHome setup

The config is [`esphome/laundry-box.yaml`](esphome/laundry-box.yaml).

1. Copy `esphome/secrets.example.yaml` to `secrets.yaml` next to it and fill in your WiFi and API key (`secrets.yaml` is git-ignored).
2. Flash it from the ESPHome dashboard. The first time, use **Install → Plug into this computer**: hold **BOOT**, tap **RESET**, release **BOOT** to put the FeatherS2 in bootloader mode, then tap **RESET** after flashing. After that, use **Wirelessly**.
3. In Home Assistant, adopt the device, then open **Settings → Devices & services → ESPHome**, click **Configure** on the laundry-box entry, and tick **Allow the device to perform Home Assistant actions**. Without that, the buttons can't toggle the claim helpers.

If you renamed `person_1` to `person_5` in the HA package, rename the matching `input_boolean.washer_claim_*` entity IDs here too.

## Home Assistant setup

Everything on the HA side is one package: [`homeassistant/packages/washer_buttons.yaml`](homeassistant/packages/washer_buttons.yaml).

1. Put a power-monitoring smart plug on the washer and name its power entity `sensor.washer_power` (or edit the package to match yours).
2. Enable packages in `configuration.yaml` if you haven't already:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
3. Copy `washer_buttons.yaml` into `config/packages/`.
4. Edit the five `washer_notify_person_N` scripts at the bottom: point them at your phones' `notify.mobile_app_*` services or your Alexa announce entities. They're examples of different styles: phone only, Alexa only, phone plus Alexa, and so on.
5. Set up sticky people in **`sensor.washer_sticky_settings`** near the top of the package. It's the only place to change:
   ```yaml
   people: "{{ ['person_1', 'person_2'] }}"           # whose claims are sticky ([] for nobody)
   colors: "{{ {'person_1': 0, 'person_2': 280} }}"   # blink hue each: 0 red, 120 green, 240 blue, 280 purple
   light: "light.notification_light"                  # the color light that blinks
   ```
6. Rename `person_1` to `person_5` to suit your household if you like. The automations find every `input_boolean.washer_claim_*` on their own and call the `script.washer_notify_*` with the same suffix, so just keep each helper and its script's suffix matched. The trigger lists in **Washer forgot to start**, **Washer waiting clear** and **Washer idle release**, the sticky settings, and the ESPHome config need the new names too.
7. Restart Home Assistant (packages aren't reloaded by the YAML reload buttons).

Tune the "running" detection from a History graph of a real load: the package treats more than 5 W for 1 minute as started, and under 5 W for 1 minute as done. Check the **lowest** power your washer draws mid-cycle (soak, rebalance). If it never drops below 5 W while running (ours bottoms out around 7 W), 1 minute is plenty. If it does dip, raise `delay_off`.

**Cloud lights:** if the blinking light is cloud-controlled (an Echo Glow through Alexa, for example), keep the 3-second cadence. Faster blinking can't keep up through the cloud, and a fast loop running for an hour can get throttled.

**Alexa tip:** Alexa bleeps swear words in announcements, but an apostrophe in the middle of the word (`shi't`) gets it spoken normally. Use responsibly. 😄

## Enclosure

3D-printable box with a 45° sloped front, designed in SimpCAD X and sized for a 256 mm bed (Bambu P1S). Files are in [`enclosure/`](enclosure/):

| File | What it is |
|---|---|
| `enclosure.stl` | Main box: 240 × 72.5 × 72.5 mm, open bottom, five 28.5 mm button holes, labels engraved 1.5 mm deep |
| `label-inlays.stl` | "Person 1"–"Person 5" text, 0.8 mm thick, to fill the engraved labels in a second color |
| `enclosure-two-color.3mf` | Box and inlays together, ready for a two-color (AMS) print |
| `bottom-plate.stl` | 3 mm base plate with four M3 clearance holes |

Notes:
- **Inserts:** the four corner posts have 4.2 mm holes for M3 heat-set inserts. The bottom plate screws into them.
- **USB-C:** a slot and two mounting pillars on the back fit a small panel-mount USB-C breakout (M2 screws) for power.
- **Print orientation:** print the box upright (open bottom on the bed). The 45° front prints without supports.
- **Your own names:** the labels say Person 1–5. Swap them with your slicer's text tool, or skip the inlays and label the buttons however you like.

## Repo layout

```
homeassistant/packages/   HA package: washer sensor, claim helpers, sticky settings, automations, scripts
esphome/                  ESPHome config for the button box (secrets via !secret)
enclosure/                STL and 3MF files for the box
```

## License

MIT
