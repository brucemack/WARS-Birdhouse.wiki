When working with a new station, or after a major software upgrade there are some configuration steps that must be followed:

1. Start the station and connect the serial terminal.  After reboot you should see a message like this:

```
WARS Birdhouse Mesh Network (c) 2022 Bruce MacKinnon KC1FSZ
V: 41, Apr 17 2022

INF: Radio initialized
```
2. Perform a factory reset on your station to clear any old configuration data. Use the *factoryreset* command:
```
factoryreset
```
3. Configure your station address using the station ID assigned by the registrar.  Use the *setaddr* command:
```
setaddr 7
```
4. Configure your FCC-issued callsign.  The station will not operate without a valid callsign.  Use the *setcall* command:
```
setcall WA3ITR
```
5. Configure the secret passcode used to secure your station (for remote administration).  Use the *setpasscode* command:
```
setpasscode 291986
```
6. (Optional) If your station uses a solar recharging system, configure the lower voltage limit.  use the *setblimit* command:
```
setblimit 3400
```
7. Setup routes for all available stations on the network.  Route through the "first hop" for stations that are not directly adjacent to yours.  Create a direct route to your own station for loopback/testing purposes.  Use the *setroute* command for each route you need:
```
setroute 1 5
setroute 3 5
setroute 5 5
setroute 7 7
```
