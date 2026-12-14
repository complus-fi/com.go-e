# CLAUDE.md

Homey app for go-e chargers (Home+, Gemini, CORE, PRO) over the V2 API. Chargers connect either on
the local network (found by mDNS) or through the go-e Cloud API; both use API V2, the Cloud only
changes the base URL and adds a Bearer token. Runtime code is in `drivers/` and `lib/`; shared
pairing and device logic is in `drivers/evcharger-driver.js` and `drivers/evcharger-device.js`, and
driver-specific manifests and settings in each driver folder.

- Keep `MAPPINGS.md` synchronized whenever mapping/capability behavior in `lib/mappings.js`,
  `lib/go-eCharger-API-v2.js`, or `drivers/evcharger-device.js` changes.
- Custom capability prefix: `goe_`.
