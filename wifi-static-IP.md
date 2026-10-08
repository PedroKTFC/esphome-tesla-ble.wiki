### Keep in mind to change the values to your need

If you want to use a static IP, your yaml must contain something like this (take care of the indentation):

```yaml
wifi:
  manual_ip:
    static_ip: 192.168.178.128
    gateway: 192.168.178.1
    subnet: 255.255.255.0
```

If you set the devices manual IP in the router you could use:
```yaml
wifi:
  use_address: 192.168.2.62
```