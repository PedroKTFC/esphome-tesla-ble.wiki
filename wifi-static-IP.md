If you want to use a static IP, your yaml must contain something like this:

```yaml
wifi:
  networks:
  manual_ip:
    static_ip: 192.168.178.128
    gateway: 192.168.178.1
    subnet: 255.255.255.0