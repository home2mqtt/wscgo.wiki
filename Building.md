## Build from source

Dependencies:
* Golang 1.13
* `periph.io` TODO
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