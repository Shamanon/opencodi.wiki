To enable the Codi WiFi AP press and hold the &#x2713; and X buttons on the Codi (top and bottom 1/4 circle buttons). It will then give you the prompt "Connecting to Parent App" and create a WiFi network named "Pillar-xxx" where xxx is a random 3 digit code.

You can now connect to this wifi network and Telnet into the Codi:

`telnet 192.168.51.1 12478`

It now may be possible to connect to your WiFi AP by sending the command:

`{"ssid":"Yourwifiname","password":"yourwifipass"}`

If your Codi has not been activated yet, it will connect to Wifi. If you have already set up Codi, you will get the message @fail sent repeatedly to your telnet terminal.