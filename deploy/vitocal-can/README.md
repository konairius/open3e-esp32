# vitocal-can

Desired configuration of one gateway: a Waveshare ESP32-S3-RS485-CAN running
unmodified open3e-esp32 on a Vitocal 250-A with a Vitocharge VX3 on the same
bus (socket A: Klemme 1 = CAN L, Klemme 3 = CAN H, no GND/shield, jumper
H1 = NC).

Site values are not kept here: Wi-Fi, device hostname, MQTT broker host and
MQTT password are set on the device and live in NVS. `<device>` below stands
for the gateway's address.

## Files

- `settings.json`: apply with `PUT http://<device>/api/settings`. Keys that
  are absent keep their stored value, so the broker host and the password
  stay as provisioned.
- `points.json`: apply with `PUT http://<device>/api/points`. 120 UDS
  datapoints (30 s, fixed topics), including the 29 One Base ZigBee slots on
  0x6c3 (topics `onebase_<DID:04d>_<didName>`), and 7 E380 frames (10 s).
  Compact JSON with default fields omitted: the API takes request bodies of
  at most 16384 bytes (`MAX_BODY`).

## One Base ZigBee slots (ECU 0x6c3)

The 29 slots need a firmware with PR #20 (codec trees in PSRAM, first in
0.2.0+2d9002b). Without it a compiled codec stays in internal RAM for each
polled point (allocations < 16 KiB are internal,
`CONFIG_SPIRAM_MALLOC_ALWAYSINTERNAL`), one slot costs ~8 KB, and 29 slots
exhausted internal RAM (`internalMin` 16 B, crash in task `wifi`). Do not
load this `points.json` on an older firmware.

Measured internal heap (`/api/sysinfo`, free / min in bytes):

| Loaded | free | min |
|---|---|---|
| 0 points | 161,923 | |
| 46 Vitocal | 115,163 | 73,040 |
| + 29 VX3 | 114,067 | 49,228 |
| + 16 VCMU + 7 E380 | 108,315 | 40,064 |
| + 1 ZigBee slot | 100,295 | 39,828 |

## Firmware update

1. `POST /api/ota` with `open3e-gateway.bin`.
2. Wait for `pendingVerify: false` in `/api/status` (60 s).
3. `POST /api/storage` with `storage.bin`. This wipes `points.json`, so apply
   `points.json` again afterwards.

Only one UDS client may poll the bus: do not load `points.json` while another
open3e instance is running on it.
