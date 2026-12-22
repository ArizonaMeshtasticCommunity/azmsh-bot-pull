# Other Recommended Settings and Intervals
These settings are optional ("as needed"). AZMSH doesn't need position or telemetry from most personal nodes — only enable modules that benefit you or others. Use shorter intervals if you need the data yourself; otherwise broadcast once or twice a day.

## Device & Hop Count
* **Node Info Broadcast Seconds (Settings > Device):** **`43200` (12 hours)** *(0 = 3-hour default)*
* **Hop Count — Mobile (Settings > LoRa):** **5-7** is what most people use. Higher values travel farther — 3 hops may not reach your entire local area.
* **Hop Count — Stationary (Settings > LoRa):** **Set as high as needed.** If this node won't send messages that need to travel far (like a rooftop relay for nearby nodes), hop count doesn't matter — the sending node sets it, so a pocket node at 7 still travels 7 hops through a roof node at 3. If you do send from it, set 5-7 or as high as needed.

## Telemetry (Module Configuration > Telemetry) *(As Needed)*
* **Broadcast Device Metrics:** **ON** *(enables/disables telemetry)*
* **Device Metrics Update Interval:** **`21600` (6 hours)** — *battery %/voltage, channel util %, air TX %.*
* **Environment Metrics Update Interval:** **`21600` (6 hours)** — *only if you have an environmental sensor; otherwise leave off.*
* **Power Metrics Update Interval:** **`21600` (6 hours)** — *only for standalone power sensors like INA2xx (standard battery % and voltage are in device metrics).*

## Neighbor Info (Module Configuration > Neighbor Info) *(As Needed)*
* **Neighbor Info:** **`43200` (12 hours)** — *reports nodes heard directly. More useful for stationary nodes than mobile. Also enable **Transmit over LoRa** if not an MQTT uplink.*
