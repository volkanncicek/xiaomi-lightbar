# Backlog

## Next

- [ ] **Point the README to juancase's component, then decide on archiving.** [`juancase/esphome-xiaomi-lightbar-nrf24`](https://github.com/juancase/esphome-xiaomi-lightbar-nrf24) does what this component does and also follows the original remote, relays it, calibrates, sends relative steps and runs on ESP8266 and ESP-IDF; the homelab lamp has used it since 2026-11-28. What only this repo has is the standalone C++ driver and a CI compile. The features it has are not rebuilt here. This does not wait for the item below. Next action: add a pointer at the top of the README with a YAML migration example, since the two configs are not compatible (`spi:` and an `xiaomi_lightbar:` hub there, pins under the light here), say there that the `pair` button has not been tried on a bar if that is still so, then decide whether the repo is archived; the recommendation is to archive it.

## Later

- [ ] **Try the `pair` button on a real bar, then release 0.2.0.** It compiles and sends the documented reset command, but no bar has been paired with it: the house lamp runs juancase's component. Optional, and dropped if the repo is archived first. Next action: flash `example/lightbar.yaml`, power-cycle the bar, press Pair, check that the bar blinks and then takes the brightness Home Assistant shows; afterwards flash the lamp's own firmware and pair the bar back to the remote's serial. Then bump the version, date the CHANGELOG section and tag. **Trigger:** the homelab's plain nRF24L01+ test, when the ESP32 is on the desk anyway.
