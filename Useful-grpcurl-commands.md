This page lists a few `grpcurl` commands that may be of interest to users of this project.

# Dish Control

The following commands perform equivalent operations to those in the `dish_control.py` script.

Reboot the dish:
```shell script
grpcurl -plaintext -d {\"reboot\":{}} 192.168.100.1:9200 SpaceX.API.Device.Device/Handle
```
Stow the dish:
```shell script
grpcurl -plaintext -d {\"dish_stow\":{}} 192.168.100.1:9200 SpaceX.API.Device.Device/Handle
```
Unstow the dish:
```shell script
grpcurl -plaintext -d {\"dish_stow\":{\"unstow\":true}} 192.168.100.1:9200 SpaceX.API.Device.Device/Handle
```
