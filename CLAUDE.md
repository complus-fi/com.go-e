# CLAUDE.md

Homey app for go-e chargers (Home+, Gemini, CORE, PRO) over the V2 API. Chargers connect either on
the local network (found by mDNS) or through the go-e Cloud API; both use API V2, the Cloud only
changes the base URL and adds a Bearer token. Runtime code is in `drivers/` and `lib/`; shared
pairing and device logic is in `drivers/evcharger-driver.js` and `drivers/evcharger-device.js`, and
driver-specific manifests and settings in each driver folder.

## Non-negotiables

- Never edit `app.json` — it is generated. Edit `.homeycompose/**` or `drivers/*/*.compose.json`.
- Keep `MAPPINGS.md` synchronized whenever mapping/capability behavior in `lib/mappings.js`,
  `lib/go-eCharger-API-v2.js`, or `drivers/evcharger-device.js` changes.
- Charger polling is the source of truth for charger state (the go-e app or another controller may
  change settings). Don't cache local state as authoritative; let the next poll reconcile.
- Prefix custom capabilities with `goe_`.
