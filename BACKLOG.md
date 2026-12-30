# Backlog

## Next

- [ ] **Decide whether to archive the repo.** The README points to [`juancase/esphome-xiaomi-lightbar-nrf24`](https://github.com/juancase/esphome-xiaomi-lightbar-nrf24), which does what this component does and more; the homelab lamp has used it since 2026-11-28. What only this repo has is the standalone C++ driver and a CI compile. The recommendation is to archive it, which can be undone. Next action: the owner decides.

## Later

- [ ] **Try the `pair` button on a real bar, then release 0.2.0.** It compiles and sends the documented reset command, but no bar has been paired with it: the house lamp runs juancase's component. Optional, and dropped if the repo is archived first. Next action: flash `example/lightbar.yaml`, power-cycle the bar, press Pair, check that the bar blinks and then takes the brightness Home Assistant shows; afterwards flash the lamp's own firmware and pair the bar back to the remote's serial. Then bump the version, date the CHANGELOG section and tag. **Trigger:** the homelab's plain nRF24L01+ test, when the ESP32 is on the desk anyway.
