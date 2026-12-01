# SDS150 Community Remote

Control your Uniden SDS150 scanner from your browser over Bluetooth. Free and open source, from Boy and a Scanner.

Live version: https://www.boyandascanner.com/remote/

## What it does

- Live display mirror: see exactly what the radio screen shows, in your browser.
- Full keypad: SYSTEM, DEPT, CHANNEL, MENU, REPLAY, ZIP, AVOID, numbers, and the function keys, just like the real radio.
- Volume and squelch sliders that drive the radio.
- Waterfall: a live spectrum view from the real decoded audio.
- Recording: capture what you hear as a WAV file, right in the browser.
- Demo mode: try the whole app without a radio.

## Requirements

- Chrome or Edge on Windows, Mac, or Android. Web Bluetooth is required.
- Does NOT work on iPhone. Apple blocks Web Bluetooth in every iOS browser.

## How to connect

First, on the radio: Bluetooth settings, then Reset Pairings, then Pairing in the radio menu. Then in the app: click Connect, select the SDS150, and click Allow on the Windows prompt.

## Honest limits

- Backlight control is not mapped yet. The U/AWARE app has no backlight button, so the code for it was never captured.
- Recording is app-local. Nothing is uploaded anywhere.
- The app is a single HTML file. Open index.html in Chrome or Edge, or use the live version above.

## How it works

The radio talks Bluetooth Low Energy. The app decodes the display stream and the Opus audio stream in the browser, and sends key presses back over the same connection. Key codes were proven from a real PacketLogger capture of the official U/AWARE app.

## License

GNU Affero General Public License v3. See LICENSE.

Built by Boy and a Scanner. https://www.boyandascanner.com/
