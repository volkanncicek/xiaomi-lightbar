# xiaomi-lightbar

An ESPHome light component and a standalone C++ driver for the Xiaomi MJGJD01YL monitor light bar, over an nRF24 radio. `README.md` is the user documentation, `CONTRIBUTING.md` has the checks, `BACKLOG.md` the open work; read the backlog before proposing any.

## What breaks quietly

The bar never answers, so a wrong command compiles, sends and looks fine.

1. **The step byte is signed, and its sign sets the direction, not the command.** `DIMMER` and `WARMER` take negative steps; the command table is in [lamperez's protocol notes](https://github.com/lamperez/xiaomi-lightbar-nrf24#command-codes).
2. **Nothing is sent at boot.** The first `write_state()` only adopts the restored state; on/off is a blind toggle, so sending there would flip a lamp the reboot should not touch.
3. **`xiaomi_lightbar.h` and `xiaomi_lightbar.cpp` never include an ESPHome header.** They are the standalone driver.
4. **The radio is written from `loop()`, not from `write_state()`.** One command blocks for its whole burst, so sending per state change would stall the main loop during a slider drag. Pairing is the one exception, a single button press.
