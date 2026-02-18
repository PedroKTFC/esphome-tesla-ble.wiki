Hello.   Our home has two tesla's, each with their own ESP32 device.   This is what is working for me in the main yaml file:  It seems that the root level yaml will override substitutions defined in a child yaml, so just define `ble_mac_address`, 
`tesla_vin`,`ota_password`,`wifi_hotspot_password` with dummy data.

Car 1:
```
substitutions:
  # Jinny
  device_name: tesla-ble-852ef8
  friendly_name: Tesla BLE - Jinny
  device_description: Interact with Tesla vehicles over BLE using ESPHome and Home Assistant
  ble_mac_address: !secret ble_mac_address_jinny
  tesla_vin: !secret tesla_vin_jinny
  charging_amps_max: "32"
  board: "node32s"
  variant: "esp32"
  flash_size: "4MB"
```

Car 2:
```
substitutions:
  # Louie
  device_name: tesla-ble-68d2a4
  friendly_name: Tesla BLE - Louie
  device_description: Interact with Tesla vehicles over BLE using ESPHome and Home Assistant
  ble_mac_address: !secret ble_mac_address_louie
  tesla_vin: !secret tesla_vin_louie
  charging_amps_max: "32"
  board: "node32s"
  variant: "esp32"
  flash_size: "4MB"
```

secrets.yaml:
```
api_encryption_key: "blah="
ble_mac_address: "11:22" # vehicle BLE MAC address
tesla_vin: "blah" # vehicle VIN
```