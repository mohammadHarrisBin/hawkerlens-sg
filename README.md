# HawkerLens SG

![HawkerLens SG banner](docs/banner.png)

Live: https://mohammadharrisbin.github.io/hawkerlens-sg/

Snap your hawker lunch and know your lunch. Hawker-food nutrition with Singlish soul.

Built for **Build With AI: Basics** on Devpost, using the Learn Skill Pack flow: scope, PRD, spec, build. Planning docs are in `devpost/`.

## What it does

- Snap or upload a dish photo. The photo stays on your device.
- 12 real Singapore hawker dishes with kcal, macros and allergens.
- Shows a healthier swap for each dish and the kcal it saves.
- Spice level, EN / 简体 toggle and search filter.
- Remembers your last dish and language in localStorage.
- Works offline. No install and no API keys.

## Screenshots

![Dish grid](docs/screenshots/01-home.jpg)

![Laksa result card](docs/screenshots/02-dish.jpg)

## Try it

- Live: https://mohammadharrisbin.github.io/hawkerlens-sg/
- Local: open `index.html`, or run `python3 -m http.server` in this folder.

## Dish data

Estimates come from HPB averages. This is not medical advice. See `data/dishes.json`.

## Stack

Vanilla JavaScript, HTML and CSS. No build step. Hosted on GitHub Pages.

## License

MIT
