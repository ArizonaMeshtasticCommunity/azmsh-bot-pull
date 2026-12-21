# Helpful Diagnostics Toggle
Inside **LoRa Settings**, do the following:
- Toggle **`OK to MQTT`** → **ON**

This tells the rest of the mesh that your node's public packets can be published to the AZMSH MQTT broker, allowing your node and packets to show up on our diagnostics tools (see below). If you leave this disabled, you probably won't see your node show up in `#messages`, `#traceroutes`, or `#node-discovery`.
