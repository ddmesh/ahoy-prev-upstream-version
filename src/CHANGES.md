Changelog 

## 0.8.157 - 2026-11-29
* **major changes: new SunSpec / Modbus TCP module (e.g. Victron Cerbo GX), add API Streaming for fewer out of memory issues and reboots on ESP8266, more stable web UI**
* added SunSpec read-only Modbus TCP server (e.g. Victron Cerbo GX), optional with `ENABLE_SUNSPEC`, see `manual/sunspec.md`
* added SunSpec test client `tools/sunspec_read.py` and host test `tools/sunspec_host`
* web UI: menu is defined centrally and stays complete if an API request fails
* web UI: settings of modules that are not built in are hidden and no longer overwritten on save
* web: refuse API requests on low heap instead of rebooting, limit POST body size
* fix out of memory: new build flag `ENABLE_API_STREAMING`, API answers are sent in parts with one reused 1 kB buffer instead of one 6 kB block (enabled for `esp8266-display`)
* web: new build flag `INLINE_WEB_ASSETS` (one connection per page, enabled for ESP8266)
* web: web-serial buffer is freed, new build flag `ENABLE_WEBSERIAL`
* web: setup wizard no longer shown or stays active although WiFi is configured / connected
* web: fixed "NaN" errors on history page without data, "IP unset" on system page in AP mode
* show repository, branch, commit hash and build time of the firmware (web UI, API, display)
* fixed out of bounds write in `getGridProfile()`
* fixed syslog: buffer overrun on last chunk, empty packets, ESP32 build
* build: `app.cpp` and `main.cpp` are no longer recompiled on every build

