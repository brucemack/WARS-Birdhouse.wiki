# Station 7 Initial State
WRN: TX queue full
WRN: TX queue full
WRN: TX queue full
WRN: TX queue full
WRN: TX queue full
WRN: TX queue full
WRN: TX queue full
WRN: TX queue full
WRN: TX queue full
WRN: TX queue full
WRN: TX queue full
WRN: TX queue full
WRN: TX queue full
WRN: TX queue full
WRN: TX timeout 1
info
INFO: { "node": 7, "call": "WA3ITR", "version": 46, "blimit": 0, "batteryMv": 238, "panelMv": 0, "bootCount": 25, "sleepCount": 0, "logLevel": 1, "commandMode": 0, "routes": [[1, 5], [3, 5], [5, 5], [7, 7]]}
> 



Commercial antenna suggested by Dom: https://www.diamondantenna.net/bc920.html

# SEMTECH Radios

- SX1262 vs SX1276? The operating frequency is selected more, the SX1262 can be customized to 150~960HMZ, and the SX1276 is only available in 868/915 MHz. The SX1262 also uses a high-precision TCXO crystal oscillator to provide more precise and stable control during the operation of the wireless module.

# STM32L1xx Series

- JLC: STM32L151C8T6
- https://datasheet.lcsc.com/lcsc/1810251030_STMicroelectronics-STM32L151C8T6_C9861.pdf
- https://www.st.com/resource/en/application_note/cd00273528-getting-started-with-stm32l1xxx-hardware-development-stmicroelectronics.pdf
- https://www.st.com/resource/en/reference_manual/cd00240193-stm32l100xx-stm32l151xx-stm32l152xx-and-stm32l162xx-advanced-arm-based-32-bit-mcus-stmicroelectronics.pdf

SWD - PA13=SWDIO, PA14=SWCLK
BOOT0 
Pull-Down 100nF on NRST

2022-04-16 08:27 Node 3

> GETSED_RESP: { "version": 37, "batteryMv": 3411, "panelMv": 3881, "uptimeSeconds": 232, "bootCount": 21, "sleepCount": 3, "rxPacketCount": 3, "badRxPacketCount": 0, "wrongNodeRxPacketCount": 0, "badRouteCount": 0}

2022-04-16 08:47 Node 5

> GETSED_RESP: { "version": 37, "batteryMv": 3686, "panelMv": 3364, "uptimeSeconds": 51718, "bootCount": 15, "sleepCount": 0, "rxPacketCount": 41, "badRxPacketCount": 0, "wrongNodeRxPacketCount": 134, "badRouteCount": 0}

2022-04-17 06:30 Node 3 and 5:

sendedr 3
> GETSED_RESP: { "node": 3, "version": 37, "batteryMv": 3443, "panelMv": 3175, "uptimeSeconds": 79395, "bootCount": 21, "sleepCount": 3, "rxPacketCount": 126, "badRxPacketCount": 0, "wrongNodeRxPacketCount": 0, "badRouteCount": 0}
p 5
> PING_RESP: Ping response [W1TKZ,5]
sendedr 5
> GETSED_RESP: { "node": 3, "version": 37, "batteryMv": 3735, "panelMv": 3316, "uptimeSeconds": 129688, "bootCount": 15, "sleepCount": 0, "rxPacketCount": 84, "badRxPacketCount": 0, "wrongNodeRxPacketCount": 197, "badRouteCount": 0}

2022-04-18 10:19 Node 3 and 5:

(Node 3 didn't power up until approximately 10:00 AM)

```
> d 5
> GETSED_RESP: { "node": 5, "version": 40, "batteryMv": 3934, "panelMv": 4742, "uptimeSeconds": 58839, "bootCount": 27, "sleepCount": 0, "rxPacketCount": 31, "badRxPacketCount": 0, "badRouteCount": 0, "lastHopRssi": -131}
d 3
> GETSED_RESP: { "node": 3, "version": 39, "batteryMv": 3436, "panelMv": 3016, "uptimeSeconds": 1346, "bootCount": 36, "sleepCount": 10, "rxPacketCount": 25, "badRxPacketCount": 0, "badRouteCount": 0, "lastHopRssi": -69}
```

4/18 12:10 PM after Node 3 feedline re-soldered
```
> d 5
> GETSED_RESP: { "node": 5, "version": 40, "batteryMv": 3892, "panelMv": 4998, "uptimeSeconds": 65481, "bootCount": 27, "sleepCount": 0, "rxPacketCount": 72, "badRxPacketCount": 0, "badRouteCount": 0, "lastHopRssi": -130}
d 3
> GETSED_RESP: { "node": 3, "version": 45, "batteryMv": 3530, "panelMv": 3079, "uptimeSeconds": 1214, "bootCount": 45, "sleepCount": 10, "rxPacketCount": 82, "badRxPacketCount": 0, "badRouteCount": 0, "lastHopRssi": -72}
```

Setting up a simple web server:

    ssh -i Birdhouse-2022-04-16.pem ec2-user@logger.lora-birdhouse.net
    sudo yum install -y nc
    while : ; do ( echo -ne "HTTP/1.1 200 OK\r\n" ; cat index.html; ) | nc -l 8080 ; done

# Todo

- Hourly ping to node 1
- Experimentation with deep sleep wakeup on RxDone
   