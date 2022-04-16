## Station Configuration Commands

### setaddr \<numeric-address\>

Configures the address of the station.  This would generally be used as a one-time setup.

### setcall \<call-sign\>

Configures the callsign of the owner of the station.  This would generally be used as a one-time setup.

### setpasscode \<int\>

Configures the security passcode of the station.  Used to manage security on privileged operations.

### setblimit \<millivolts\>

Configures the lower-limit of the battery voltage. When the station operates below this limit it will 
put itself to sleep to avoid damaging the battery.

## Communicating With Other Stations

### send \<numeric-address\> "\<text>\"

Sends the text provided to the designated station.  Text must be quoted to avoid ambiguities with spaces.

### t \<numeric-address\> "\<text>\"

Same as above, a short abbreviation to save typing.

### sendping \<numeric-address\> 

Pings the designated station.  A ping response will be send back.

### p \<numeric-address> 

Same as above, a short abbreviation to save typing.

### sendedr \<numeric-address\> 

Sends a request for the Station Engineering Data packet to the designated station.  The resulting data will be returned.  Here is an example of what the response looks like:

    GETSED_RESP: { "version": 37, "batteryMv": 3738, "panelMv": 0, "uptimeSeconds": 11026, "bootCount": 15, 
    "sleepCount": 0, "rxPacketCount": 33, "badRxPacketCount": 0, "wrongNodeRxPacketCount": 118, 
    "badRouteCount": 0}

### sendreset \<numeric-address\> \<passcode\>

Sends a reboot request to the designated station.

### sendresetcounters \<numeric-address\> \<passcode\>

Sends a diagnostic counter reset request to the designated station.

### sendsetroute \<target-address\> \<destination-address\> \<next-hop-address\> \<passcode\>





