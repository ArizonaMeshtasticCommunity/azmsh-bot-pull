# Sharing Your Position with the Mesh
Position broadcast is optional — only enable it if sharing your node's location benefits you or others. To appear on the map (in the app and our web tools), you can enable it even without GPS using a fixed position or your phone's location.

## Enable It on the Primary Channel
- **Position Enabled:** ON  
- **Precise Location:** OFF  
- **Position Accuracy Slider:** Your preference — trims bits off your coordinates, turning your location into a grid square rather than an exact point.

## Position Broadcast Intervals & Settings
**Device Configuration > Position**
- **Broadcast Interval:** *Max time between position broadcasts. Set as high as works for you — `43200` (12+ hours) for stationary nodes, `3600` (1+ hours) for mobile. Use Smart Broadcast for updates while moving.*
- **Smart Broadcast:** *Enable on mobile nodes to broadcast more often when moving; leave OFF on stationary nodes.*
- **Smart Broadcast Min Distance:** **`100m`** — *distance moved from the last broadcast to trigger a smart broadcast.*
- **Smart Broadcast Min Interval:** **`300` (5 min)** — *how often to broadcast after moving past the minimum distance.*
- **Fixed Position:** *Enable on stationary nodes broadcasting a hard-set coordinate (e.g., no GPS module).*
- **GPS Mode:** *Enable if using GPS; set to `NOT_PRESENT` (or disabled) if there is no GPS module or you use Fixed Position.*
- **Update Interval:** *How often the node polls GPS. With Smart Broadcast **enabled**, match **Smart Broadcast Min Interval**; with Smart Broadcast **disabled**, match **Broadcast Interval**. No reason to check GPS more often than you send it, or send position more often than you check GPS.*
