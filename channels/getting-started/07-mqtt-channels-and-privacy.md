## MQTT Channel Settings
After configuring MQTT above, enable **Uplink** in the channel settings for each public channel you want to report (Primary, azmsh, weather, traffic, etc.):
- **Uplink:** ON  
- **Downlink:** OFF  

Downlink should remain off to prevent unnecessary traffic on the mesh. If you accidentally enable uplink for a private channel, your data remains unreadable because no one else has your private key to decrypt your packets.

## What MQTT Does (and Doesn't Do)
MQTT helps the community understand how the Meshtastic network is behaving across Arizona by sending **basic diagnostic and status information** from your node to our dashboards. This allows us to spot coverage issues, detect outages, and improve the overall network.
- It is used **only** for troubleshooting and network diagnostics.  
- It does **not** process personal data, private messages, or anything identifying about you.  
- It simply gives us a clearer picture of how the statewide mesh is performing.

Enabling MQTT uplink is optional, but it helps support the Arizona Meshtastic network.
