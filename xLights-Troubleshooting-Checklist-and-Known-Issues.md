## Checklist

-- xLights Controllers
* Add FPP Player Only
* Active = xLights Only for FPP devices
* Enable Auto Layout, Auto Size, and Full xLights Control.
* Set the proxy address for show networks

-- FPP Connect
* Enable UDP if they have an "Active" Controller
* Enable Proxies ( 2023.20 or higher )
* Enable all models for the main player and local for devices with effects.  ( note: old models are not removed )
* Enable media only on the main player ( manually remove MP3s from other devices )
* Remove MP3s from other devices that don't need media
* Remove old outputs and inputs, enable inputs, then fpp connect again to push the right data

-- For any Controller or Layout Change
* Upload Outputs
* Render, Save
* FPP Connect

### Known Issues

Device Issues

* Holiday Coro: E131 only. Don't use DDP
* AlphaPix: Disable Monitor

* LR AC.... maybe need shadow model and start on channel 3?

FPP Issues

* FPPD Crash: Check for empty playlists and schedules with no playlist.
* Outputs are not cleared when selecting NONE in fpp connect.
* Use high-quality class 10 card 64-128 MB


xLights Code Issues

* AlphaPix Upload Broken: 2023.18, 2023.19 => Fixed in 2023.20
* Face Blink Broken: 2023.20(maybe 19), Fixed in 2023.21
* Cascade Remotes/HinkPix LR Numbers: 2023.19,2023.20, Fixed in 2023.21

## FPP

* 7.3 Wifi Broken, Fixed in 7.3.1
* Upgrade from version 5.x requires repeating the black upgrade button.

## Cape Issues

* disable oled screen in settings
* remove oled screen from device
* power on and re-try

* reset output settings in system menu at the bottom.

