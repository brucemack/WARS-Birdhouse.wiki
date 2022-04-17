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

### t \<target-address\> "\<text>\"

Sends the text provided to the designated station.  Text must be quoted to avoid ambiguities with spaces.

### p \<target-address> 

Pings the designated station.  A ping response will be send back.

### d \<target-address\> 

Sends a request for the Station Engineering Data packet to the designated station.  The resulting data will be returned.  Here is an example of what the response looks like:

    GETSED_RESP: { "version": 37, "batteryMv": 3738, "panelMv": 0, "uptimeSeconds": 11026, "bootCount": 15, 
    "sleepCount": 0, "rxPacketCount": 33, "badRxPacketCount": 0, "wrongNodeRxPacketCount": 118, 
    "badRouteCount": 0}

### sendreset \<target-address\> \<passcode\>

Sends a reboot request to the designated station.

### sendresetcounters \<target-address\> \<passcode\>

Sends a diagnostic counter reset request to the designated station.

### sendsetroute \<target-address\> \<destination-address\> \<next-hop-address\> \<passcode\>

Sends a request to update the routing table of the target node.  

### sendgetroute \<target-address\> \<destination-address\>

Sends a request to get a routing table entry from the target node.  



