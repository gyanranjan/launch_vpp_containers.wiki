Welcome to the launch_vpp_containers wiki!

## What does the script do ?
Launches given numbers of docker instance with veth pairs connected to VPP. 
The containers are pingable over L3 via VPP.

## How to use it ?
**sudo launch_vpp_containers.sh**


**docker ps **
CONTAINER ID        IMAGE                      COMMAND             CREATED             STATUS              PORTS               NAMES
3b488576cf5d        granjan/ubuntu-net-ready   "/bin/bash"         7 hours ago         Up 7 hours                              sity_1
83bbc3a171c1        granjan/ubuntu-net-ready   "/bin/bash"         7 hours ago         Up 7 hours                              sity_0

**docker exec -it sity_0 bash**

**docker exec -it sity_1 bash**

**sudo vppctl**
**trace add af-packet-input 100**

**show trace  **               
Limiting display to 50 packets. To display more specify max.
------------------- Start of thread 0 vpp_main -------------------
Packet 1

06:43:55:497260: af-packet-input
  af_packet: hw_if_index 2 next-index 4
    tpacket2_hdr:
      status 0x20000001 len 98 snaplen 98 mac 66 net 80
      sec 0x5c6b2ac3 nsec 0x53eb812 vlan 0 vlan_tpid 0
06:43:55:497278: ethernet-input
  IP4: ca:f9:f4:30:6c:96 -> 02:fe:23:06:3a:47
06:43:55:497285: ip4-input
  ICMP: 181.1.0.2 -> 181.1.1.2
    tos 0x00, ttl 64, length 84, checksum 0x01ce
    fragment id 0xcdd4, flags DONT_FRAGMENT
  ICMP echo_request checksum 0x1700
06:43:55:497296: ip4-lookup
  fib 0 dpo-idx 5 flow hash: 0x00000000
  ICMP: 181.1.0.2 -> 181.1.1.2
    tos 0x00, ttl 64, length 84, checksum 0x01ce
    fragment id 0xcdd4, flags DONT_FRAGMENT
  ICMP echo_request checksum 0x1700
06:43:55:497304: ip4-rewrite
  tx_sw_if_index 4 dpo-idx 5 : ipv4 via 181.1.1.2 host-sity11: mtu:9000 8e7de3158e4e02fee2e5a9430800 flow hash: 0x00000000
  00000000: 8e7de3158e4e02fee2e5a943080045000054cdd440003f0102ceb5010002b501
  00000020: 01020800170000185436c32a6b5c000000009e570100000000001011
06:43:55:497307: host-sity11-output
  host-sity11
  IP4: 02:fe:e2:e5:a9:43 -> 8e:7d:e3:15:8e:4e
  ICMP: 181.1.0.2 -> 181.1.1.2
    tos 0x00, ttl 63, length 84, checksum 0x02ce
    fragment id 0xcdd4, flags DONT_FRAGMENT
  ICMP echo_request checksum 0x1700



