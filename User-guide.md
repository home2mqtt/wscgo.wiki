# User Guide

## Install from repository

Applicable for debian-based systems (raspbian, armbian)

```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 379CE192D401AB61
echo "deb https://dl.bintray.com/balazsgrill/wscgo unstable main" | sudo tee -a /etc/apt/sources.list
sudo apt update
```

Install appropriate package for target device:
* Orange Pi Zero: `sudo apt install wscgo-opiz`
* Raspberry Pi Zero W: `sudo apt install wscgo-rpizw`

## Build from source

Dependencies:
* Golang 1.12
* `github.com/eclipse/paho.mqtt.golang v1.2.0`
* `gopkg.in/ini.v1 v1.49.0`
* wiringPi (see below)

### Build for raspberry pi (raspbian)

WiringPi can be installed via package manager

```
sudo apt install wirinpi
git clone https://github.com/balazsgrill/wscgo.git
cd wscgo
go build cmd/wscgo
```

### Build for orange-pi zero (armbian)

WiringPi for Orange pi zero can be built from source:

```
git clone https://github.com/balazsgrill/WiringOP-Zero.git
cd WiringOP-Zero
./build
git clone https://github.com/balazsgrill/wscgo.git
cd wscgo
go build cmd/wscgo
```

## Configuration

Configuration file uses ini format and is usually located at `/etc/wscgo.ini`. The path to the configuration file is given as argument to the 
invocation:

```
wscgo /etc/wscgo.ini
```

### MQTT

```
[mqtt]
host = tcp://192.168.0.1:1883
user = username
password = password
clientid = uniqueclientid123
```

### IO extenders

Currently only MCP23017 is supported. More is coming soon.

```
[mcp23017]
address = 0x20
expansionBase = 100
```

### Supported devices

#### Digital output

| Paramerer | Unit | Description |
| --- | --- | --- |
| name | string | Device name |
| topic | string | Mqtt topic to receive commands |
| pin | int | wiringpi pin |

Command payload
* ON
* OFF

Example: 

```
[switch:0]
name = Entry hall light
topic = home/f1/entry/light
pin = 101
```

Presented to Home assistant as a [switch](https://www.home-assistant.io/integrations/switch.mqtt)

#### Digital input

| Paramerer | Unit | Description |
| --- | --- | --- |
| name | string | Device name |
| topic | string | Mqtt topic to report state |
| pin | int | wiringpi pin |

State payload
* ON
* OFF

Example:

```
[dinput:1]
name = Button
topic = home/f1/button1
pin = 102
```

Presented to Home assistant as a [binary sensor](https://www.home-assistant.io/integrations/binary_sensor.mqtt)

#### Shutter

[Use case: Shutters](https://github.com/balazsgrill/wscgo/wiki/Use-case:-Shutters)

| Paramerer | Unit | Description |
| --- | --- | --- |
| name | string | Device name |
| topic | string | Mqtt topic to receive commands |
| position_topic | string | Mqtt topic to report estimated position |
| uppin | int | pin to open shutter |
| downpin | int | pin to close shutter |
| dirswitchwait | int (100ms) | minimal time to wait between direction change |
| range | int (100ms) | Time needed to fully close/open shutter - used to estimate position |
| opt_groupTopic | string | (optional) additional topic intended to receive commands. The same topic may be set to multple shutters |

Command payload:
* OPEN
* CLOSE
* STOP
* <integer>
  * Negative - move down by given time (in 100 ms)
  * Positive - move up by given time (in 100ms)
  * Zero - stop

Position payload: estimated position between 0 (fully closed) and range (fully open)

Example:

```
[shutter:4]
name = Window 1
topic = home/f1/shutter/4
position_topic = home/f1/shutter/4/state
uppin = 103
downpin = 104
dirswitchwait = 20
range = 120
```

Presented to Home assistant as a [cover](https://www.home-assistant.io/integrations/cover.mqtt).

#### Dimmable light

| Paramerer | Unit | Description |
| --- | --- | --- |
| name | string | Device name |
| topic | string | Mqtt topic to receive commands |
| onpin | int | (optional) wiringpi pin to enable or disable light |
| pwmpin | int | wiringpi pin to use as PWM output |
| ondelay | int (100 ms) | (optional, default is 0) Delay after setting onpin to high and before raising pwm output to allow the external PSU to settle |
| inverted | bool | (optional, default is false) if set, PWM output is inverted |
| speed | int | Maximum PWM value change by tick (100ms) |

Command payload:
* ON: Set maximum brightness
* OFF: Set brightness to 0 then turn light off
* <integer>: 0-1023 set brightness

```
[light:6]
name = Light
topic = home/f2/light
pwmpin = 7
speed = 20
ondelay = 1
inverted=true
```

Presented to Home assistant as a [light](https://www.home-assistant.io/integrations/light.mqtt).

##### Note on PWM output

Wscgo tries to determine whether hardware PWM is available on the used pin, otherwise it falls back to software PWM. Via IO extenders, software PWM is disabled.

### Using with Home Assistant

All configured devices publish proper discovery configuration upon startup with `homeassistant/` prefix. Additionally, sending discovery
messages can be triggered via topic `discovery` from homeassistant:

![discover](discover.png)
