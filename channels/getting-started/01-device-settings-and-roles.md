# Device Settings
Within the greater Phoenix & Tucson metro areas, the Arizona Meshtastic Community does **not** use the standard Meshtastic defaults of Long-Fast / Slot 20 (the default preset on new devices and firmware). If you are **outside** the Phoenix & Tucson metro areas, most rural areas still use the Meshtastic defaults, so you'll likely want to stick with those.

## Recommended Settings for Phoenix & Tucson Metro Areas
- **Region:** US  
- **Preset:** {{METRO_PRESET}}  
- **Frequency Slot:** {{METRO_FREQ_SLOT}}  
- **Okay to MQTT:** Checked On (allows your node to send basic diagnostic info that helps the community understand network behavior and troubleshoot when needed)

## Recommended Settings for Outside of Phoenix & Tucson
- **Region:** US  
- **Preset:** Long-Fast  
- **Frequency Slot:** 20  
- **Okay to MQTT:** Checked On (allows your node to send basic diagnostic info that helps the community understand network behavior and troubleshoot when needed)

Using these settings ensures your node works smoothly with the rest of the Arizona networks. If you need assistance setting up your device, please visit <#1390259006949560393> for step-by-step guides or reach out to a member of the community.
