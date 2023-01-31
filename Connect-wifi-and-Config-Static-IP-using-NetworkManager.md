## Switch from `dhcpcd` to `NetworkManager`
Enter `raspi-config`
```shell
sudo raspi-config
```
`6 Advanced Options` -> `AA Network Config` -> `2 NetworkManager`
## Connect to a wifi with `<ssid>`
```shell
sudo nmcli device wifi connect <ssid> password "<your_password>"
```
# Config static ip address:
```shell
sudo nmcli connection modify <ssid> ipv4.addresses <desired_ip_address>/24
sudo nmcli connection modify <ssid> ipv4.addresses <gateway_address>
sudo nmcli connection modify <ssid> ipv4.dns "8.8.8.8"
sudo nmcli connection modify <ssid> ipv4.method manual
```
