## Use as Bluetooth proxy

Users have reported that this project can be used along with a Bluetooth proxy on the same board. Add the following lines to your yaml:
substitutions:
```
bluetooth_proxy:
  active: true           
  cache_services: true   
  connection_slots: 2    # reduced to save memory
```