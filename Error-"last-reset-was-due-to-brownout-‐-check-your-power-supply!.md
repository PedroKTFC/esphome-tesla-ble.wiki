If you get the error `last reset was due to brownout - check your power supply`, try the following:
1. Disable the brownout detector at boot via register write (WRITE_PERI_REG(RTC_CNTL_BROWN_OUT_REG, 0) in on_boot with priority 900.
1. Increased safe_mode tolerance: num_attempts: 99, reboot_timeout: 120s to prevent automatic OTA rollback after boot crashes.
1. Reduce WiFi output_power to 12dB to lower peak current draw during boot.

The following is an example yaml for this:
```
esphome:
  name: ${device_name}
  friendly_name: ${friendly_name}
  comment: ${device_description}
  # Header necessari per i registri hardware (risolve l'errore di compilazione)
  includes:
    - <soc/soc.h>
    - <soc/rtc_cntl_reg.h>
  # Disabilita il Brownout Detector all'avvio per fermare il boot loop 
  on_boot:
    priority: 900
    then:
      - lambda: |-
          WRITE_PERI_REG(RTC_CNTL_BROWN_OUT_REG, 0);

# Configurazione Safe Mode per evitare rollback automatici 
safe_mode:
  num_attempts: 99
  reboot_timeout: 120s

wifi:
  output_power: 12dB  # Ridotto per diminuire il consumo energetico al boot
```
The likely root cause isan undersized power supply, but in any case these software mitigations may resolve it.
