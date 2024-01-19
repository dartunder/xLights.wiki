## FPP Connect

So selecting "proxied" for UDP out for controllers that don't have any proxied controllers works to clear outputs, as none does not remove them.

### xLights Wipe Settings

"C:\Program Files\xLights\xLights.exe" /w

## Falcon

![terminator switches](https://github.com/dartunder/xLights/assets/135712229/aba22045-317f-4a41-bfe2-37a26cd2dac4)

![falcon_ref](https://github.com/dartunder/xLights/assets/135712229/f4df5c2e-b78e-4297-8d84-23269fc41cc4)

[F16v3 Manual v1.02.pdf](https://github.com/dartunder/xLights/files/13464036/F16v3.Manual.v1.02.pdf)
[F16V4 Manual.pdf](https://github.com/dartunder/xLights/files/13464037/F16V4.Manual.pdf)

## Kulplights

https://kulplights.com/firmwares/

## BBB
Hold S2 on startup to boot from SD card

## HolidayCoro

[HinksPix 16 Port Long Range Numbering.pdf](https://github.com/dartunder/xLights/files/13464038/HinksPix.16.Port.Long.Range.Numbering.pdf)

AC Controllers : 16ac long range board
Create Shadow Model : 2 config + 16 ac channels = 18 channels
set smart type to ac16 remote 0/A
enable universe per string

## Networking

Get IPV4 address
```
ping -4 fpp.local 
```

![route add example](https://github.com/dartunder/xLights/assets/135712229/3d6b4c98-1658-46db-9be9-c8dda698a40d)

### Connect to San Device / Route Add

enable FPP advanced UI
network, wlan0, enable forwarding
potentially change the command below to enable a persistent route
from a command prompt as administrator
```
route add {192.168.10.0 - eth0 of fpp} mask 255.255.255.0 [192.168.1.39 - wlan0 of fpp] metric 1
```

## Colorlight

Password: 168

## USB 

USB 3.0 are blue or marked SS

## DHCP Sever
https://sourceforge.net/projects/dhcpserver/

## Uninstall error... try the old way...
Windows Key, then start typing “Control Panel”, Click on Programs/Uninstall a Program

## Mac Version Beta
https://testflight.apple.com/join/LT2Eppmr