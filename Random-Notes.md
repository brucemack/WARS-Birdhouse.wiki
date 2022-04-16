2022-04-16 08:27 Node 3

> GETSED_RESP: { "version": 37, "batteryMv": 3411, "panelMv": 3881, "uptimeSeconds": 232, "bootCount": 21, "sleepCount": 3, "rxPacketCount": 3, "badRxPacketCount": 0, "wrongNodeRxPacketCount": 0, "badRouteCount": 0}

2022-04-16 08:47 Node 5

> GETSED_RESP: { "version": 37, "batteryMv": 3686, "panelMv": 3364, "uptimeSeconds": 51718, "bootCount": 15, "sleepCount": 0, "rxPacketCount": 41, "badRxPacketCount": 0, "wrongNodeRxPacketCount": 134, "badRouteCount": 0}

Setting up a simple web server:

    ssh -i Birdhouse-2022-04-16.pem ec2-user@logger.lora-birdhouse.net
    sudo yum install -y nc
    while : ; do ( echo -ne "HTTP/1.1 200 OK\r\n" ; cat index.html; ) | nc -l 8080 ; done


   