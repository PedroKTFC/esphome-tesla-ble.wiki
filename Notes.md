Capture some useful notes here before documenting more fully.

[Tesla BLE protocol specification](https://github.com/teslamotors/vehicle-command/blob/main/pkg/protocol/protocol.md)

.proto files here: [proto files](https://github.com/teslamotors/vehicle-command/tree/main/pkg/protocol/protobuf)

To rebuild proto files in Windows with Git Bash:
* Ensure protoc.exe is in path
* Then command is: `nanopb_generator *.proto --output-dir=out/` assuming proto files are in current directory
* alternatively: `python nanopb-0.4.9.1-windows-x86/generator/nanopb_generator.py *.proto --output-dir=out/` (directories suitably changed)

An alternative builder: https://thelastoutpostworkshop.github.io/ESPConnect/
