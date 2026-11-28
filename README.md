# Washer Buttons

A five-button box next to the washer that tells [Home Assistant](https://www.home-assistant.io/) **who** started the load, so only the people who pressed a button get pinged when it's done, each in their own way.

> 🚧 Work in progress: the ESPHome config, Home Assistant automations and enclosure files are being added.

## How it works

1. A **power-monitoring smart plug** on the washer lets Home Assistant see when a cycle starts and ends.
2. Next to the washer is a box with **5 light-up arcade buttons**, one per person in the house.
3. Start your load and press your button; it lights up. Press it again to un-claim. Several people can claim the same load.
4. When the washer finishes, **only the people whose buttons are lit get notified**, each through their own notification script (phone notification, an Alexa announcement in their room, a light that flashes a color, or any mix).
5. **Forgot to start the washer?** If you press your button and the washer doesn't start within about 5 minutes, you get a reminder. About 5 minutes after that, your claim clears.
6. No button pressed means no notification.

## Hardware

| Part | Notes |
|---|---|
| Unexpected Maker FeatherS2 (ESP32-S2) | runs ESPHome |
| 5× 30 mm 5 V LED arcade buttons with built-in microswitch | EG Starts style |
| ULN2803 Darlington array | drives the 5 V button LEDs from the 3.3 V GPIO |
| Power-monitoring smart plug | on the washer, e.g. a Shelly Plug |
| 3D-printed enclosure | designed in SimpCAD X |

Wiring diagram and pin map: *coming soon*.

## Home Assistant setup

Everything on the HA side is one package: [`homeassistant/packages/washer_buttons.yaml`](homeassistant/packages/washer_buttons.yaml).

1. Put a power-monitoring smart plug on the washer and name its power entity `sensor.washer_power` (or edit the package to match yours).
2. Enable packages in `configuration.yaml` if you haven't already:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
3. Copy `washer_buttons.yaml` into `config/packages/`.
4. Edit the five `washer_notify_person_N` scripts at the bottom: point them at your phones' `notify.mobile_app_*` services, your Alexa announce entities, or a light. They're examples of the different styles: phone only, a light that flashes a color, phone plus Alexa, and so on.
5. Rename `person_1` to `person_5` to suit your household if you like. The automations find every `input_boolean.washer_claim_*` on their own and call the `script.washer_notify_*` with the same suffix, so just keep each helper and its script's suffix matched. The trigger list in **Washer forgot to start** and the ESPHome config need the new names too.
6. Restart Home Assistant (packages aren't reloaded by the YAML reload buttons).

Tune the "running" detection from a History graph of a real load: the package treats more than 5 W for 1 minute as started, and under 5 W for 5 minutes as done. The 5-minute delay rides out the pauses many washers take mid-cycle.

**Alexa tip:** Alexa bleeps swear words in announcements, but an apostrophe in the middle of the word (`shi't`) gets it spoken normally. Use responsibly. 😄

## Repo layout

```
homeassistant/packages/   HA package: washer sensor, claim helpers, automations, notify scripts
esphome/                  ESPHome config for the button box (coming soon; secrets via !secret)
enclosure/                STL files for the box (coming soon)
```

## License

MIT
