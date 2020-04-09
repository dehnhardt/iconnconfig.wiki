# IConnConfig

IConnConfig is a configuration utility for the IConnectivity MIO MIDI interfaces.
As nearly always, there is only a config utility for Windows an Mac.
This is my approach to provide a tool for Linux and - as it is written with the QT framework and the RTMidi driver - for Windows an Mac as well. 

_If someone is willing to test and make some modifications for Mac and Windows: Help is welcome._

## General
All configuration changes are send to the device shortly after changing something (mostly with a delay of one second) and changes the devices configuration immediately. However these changes are not persistent when you switch the device off and on again. You have to store the changes with the 
'Store to device' ![store to device](https://github.com/dehnhardt/wikis/blob/master/mioconfig/pictures/StoreToDevice.png) button. 

## MIDI configuration
### Device Detection
**Device detection can take a long time! All available MIDI-Ports are queried.**

![device detection](https://github.com/dehnhardt/wikis/blob/master/mioconfig/pictures/DeviceDetection.png)
### General Settings
![general settings](https://github.com/dehnhardt/wikis/blob/master/mioconfig/pictures/GeneralSettings.png)
### Network Settings
![network settings](https://github.com/dehnhardt/wikis/blob/master/mioconfig/pictures/NetworkSettings.png)
### Port Settings
![port settings](https://github.com/dehnhardt/wikis/blob/master/mioconfig/pictures/PortSettings.png)
### Port Routings
![port routing](https://github.com/dehnhardt/wikis/blob/master/mioconfig/pictures/PortRoutingSettings.png)
### Port Filter
![port filter](https://github.com/dehnhardt/wikis/blob/master/mioconfig/pictures/PortFilterSettings.png)
### Port Remapping
![port remaps](https://github.com/dehnhardt/wikis/blob/master/mioconfig/pictures/PortRemapSettings.png)

## Audio Configuration
### Global Audio Configuration
![global audio parameters](https://github.com/dehnhardt/wikis/blob/master/mioconfig/pictures/GlobalAudioParm.png)
### USB Audio Port Settings
![audio port parameters](https://github.com/dehnhardt/wikis/blob/master/mioconfig/pictures/USBAudioPortParm.png)
### Analog Audio Port Settings 
![audio mixing](https://github.com/dehnhardt/wikis/blob/master/mioconfig/pictures/AnalogAudioPortParm.png)

## Audio Mixing and Routing
### Audio Mixer
![audio mixing](https://github.com/dehnhardt/wikis/blob/master/mioconfig/pictures/AudioMixer.png)
### Audio Routing
![audio mixing](https://github.com/dehnhardt/wikis/blob/master/mioconfig/pictures/AudioRouter.png)
