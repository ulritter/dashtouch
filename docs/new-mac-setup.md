# Setting up Dashboard Touch on a new Mac

Short version: clone the repo on the new Mac and run `./setup`. Setup
**re-pairs the device to that Mac**, so read "What carries over" below first.

## Steps

1. Install the prerequisites:

   ```sh
   xcode-select --install     # gives you python3 and git
   brew install arduino-cli
   ```

2. Get the code and run setup:

   ```sh
   git clone https://github.com/anildash/dashtouch
   cd dashtouch
   ./setup
   ```

   The script creates the `.venv`, installs the ESP32 toolchain (about
   2 minutes, one time) and generates a new pairing key. It stores that key and
   your password in the new Mac's Keychain, then flashes the board.

3. Plug in the device. When macOS opens the Keyboard Setup Assistant, click
   **Quit**.

4. Optionally keep the helper running in the background:

   ```sh
   .venv/bin/dashtouch install-agent
   ```

5. Check that everything is green:

   ```sh
   .venv/bin/dashtouch doctor
   ```

If you have other USB serial devices plugged in, add
`--port /dev/cu.usbmodemXXXX` to `./setup`, and to `run` / `install-agent`.
See the README for details.

## What carries over and what doesn't

| Item        | On the new Mac                                                              |
| ----------- | --------------------------------------------------------------------------- |
| Fingerprints | Stay on the sensor. Reflashing doesn't erase them, so no re-enrolling.      |
| Password     | Lives in each Mac's Keychain. You enter it again during setup.              |
| Pairing key  | Generated per Mac and flashed into the device. A new Mac means a new key.   |

Because the key is flashed into the device, one device works with one Mac at a
time. After you set up the new Mac, the old Mac reports a pairing mismatch
until you run `.venv/bin/dashtouch pairing` there and reflash. See
[troubleshooting.md](troubleshooting.md) for that symptom.

Whether the pairing key can be exported from one Keychain to another to let a
single device serve two Macs has not been tested.
