<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/comfort-hub/branding/main/assets/dark_logo.png">
    <img alt="comfort hub" src="https://raw.githubusercontent.com/comfort-hub/branding/main/assets/logo.png" width="320">
  </picture>
</p>

# comfort hub

Local and cloud control of **De'Longhi "My Comfort Hub"** heaters for Python and Home Assistant — a community project.

De'Longhi's connected heaters are managed through the *My Comfort Hub* app. `comfort-hub` wraps that same API so you can drive your heaters from Python and bring them into Home Assistant as first-class `climate` devices — target temperature, presets, timers, and energy, all without the app.

## Repositories

| Repo | What it is |
|---|---|
| **[delonghi-comfort](https://github.com/comfort-hub/delonghi-comfort)** | Async Python client for the De'Longhi My Comfort Hub API. `pip install delonghi-comfort` |
| **[delonghi-comfort-ha](https://github.com/comfort-hub/delonghi-comfort-ha)** | Home Assistant integration — `climate` entity, presets, timer, and sensors. Install via HACS. |
| **[branding](https://github.com/comfort-hub/branding)** | Logo, icon, colours, and Home Assistant brand assets. |

## About

`comfort-hub` is an independent, community-built project. It is **not affiliated with, authorised, or endorsed by De'Longhi** — "De'Longhi" and "My Comfort Hub" are trademarks of their respective owners, used here only to describe compatibility.

De'Longhi does not publish this API, so the longevity of these projects is unknown and they may break with future firmware or app changes. Contributions and device reports are very welcome — see each repo's issues.

Released under the **GPL-3.0** licence (branding assets under CC0-1.0).
