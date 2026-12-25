I (https://github.com/rRobbieIT) want to share my Home Assistant automation to charge my Tesla with excess FTV.

This automation is based on this original posting https://www.martinrowan.co.uk/2025/09/free-solar-charging-tesla-with-local-control/, then modified to fit my situation and to fix some (at least for me) udesidered behaviours. 
I used some GPT and several manual modifications.

Here below the automation yaml you can copy/paste and then adapt to your entinties and situation.

I hope it can be useful.

```
---------------------- AUTOMATION BEGIN ------------------------
alias: Dynamic Tesla Solar BLE Charging_rev10
description: >-
  Adjust Tesla charging current based on solar excess with 100W grid import
  tolerance. Skips BLE commands when car state makes them unnecessary.
  Hysteresis on stop threshold (8A start / 6A stop) prevents on/off flapping at
  the boundary. 30-second debounce via input_datetime.tesla_solar_last_run
  prevents BLE hammering from high-frequency solar sensor updates. Use MQTT
  Enable Solar Charge switch to keep car schedule working. To avoid keeping the
  ESP32 connected using BLE (the phone key does not connect at times), check for
  BLE enabled on the device (another automation enables/disables BLE
  connection).

  Rev10: moved check of open charging point to start charging section, since in
  deep sleep the car is now awaken and the charging port status is not
  available, so the car is woken only when available Amps requires the car to
  start charging.

  Rev10 fixes: - input_datetime entity for the debounce was inconsistent across
  the
    description/variable/action (three different names) so the debounce was
    never actually applied. Now consistently uses
    input_datetime.tesla_solar_last_run everywhere.
  - tesla_ble_asleep was referenced in the START branch but never defined as
    a variable, causing a template error and preventing charging from ever
    starting. Now defined explicitly -- CONFIRM the entity_id below matches
    your actual "asleep" sensor.
  - The START/adjust branch only fired when target_amps >= 8, so the 6-7A
    hysteresis band (charger already on, solar dropping) matched neither the
    STOP nor the START branch and did nothing, letting the car keep drawing
    a stale, higher current. Condition changed to target_amps > 0.
  - STOP branch used to set charging current to 24A *before* turning the
    charger off, risking a brief grid-import spike if the charger was still
    on during the 5s gap. Now turns the charger off first, then resets the
    current afterward.
triggers:
  - entity_id:
      - switch.enable_tesla_solar_charging
      - sensor.virtual_meter_eccesso_ftv
      - number.charging_offset
      - sensor.tesla_ble_charge_level
      - sensor.tesla_ble_charge_limit
      - sensor.tesla_ble_charging_state
    trigger: state
conditions:
  - alias: If Tesla BLE connection in ON for 30 seconds
    condition: state
    entity_id: switch.tesla_ble_ble_connection
    state:
      - 'on'
    for:
      hours: 0
      minutes: 0
      seconds: 30
  - condition: or
    conditions:
      - condition: state
        entity_id: switch.enable_tesla_solar_charging
        state:
          - 'on'
      - condition: state
        entity_id: switch.tesla_ble_charger
        state:
          - 'on'
actions:
  - condition: template
    value_template: '{{ seconds_since_last_run >= debounce_seconds }}'
    alias: Check previous update exceeds anti-bouncing time
  - action: logbook.log
    data:
      name: Tesla Solar Charging
      message: >
        Enable={{ states('switch.enable_tesla_solar_charging') }} Solar={{ solar
        }}W  CarPower={{ car_power }}W  Excess={{ excess_power }}W  Available={{
        available_power }}W  SOC={{ soc }}%  Limit={{ soc_limit }}% 
        ChargingState={{ charging_state }}  CurrentSetting={{current_setting
        }}A  ChargerOn={{ charger_on }}  Target={{ target_amps }}A
  - action: input_datetime.set_datetime
    target:
      entity_id: input_datetime.input_datetime_tesla_solar_last_run
    data:
      datetime: '{{ now().strftime(''%Y-%m-%d %H:%M:%S'') }}'
  - choose:
      - conditions:
          - condition: template
            value_template: '{{ target_amps == 0 }}'
            alias: Target Amps = 0
        sequence:
          - if:
              - condition: template
                value_template: >
                  {{ charger_on and charging_state not in ['Complete',
                  'Disconnected'] }}
            then:
              - action: switch.turn_off
                target:
                  entity_id: switch.tesla_ble_charger
                data: {}
              - action: logbook.log
                data:
                  name: Tesla Solar Charging
                  message: >
                    Stopping charging -- reason: {% if soc >= soc_limit %}SOC
                    limit reached ({{ soc }}% >= {{ soc_limit }}%) {% elif
                    charging_state in ['Complete', 'Disconnected'] %}Car state
                    is {{ charging_state }} {% else %}Insufficient solar
                    (available={{ available_power }}W < stop threshold {{
                    (amps_stop * voltage) | int }}W) {% endif %}
            alias: Stop charging if not already stopped due to charge completed
          - delay:
              hours: 0
              minutes: 0
              seconds: 10
              milliseconds: 0
          - if:
              - condition: template
                value_template: '{{ current_setting != 24 }}'
            then:
              - action: number.set_value
                target:
                  entity_id: number.tesla_ble_charging_amps
                data:
                  value: 24
            alias: Restore default charging current (after charger is off)
        alias: Charging STOP conditions
      - conditions:
          - condition: template
            value_template: '{{ target_amps > 0 }}'
            alias: Target Amps within valid start/hysteresis range
        sequence:
          - alias: Wake the car if necessary to get charging port state
            if:
              - condition: state
                entity_id: binary_sensor.tesla_ble_asleep
                state:
                  - 'on'
            then:
              - action: button.press
                target:
                  entity_id: button.tesla_ble_wake_up
                data: {}
              - delay:
                  hours: 0
                  minutes: 0
                  seconds: 10
                  milliseconds: 0
          - alias: Set charging current if necessary
            if:
              - condition: template
                value_template: '{{ current_setting != target_amps }}'
            then:
              - action: number.set_value
                target:
                  entity_id: number.tesla_ble_charging_amps
                data:
                  value: '{{ target_amps }}'
              - delay:
                  hours: 0
                  minutes: 0
                  seconds: 10
                  milliseconds: 0
          - alias: Start charging if not charging already
            if:
              - condition: state
                entity_id: binary_sensor.tesla_ble_charge_flap
                state: 'on'
                alias: Charge port is open
              - condition: template
                value_template: '{{ not charger_on }}'
            then:
              - action: switch.turn_on
                target:
                  entity_id: switch.tesla_ble_charger
                data: {}
        alias: Charging START/ADJUST conditions and charging current set
mode: single
variables:
  debounce_seconds: 30
  seconds_since_last_run: >
    {% set last = states('input_datetime.input_datetime_tesla_solar_last_run')
    %} {% if last in ['unknown','unavailable',''] %}
      9999
    {% else %}
      {{ (now() - last | as_datetime | as_local).total_seconds() | int }}
    {% endif %}
  solar: '{{ states(''sensor.virtual_meter_produzione_ftv'') | float(0) }}'
  voltage: '{{ states(''sensor.tesla_ble_charger_voltage'') | float(230) }}'
  soc: '{{ states(''sensor.tesla_ble_charge_level'') | float(0) }}'
  soc_limit: '{{ states(''sensor.tesla_ble_charge_limit'') | float(100) }}'
  current_setting: '{{ states(''number.tesla_ble_charging_amps'') | float(0) }}'
  charger_on: '{{ is_state(''switch.tesla_ble_charger'', ''on'') }}'
  charging_state: '{{ states(''sensor.tesla_ble_charging_state'') }}'
  car_power: '{{ (states(''sensor.tesla_ble_charge_power'') | float(0)) * 1000 }}'
  excess_power: '{{ states(''sensor.virtual_meter_eccesso_ftv'') | float(0) }}'
  allowed_import: 100
  charging_current_offset: '{{ states(''number.charging_offset'') | float(0) }}'
  available_power: '{{ excess_power + allowed_import }}'
  amps_start: 8
  amps_stop: 6
  amps_max: 18
  tesla_ble_asleep: '{{ is_state(''binary_sensor.tesla_ble_asleep'', ''on'') }}'
  target_amps: |
    {% if is_state('switch.enable_tesla_solar_charging', 'off') %}
      0 
    {% elif now().hour < 9 or now().hour >= 19 %}
      0
    {% elif soc >= soc_limit %}
      0
    {% elif charging_state in ['Complete', 'Disconnected'] %}
      0
    {% else %}
      {% set amps = ((available_power / voltage) + charging_current_offset) | int %}
      {% set threshold = amps_stop if charger_on else amps_start %}
      {% if amps < threshold %} 0
      {% elif amps > amps_max %} {{ amps_max }}
      {% else %} {{ amps }}
      {% endif %}
    {% endif %}
---------------------- AUTOMATION END ------------------------

```