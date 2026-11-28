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

## Repo layout (planned)

```
esphome/            ESPHome config for the button box (secrets via !secret)
homeassistant/      helpers, automations and per-person notify scripts
enclosure/          STL files for the box
```

## License

MIT
