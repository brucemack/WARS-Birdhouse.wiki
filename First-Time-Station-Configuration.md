When working with a new station, or after a major software upgrade there are some configuration steps that must be followed:

1. Start the station and connect the serial terminal.  After reboot you should see a message like this:

```
WARS Birdhouse Mesh Network (c) 2022 Bruce MacKinnon KC1FSZ
V: 41, Apr 17 2022

INF: Radio initialized
```
2. Configure your station address using the station ID assigned by the registrar.  Use the *setaddr* command:
```
setaddr 7
```
3. Configure your FCC-issued callsign.  Use the *setcall* command:
```
setcall WA3ITR
```
4. Configure the secret passcode used to secure your station (for remote administration).  Use the *setpasscode* command:
```
setpasscode 291986
```
5. (Optional) If your station uses a solar recharging system, configure the lower voltage limit.  use the *setblimit* command:
```
setblimit 3400
```
