# Borrowed Weather

How much does tomorrow’s weather flatter a forecast? A reproducible audit of hourly rentals in Washington, DC.

[Open Borrowed Weather](https://winterlabs.srv1165436.hstgr.cloud/borrowed-weather/) · [Watch the 92-second film](https://winterlabs.srv1165436.hstgr.cloud/borrowed-weather/watch.html) · [Read the project notes](projects/borrowed-weather/README.md)

[![Borrowed Weather film poster](projects/borrowed-weather/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/borrowed-weather/watch.html)

Built for [CSAI RESEARCH · WINTER 26](https://csai-research-winter-26.devpost.com/). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/borrowed-weather/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/borrowed-weather/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py borrowed-weather
```

To test the hosted app and film playback, run `python test/flows.py borrowed-weather --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/borrowed-weather/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/dc8cd0cb1a2cd9a7dda6793947e6dfe804b2ee85/projects/borrowed-weather/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/dc8cd0cb1a2cd9a7dda6793947e6dfe804b2ee85/motion/borrowed-weather) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/borrowed-weather.mp4) or read the [captions](projects/borrowed-weather/captions.vtt). The film’s SHA-256 digest is `a97ee470932fd899c624e1a2695d60b000e61c0339b01101c3475bdb415833e8`.
