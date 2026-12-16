## Change log
2021-04
* First implementation.

2021-11
* Added information about dynamic configuration options
* Added button support.

2023-05
* Added support for PCF8574 I2C port expander (multiple)

2023-11
* @chrisburrows Added support for compile time defaults for setting DELAY, EXTERNAL, INVERTS and HA discovery

2026-07 - Changed to PowerManager
* Added support for the AW9523(B) 16-port I2C expander (expander type selector replaces the PCF8574 checkbox; legacy configs migrate automatically)
* Maximum number of relays raised from 8 to 16
* Added segment coupling: a relay can follow a segment's on/off state (incl. "any segment" master mode) to cut power to individual LED sections
* Added relay names (settings page or `POWERMANAGER_NAMES`), used in the segment "Power relays" menu, Info page and HA discovery
* Split `delay-s` into per-relay `delay-on-s` and `delay-off-s` (legacy configs migrate to both)
* Added anti-flash power-on: black frames around energising a coupled port (`black-pre-ms`/`black-post-ms`)
* Added `stabilize-s` PSU stabilization for any-segment master relays: sections wait after the main supply powers on
* Relay 0 is now the dedicated Master AC relay slot (enable checkbox on the settings page; the any-segment role is reserved for it)
* Added optional main power sync: main power follows the Master AC relay (off when everything is off, restored by switching a segment on)
* Presets can carry relay links (`PowerManager` block with optional `"save":false` for RAM-only application)
* Renamed from Multi Relay to **Power Manager** and split off as a standalone external usermod; configuration from a previous multi_relay installation migrates automatically (original multi_relay by @blazoncek remains part of WLED)

2026-07 - v1.1.0
* The segment-card "Power relays" menu now ships inside the usermod: it is served by the device at `/um.js` and injected into the main web UI at runtime (`addUIInjectCode()`, UI-injection mechanism designed by @blazoncek and proposed for WLED mainline in [wled/WLED#5741](https://github.com/wled/WLED/pull/5741))
* The WLED tree patch shrank accordingly: instead of the PowerManager-specific menu code, only the small usermod-agnostic injection hook is applied (4 core files, insertions only; unnecessary once WLED merges the mechanism upstream)
* Updated `ui-patch/` tooling and documentation for the new hook

2026-07 - v1.1.1
* Hardened the injection hook after review feedback on [wled/WLED#5741](https://github.com/wled/WLED/pull/5741): injected usermod JS now runs inside a try/catch shield (`umInjectSafe()` - a throwing usermod script can no longer abort the UI's state rendering or trigger its retry loop), and the first render after script load reuses the already-fetched state instead of refetching `/json/si`
* Usermod code unchanged - only the `ui-patch/` tooling and documentation

2026-07 - v1.1.2
* Fixed: with "Take over all relays" enabled, a relay unlinked from a segment via the segment-card menu (or the JSON API) stayed frozen in its last state - it is now switched off immediately on unlink, matching the segment-deleted behavior. Without take-over the behavior is unchanged (relays without a role are not touched). Verified on hardware.

2026-09 - v1.2.0
* Added power sensing: per-relay fuse sense and main supply rail sense on spare AW9523 input ports (`fuse-pin`, `main-sense-pin`, polarity per group), shown as green/red/grey status dots on the Info page and in the segment "Power relays" menu; see *Power sensing*
* Fixed: a segment switched on (or a boot with the supply already present) could show a brief flash before the anti-flash blackout started - the blackout now begins with the very first frame
* Fixed: an unusable I2C bus no longer rewrites the configuration; the expander type and relay ports survive and the expander simply stays inert until I2C is back
* Settings page: new *Power sensing* section with plain-language polarity dropdowns; the Master AC relay shows no fuse sense pin; main-power-sync explainer reworded

2026-09 - v1.2.1
* Reference build target is now the stable WLED 0.16 branch instead of the 17.0-dev nightlies (the usermod itself is unchanged and compiles on both)
* Releases now attach a ready-to-flash Dig-Next-2 ZIP: factory + OTA images, a batch file with a bundled flasher (espflash, MIT/Apache-2.0) and an esptool variant, plus a NOTICE listing the bundled components and licenses

2026-09 - v1.3.0
* Added staggered bring-up (`stagger` / `stagger-ms`, default on, 25 ms): outputs switch on one at a time, at least the configured spacing apart, so the power supply sees one inrush at a time instead of all sections at once; integrated with the existing power-on sequence (delays, minimum off-time, PSU stabilization, anti-flash blackout)
* Power-on with the anti-flash blackout disabled now goes through the same sequence as with it enabled (no black frames, but the segment's fade is restarted the moment its output is powered, so the full fade is visible)
* Fuse sensing: an inrush settle window (one second after any output switches on) during which indicator-type fuse inputs hold their last state and no fuse fault is reported - the inrush of the last output of a staggered bring-up can briefly light its blown-fuse indicator

2026-12 - v1.3.1
* Fixed: the build failed on current WLED main (17.0-dev) with `'briOld' was not declared in this scope`: the Pixel Bus LED driver ([wled/WLED#5704](https://github.com/wled/WLED/pull/5704)) renamed WLED's global brightness transition variables
* Fixed: on WLED main since the segment transition rework ([wled/WLED#5729](https://github.com/wled/WLED/pull/5729)) the fade-up after a coupled output powered on was lost without any error: the LEDs snapped on at full brightness, or showed only the tail of the fade that had started at the click. The restart now uses main's own segment power-on transition. Behavior on WLED 0.16 is unchanged

---
_This page is generated from the usermod's in-tree readme (`usermods/PowerManager/readme.md`) by `sync_wiki.py` - edit there, not here._
