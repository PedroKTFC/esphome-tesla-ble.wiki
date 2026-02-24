@patfelst put a single Aqara zigbee button in the garage that can control the tesla via a standard home assistant automation (i.e. this is NOT in the ESPHome yaml). See annotated automation below. Probably most useful is double click to unlock the charge cable which is handy after charging has finished as my charger doesn't have a button on it to do this. Added the single click to unlock the car and open the door becuase ... I can :D

```yaml
alias: Tesla Button Actions
description: >-
  # Maps MQTT button actions to Tesla BLE commands.
  # Flow: button press → wake car → wait until awake → run action based on press type.
  Automates various functions using Tesla button actions. Includes waking the
  car, unlocking doors, and managing charge ports based on single or double
  presses.

triggers:
  # Same MQTT button device, different press types. `id` is used in `choose:` below.
  - domain: mqtt
    device_id: 59552cecf14951efe6994e1651027b83
    type: action
    subtype: single
    trigger: device
    id: single
  - domain: mqtt
    device_id: 59552cecf14951efe6994e1651027b83
    type: action
    subtype: double
    trigger: device
    id: double
  - domain: mqtt
    device_id: 59552cecf14951efe6994e1651027b83
    type: action
    subtype: hold
    trigger: device
    id: hold

conditions:
  # Only run if the Tesla BLE integration is connected/ready.
  - condition: state
    entity_id: binary_sensor.tesla_ble_status
    state:
      - "on"

actions:
  # Always wake the car first
  - action: button.press
    metadata: {}
    target:
      entity_id: button.tesla_wake_up
    data: {}

  # Wait until the car is awake (`tesla_asleep` turns off).
  # - If already awake: continues immediately
  # - If not awake within 30s: stop automation (prevents commands being sent to a sleeping car)
  - wait_template: "{{ is_state('binary_sensor.tesla_asleep', 'off') }}"
    timeout: "00:00:30"
    continue_on_timeout: false

  # Branch actions based on which press type triggered the automation.
  - choose:
      # SINGLE press: unlock car, then unlatch driver door.
      - conditions:
          - condition: trigger
            id:
              - single
        sequence:
          - action: lock.unlock
            metadata: {}
            target:
              entity_id: lock.tesla_lock_car
            data: {}
          - action: button.press
            metadata: {}
            target:
              entity_id: button.tesla_ble_unlatch_driver_door
            data: {}

      # DOUBLE press: unlock/open charge port.
      - conditions:
          - condition: trigger
            id:
              - double
        sequence:
          - action: button.press
            metadata: {}
            target:
              entity_id: button.tesla_unlock_charge_port
            data: {}

# Prevent overlapping runs if the button is pressed repeatedly.
mode: single
```