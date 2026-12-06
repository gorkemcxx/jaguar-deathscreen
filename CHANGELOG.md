# Changelog

## 1.0.0 — 2026-12-06
First release.

**Death experience**
- Grey-to-colour fade, post-FX, heartbeat-synced vignette and blood, cinematic camera (`orbit`, `topdown`, `drift`).
- Synthesised audio: muffled shock hum (or a classic ear ringing), four heartbeat voices, breathing, world-audio muffle.

**Interface**
- Ten themes on one shared, tested layout: `aura`, `vital`, `obsidian`, `glacier`, `blackout`, `phantom`, `inferno`,
  `synth`, `tactical`, `ward`, all built around a translucent anatomy render.
- Injury map with 17 zones, cause-of-death report with renders for 72 firearms, killer name / ID, distance,
  headshot tag, location and a hit timeline.
- 11 languages: en, tr, de, fr, es, it, pt, nl, pl, cs, ru.

**In-game editor (`/deathscreeneditor`)**
- Live scaled preview with six sample deaths; Theme, Style, Elements and Sound tabs.
- Six colours, headline font / letters / size, corner radius, glass blur, background dim, body opacity,
  every screen block and information field, death sounds with a Listen button.
- Saved to `data/settings.json`, applied to every player instantly and validated server-side.

**Gameplay**
- Server-validated respawn lock, hold-to-confirm, bleed-out, hospital fee and inventory wipe.
- EMS call with cooldown, on-duty counter and distress message; 10+ dispatch systems with a built-in fallback.
- AI medic with guaranteed arrival, ETA and bone-aligned CPR.
- Medic diagnosis card (`K`, `/diagnose`, ox_target).

**Integration**
- ESX, QBCore, Qbox and standalone; presets for 11 ambulance scripts and a wasabi_ambulance v1 bridge.
- HUD hiding with presets for 10 HUD scripts; notifications, inventories, exports, events and hooks.
- Staff `/deathlog` panel and Discord webhook with screenshot.
- Version check on start-up (`Config.VersionCheck`).
