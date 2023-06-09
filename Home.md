# blazer2 Wiki


  * Overview what it is
  * Historic context



## Hardware description

Overall image:

[[/images/pod.jpg|Completed hardware]]

### Power Supply

The whole thing is charged with an external power supply. My Power
Supply is a 5V/4A switching type, where I have replaced the output by
4 plugs that can charge 4 items in parallel. On the inside, the
external power is connected to a small board based on the TC4056
chip-set[^1] that handles the charging of a single LiPO cell
inside. The output voltage is about 4.5V, depending on the charging
state.

This supply is routed via a switch to a voltage regulation around an
MCP1702-3302[^2]. On the VO-pin there are a 1000µF and a 100nF
condensator, according to the Espressif guidelines. I am not sure if
there should be an additional on the non-regulated side, because that
also feeds the NeoPixel ring.
[[/images/PS.png|Power Supply]]


## ESP32 Software description

### WiFi Subsystem

The WiFi system has evolved from being started in AP and STA mode to
simply using WiFiMulti. In the old version you could access the device
from AP-mode, use a config web-page for setting SSID and password, and
then swith to this network. I thought it was a good idea, but it is
not convenient when you need to switch 4 devices in the gym.

This is why I came up with the config file. For me this is useful,
because I need the devices at two locations. But maybe I come up with
something better.

The code is in `src/main.cpp#tryConnectWifi()`. It sets the device to
a clean state. There are hints on the web that the `setHostName` has
to be early in the code. `persistent(false)` is given to prevent
writing SSID and password into FLASH. 

Then the sequence for connection via WiFiMulti is started. I still
wonder what a good error handling would be. Maybe resetting everything
and here fallback to only `AP_MODE`. Hmm.

Last thing is is fireing up `mDNS` to advertise the web-server und the
debug-port. The debug facility is used to find peers on the network.

### OTA
### Web-Server
### WebSocket-Server
### UDP-Debugging

## Web-Software description

[^1]: Berrybase order code is CHB-O-LIT1A

[^2]: Reichelt: https://www.reichelt.com/de/de/ldo-regler-fest-3-3-v-to-92-mcp-1702-3302-p90114.html?r=1
