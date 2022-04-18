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





Setting up a simple web server:

    ssh -i Birdhouse-2022-04-16.pem ec2-user@logger.lora-birdhouse.net
    sudo yum install -y nc
    while : ; do ( echo -ne "HTTP/1.1 200 OK\r\n" ; cat index.html; ) | nc -l 8080 ; done

# Todo

- Hourly ping to node 1
- Experimentation with deep sleep wakeup on RxDone
   