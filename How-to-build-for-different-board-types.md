## How to build for different board types

### Recommended approach

For an example ESPHome dashboard, see [`tesla-ble.example.yml`](https://github.com/PedroKTFC/esphome-tesla-ble/blob/newteslalib/tesla-ble.example.yml). Please always start from this. I strongly recommend building this using the ESPHome Device Builder add-on in Home Assistant as this makes building and re-building (eg for updates) much easier.

### Board types

Various board types have been shown to work with this project. Always start from [`tesla-ble.example.yml`](https://github.com/PedroKTFC/esphome-tesla-ble/blob/newteslalib/tesla-ble.example.yml). Some boards require additional/changed yaml as explained below.

#### Standard ESP32 device

The [`tesla-ble.example.yml`](https://github.com/PedroKTFC/esphome-tesla-ble/blob/newteslalib/tesla-ble.example.yml) file is setup to be used with a standard ESP32 device.

#### M5Stack Nano C6

If you want to use a [M5Stack Nano C6](https://docs.m5stack.com/en/core/M5NanoC6), then replace the lines:
  ```
  #board: "esp32dev"
  #variant: "ESP32"
  ```
  with
  ```
  board: "esp32-c6-devkitm-1"
  variant: "esp32c6"
  flash_size: "8MB"
  ```
Optionally, by adding the code below, a RBG LED can be installed which can can be used in your automations (e.g. to visually represent the loading status):
  ```
  light:
    - platform: esp32_rmt_led_strip
      channel_colors: GRB
      pin: GPIO20
      num_leds: 4
      chipset: ws2812
      name: "RGB LED"
      entity_category: diagnostic
      power_supply: rgbpwr
  power_supply:
    - id: 'rgbpwr'
      enable_on_boot: true
      pin: GPIO19
      enable_time: 10ms
      keep_on_time: 10ms
  ```
#### ESP32 C3 Super Mini

If you want to use a [ESP32 C3 Super Mini](https://www.espboards.dev/esp32/esp32-c3-super-mini/), then replace the lines:
  ```
  #board: "esp32dev"
  #variant: "ESP32"
  ```
  with
  ```
  board: "esp32-c3-devkitm-1"
  variant: "ESP32C3"
  ```
Add the following under wifi:
  ```
  output_power: 8.5dB # Required by some C3 boards with self-interference
  # Enhanced reconnect behavior
  reboot_timeout: 15min  # Reboot if no connection after 15 minutes
  power_save_mode: none  # Better reliability over power saving
  ```
You can configure the LED and buttons to perform actions as required. This is an example with a button used to open the charge flap and another to reboot the device.
  ```
light:
  - platform: status_led
    name: "Status LED"
    id: esp_status_led
    icon: "mdi:alarm-light"
    pin:
      number: GPIO8
      inverted: true
      ignore_strapping_warning: true 
    restore_mode: ALWAYS_OFF

# Define the button on GPIO10
binary_sensor:
  - platform: gpio
    pin:
      number: GPIO10
      mode: INPUT
      inverted: true      # Button will be active LOW (pressed when the pin is low)
    name: "MENU"
    icon: "mdi:radiobox-blank"
    on_press:
      - light.toggle: esp_status_led  # Toggle the internal LED when the button is pressed
    on_double_click:
      - logger.log: "Double-click detected on MENU button! Rebooting..."
      - delay: 500ms
      - button.press: reboot_device
# Define the button on GPIO0
  - platform: gpio
    pin:
      number: GPIO0
      mode: INPUT
      inverted: true      # Button will be active LOW (pressed when the pin is low)
    name: "ENTER"
    icon: "mdi:car-door-lock-open"
    on_press:
      - light.toggle: esp_status_led  # Toggle the internal LED when the button is pressed
# Define the button on GPIO1
  - platform: gpio
    pin:
      number: GPIO1
      mode: INPUT
      inverted: true      # Button will be active LOW (pressed when the pin is low)
    name: "DOWN"
    icon: "mdi:radiobox-blank"
    on_press:
      - light.toggle: esp_status_led  # Toggle the internal LED when the button is pressed
# Define the button on GPIO3
  - platform: gpio
    pin:
      number: GPIO3
      mode: INPUT
      inverted: true      # Button will be active LOW (pressed when the pin is low)
    name: "ESC"
    icon: "mdi:ev-plug-type2"
    on_press:
      - light.toggle: esp_status_led  # Toggle the internal LED when the button is pressed
    on_double_click: 
      - lambda: id(tesla_ble_vehicle_id)->sendVCSECClosureMoveRequestMessage (VCSEC_ClosureMoveRequest_chargePort_tag, VCSEC_ClosureMoveType_E_CLOSURE_MOVE_TYPE_OPEN);

button:
  - platform: restart
    name: "Reboot Device"
    id: reboot_device
  ```
#### Seeed Xiao ESP32-S3

This is a basic esp32s3 variant with the Boot button on GPIO0 and Status LED on GPI021
The boot button is tiny and hard to press, not really practical to use regularly.

The only important/changed code is shown below:
```
substitutions:
  board: esp32-s3-devkitc-1
  variant: esp32s3
  flash_size: 8MB

# Board specific entities
# LED connected between IO21 and 3V3 with current limit resistor (inverted=true)
light:
  - platform: status_led
    name: "Status LED"
    entity_category: diagnostic
    pin:
      number: GPIO21
      inverted: true

# G0=Button (Boot mode)
# 10K hardware pullup on PCB, not needed in config
binary_sensor:
  - platform: gpio
    name: Button
    entity_category: diagnostic
    pin:
      number: GPIO0
      inverted: true
      mode:
        input: true
    filters:
      - delayed_off: 10ms
```
If you have limited experience with flashing ESP32 devices and want to get more familiar, check Lazy Tech Geek's video https://www.youtube.com/watch?v=XMpNJgozF-c
