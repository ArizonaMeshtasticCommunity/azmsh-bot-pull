# MQTT Settings
If you'd like to contribute the data your node hears to the above tools, you can turn one or more of your nodes into an MQTT uplink. This should only be done for nodes connected to WiFi (like a home node) or ones with a client connected all the time (like your pocket node — you'll also need to enable **Client Proxy**). If a node rarely has a client connected and does not have internet access, setting up MQTT will have no effect. MQTT also does not help or hurt your ability to connect to the mesh.

## Module Configuration > MQTT
- **MQTT Enabled:** ON  
- **Server:** {{MQTT_SERVER}}  
- **Username:** {{MQTT_USER}}  
- **Password:** {{MQTT_PASS}}

## Root Topic
Choose the topic that matches your area. The city or area name should start with a capital letter. If you're near a bigger city, it is usually better to use that city's name to keep the data organized.
```
msh/US/AZ/Tucson
msh/US/AZ/Flagstaff
msh/US/AZ/Phoenix
msh/US/AZ/{YourCityOrArea}
```

## Client Proxy
If your node is connected over Bluetooth or USB and does not have direct internet access, enable this setting (otherwise leave it off):
- **MQTT Client Proxy:** ON

## Map Reporting
You can optionally uplink extra data directly to the MQTT broker. Map Reports include some NodeInfo and Position data along with firmware version, LoRa region, and modem preset. This populates a few extra fields on MeshView and other tools, but is not necessary for your node to appear on the map (you just need position enabled for that).
- **Map Reporting:** ON  
- **Consent to Share Data:** I Agree  
- **Position Accuracy:** Your preference  
- **Map Publish Interval:** `43200` (12 hours)
