## Install

eigrpd(8) and eigrpctl(8) are available in the latest OpenBSD snapshots.

## Topology

In this topology ...

![](http://www.inf.ufrgs.br/~rwestphal/files/eigrp.png)

## Configuration

#### OpenBSD
The first step is to enable IPv4/v6 forwarding and set up the interfaces:
<pre>
# sysctl
sysctl net.inet.ip.forwarding=1
sysctl net.inet6.ip6.forwarding=1

# inet
ifconfig em1 10.0.5.9/24
ifconfig em2 10.0.6.9/24
ifconfig em3 10.0.2.9/24
ifconfig em4 10.0.3.9/24
ifconfig em5 172.16.1.9/24
ifconfig em6 192.168.1.1/24
ifconfig em7 192.168.1.2/24

# inet6 (link-local addresses only)
ifconfig em1 inet6 enable
ifconfig em2 inet6 enable
ifconfig em3 inet6 enable
ifconfig em4 inet6 enable
</pre>

Edit /etc/eigrpd.conf:
<pre>
fib-priority-internal 28
fib-priority-external 52
fib-priority-summary 12

maximum-paths 2
variance 4

# default bandwidth (fast ethernet)
bandwidth 100000

address-family ipv4 {
        autonomous-system 1 {
                default-metric 100000 10 255 1 1500
                redistribute ospf

                interface em1 {
                        summary-address 192.168.0.0/22
                }
                interface em2 {
                        summary-address 192.168.0.0/22
                }
                interface em3 {
                        summary-address 192.168.0.0/22
                }
                interface em4 {
                        # 10M Ethernet
                        bandwidth 10000
                        summary-address 192.168.0.0/22
                }
                interface em6 {
                        passive
                }
                interface em7 {
                        passive
                }
        }
}

address-family ipv6 {
        autonomous-system 1 {
                interface em1
                interface em2
                interface em3
                interface em4
        }
}
</pre>

Edit /etc/ospfd.conf
<pre>
area 0.0.0.0 {
        interface em5
}
</pre>

#### Cisco routers
R1:
<pre>
hostname R1
!
ipv6 unicast-routing

interface FastEthernet0/0
 ip address 10.0.2.1 255.255.255.0
 ipv6 enable
 ipv6 eigrp 1
 !
!
interface FastEthernet1/0
 ip address 10.0.1.1 255.255.255.0
 ipv6 enable
 ipv6 eigrp 1
 !
!
router eigrp 1
 network 10.0.1.1 0.0.0.0
 network 10.0.2.1 0.0.0.0
!
ipv6 router eigrp 1
!
</pre>

R2:
<pre>
hostname R2
!
ipv6 unicast-routing
!
interface FastEthernet0/0
 bandwidth 10000
 ip address 10.0.3.2 255.255.255.0
 ipv6 enable
 ipv6 eigrp 1
 !
!
interface FastEthernet1/0
 ip address 10.0.1.2 255.255.255.0
 ipv6 enable
 ipv6 eigrp 1
 !        
!
interface FastEthernet1/1
 ip address 10.0.7.2 255.255.255.0
 ipv6 address 5000::2/64
 ipv6 enable
 ipv6 eigrp 1
 !
!
interface Serial3/0
 ip address 10.0.4.2 255.255.255.0
 ipv6 enable
 ipv6 eigrp 1
 !
!
router eigrp 1
 network 10.0.1.2 0.0.0.0
 network 10.0.3.2 0.0.0.0
 network 10.0.4.2 0.0.0.0
 network 10.0.7.2 0.0.0.0
 passive-interface FastEthernet1/1
!
ipv6 router eigrp 1
 passive-interface FastEthernet1/1
!
</pre>

R3:
<pre>
hostname R3
!
ipv6 unicast-routing
!
interface FastEthernet0/0
 ip address 10.0.5.3 255.255.255.0
 ipv6 enable
 ipv6 eigrp 1
 !
!
interface FastEthernet1/0
 ip address 10.0.6.3 255.255.255.0
 ipv6 enable
 ipv6 eigrp 1
 !
!         
interface FastEthernet1/1
 ip address 10.0.8.3 255.255.255.0
 ipv6 address 6000::3/64
 ipv6 enable
 !
!
interface Serial2/0
 ip address 10.0.4.3 255.255.255.0
 ipv6 enable
 ipv6 eigrp 1
 !
!
router eigrp 1
 default-metric 100000 10 255 1 1500
 network 10.0.4.3 0.0.0.0
 network 10.0.5.3 0.0.0.0
 network 10.0.6.3 0.0.0.0
 redistribute connected
!
ipv6 router eigrp 1
 redistribute connected
 default-metric 100000 10 255 1 1500
!
</pre>

R4:
<pre>
hostname R4
!
interface FastEthernet0/0
 ip address 172.16.1.4 255.255.255.0
 !
!
interface FastEthernet1/0
 ip address 172.16.100.4 255.255.255.0
 !
!
router ospf 1
 network 172.16.1.4 0.0.0.0 area 0
 network 172.16.100.4 0.0.0.0 area 0
!
</pre>

## Verification - Control Plane
<pre>
$ eigrpctl show interface
AF   AS    Interface   Address            Linkstate  Uptime    nc
ipv4 1     em1         10.0.5.9/24        unknown    00:09:49   1
ipv4 1     em2         10.0.6.9/24        unknown    00:09:49   1
ipv4 1     em3         10.0.2.9/24        unknown    00:09:49   1
ipv4 1     em4         10.0.3.9/24        unknown    00:09:49   1
ipv4 1     em6         192.168.1.1/24     unknown    00:09:49   0
ipv4 1     em7         192.168.1.2/24     unknown    00:09:49   0
ipv6 1     em1         fe80::a00:27ff:fe06:47c/64
                                          unknown    00:09:49   1
ipv6 1     em2         fe80::a00:27ff:fe82:88b5/64
                                          unknown    00:09:49   1
ipv6 1     em3         fe80::a00:27ff:fefd:e3ff/64
                                          unknown    00:09:49   1
ipv6 1     em4         fe80::a00:27ff:fe4b:7d79/64
                                          unknown    00:09:49   1
</pre>

<pre>
$ eigrpctl show neighbor 
AF   AS    Address            Iface       Holdtime     Uptime
ipv4 1     10.0.5.3           em1         15         00:10:56
ipv4 1     10.0.6.3           em2         15         00:10:53
ipv4 1     10.0.2.1           em3         15         00:10:55
ipv4 1     10.0.3.2           em4         15         00:10:55
ipv6 1     fe80::c803:50ff:fe6d:0
                              em1         15         00:10:56
ipv6 1     fe80::c803:50ff:fe6d:1c
                              em2         15         00:10:54
ipv6 1     fe80::c801:50ff:fe4e:0
                              em3         15         00:10:54
ipv6 1     fe80::c802:50ff:fe5d:0
                              em4         15         00:10:56
</pre>

<pre>
$ eigrpctl show neighbor family ipv4
AF   AS    Address            Iface       Holdtime     Uptime
ipv4 1     10.0.5.3           em1         15         00:11:00
ipv4 1     10.0.6.3           em2         15         00:10:57
ipv4 1     10.0.2.1           em3         15         00:10:59
ipv4 1     10.0.3.2           em4         15         00:10:59
</pre>

<pre>
$ eigrpctl show topology
  AF   AS    Destination        Nexthop         Interface    Distance
S ipv4 1     10.0.1.0/24        10.0.2.1        em3          30720/28160
F ipv4 1     10.0.1.0/24        10.0.3.2        em4          261120/28160
S ipv4 1     10.0.2.0/24        Connected       em3          28160/-
S ipv4 1     10.0.3.0/24        Connected       em4          258560/-
S ipv4 1     10.0.4.0/24        10.0.5.3        em1          2172416/2169856
F ipv4 1     10.0.4.0/24        10.0.3.2        em4          2172416/2169856
F ipv4 1     10.0.4.0/24        10.0.6.3        em2          2172416/2169856
S ipv4 1     10.0.5.0/24        Connected       em1          28160/-
S ipv4 1     10.0.6.0/24        Connected       em2          28160/-
S ipv4 1     10.0.7.0/24        10.0.2.1        em3          33280/30720
F ipv4 1     10.0.7.0/24        10.0.3.2        em4          261120/28160
S ipv4 1     10.0.8.0/24        10.0.6.3        em2          30720/28160
F ipv4 1     10.0.8.0/24        10.0.5.3        em1          30720/28160
S ipv4 1     172.16.100.0/24    Connected       redistribute 28160/-
S ipv4 1     192.168.0.0/22     Connected       summary      28160/-
S ipv4 1     192.168.1.0/24     Connected       em7          28160/-
F ipv4 1     192.168.1.0/24     Connected       em6          28160/-
S ipv6 1     5000::/64          fe80::c802:50ff:fe5d:0
                                                em4          30720/28160
S ipv6 1     6000::/64          fe80::c803:50ff:fe6d:1c
                                                em2          30720/28160
F ipv6 1     6000::/64          fe80::c803:50ff:fe6d:0
                                                em1          30720/28160
</pre>

<pre>
$ eigrpctl show topology all
  AF   AS    Destination        Nexthop         Interface    Distance
S ipv4 1     10.0.1.0/24        10.0.2.1        em3          30720/28160
F ipv4 1     10.0.1.0/24        10.0.3.2        em4          261120/28160
S ipv4 1     10.0.2.0/24        Connected       em3          28160/-
  ipv4 1     10.0.2.0/24        10.0.3.2        em4          263680/30720
S ipv4 1     10.0.3.0/24        Connected       em4          258560/-
S ipv4 1     10.0.4.0/24        10.0.5.3        em1          2172416/2169856
  ipv4 1     10.0.4.0/24        10.0.2.1        em3          2174976/2172416
F ipv4 1     10.0.4.0/24        10.0.3.2        em4          2172416/2169856
F ipv4 1     10.0.4.0/24        10.0.6.3        em2          2172416/2169856
S ipv4 1     10.0.5.0/24        Connected       em1          28160/-
  ipv4 1     10.0.5.0/24        10.0.3.2        em4          266240/33280
  ipv4 1     10.0.5.0/24        10.0.6.3        em2          30720/28160
S ipv4 1     10.0.6.0/24        Connected       em2          28160/-
  ipv4 1     10.0.6.0/24        10.0.5.3        em1          30720/28160
  ipv4 1     10.0.6.0/24        10.0.3.2        em4          266240/33280
S ipv4 1     10.0.7.0/24        10.0.2.1        em3          33280/30720
F ipv4 1     10.0.7.0/24        10.0.3.2        em4          261120/28160
S ipv4 1     10.0.8.0/24        10.0.6.3        em2          30720/28160
F ipv4 1     10.0.8.0/24        10.0.5.3        em1          30720/28160
  ipv4 1     10.0.8.0/24        10.0.3.2        em4          268800/35840
S ipv4 1     172.16.100.0/24    Connected       redistribute 28160/-
  ipv4 1     172.16.100.0/24    10.0.3.2        em4          266240/33280
S ipv4 1     192.168.0.0/22     Connected       summary      28160/-
  ipv4 1     192.168.0.0/22     10.0.3.2        em4          266240/33280
S ipv4 1     192.168.1.0/24     Connected       em7          28160/-
F ipv4 1     192.168.1.0/24     Connected       em6          28160/-
S ipv6 1     5000::/64          fe80::c802:50ff:fe5d:0
                                                em4          30720/28160
  ipv6 1     5000::/64          fe80::c801:50ff:fe4e:0
                                                em3          33280/30720
S ipv6 1     6000::/64          fe80::c803:50ff:fe6d:1c
                                                em2          30720/28160
F ipv6 1     6000::/64          fe80::c803:50ff:fe6d:0
                                                em1          30720/28160
  ipv6 1     6000::/64          fe80::c802:50ff:fe5d:0
                                                em4          40960/38400
</pre>

<pre>
$ eigrpctl show topology 10.0.7.0/24
Network 10.0.7.0/24
Autonomous System 1, Address Family ipv4
DUAL State: Passive, Feasible Distance: 33280
Routes:
  Interface em3 - Neighbor 10.0.2.1
    Distance: 33280, Reported Distance: 30720, route is Internal
    Vector metric:
      Minimum bandwidth is 100000 Kbit
      Total delay is 300 microseconds
      Reliability is 255/255
      Load is 1/255
      Minimum MTU is 1500
      Hop count is 2

  Interface em4 - Neighbor 10.0.3.2
    Distance: 261120, Reported Distance: 28160, route is Internal
    Vector metric:
      Minimum bandwidth is 10000 Kbit
      Total delay is 200 microseconds
      Reliability is 255/255
      Load is 1/255
      Minimum MTU is 1500
      Hop count is 1
</pre>

<pre>
$ eigrpctl show topology 10.0.4.0/24
Network 10.0.4.0/24
Autonomous System 1, Address Family ipv4
DUAL State: Passive, Feasible Distance: 2172416
Routes:
  Interface em1 - Neighbor 10.0.5.3
    Distance: 2172416, Reported Distance: 2169856, route is Internal
    Vector metric:
      Minimum bandwidth is 1544 Kbit
      Total delay is 20100 microseconds
      Reliability is 255/255
      Load is 1/255
      Minimum MTU is 1500
      Hop count is 1

  Interface em4 - Neighbor 10.0.3.2
    Distance: 2172416, Reported Distance: 2169856, route is Internal
    Vector metric:
      Minimum bandwidth is 1544 Kbit
      Total delay is 20100 microseconds
      Reliability is 255/255
      Load is 1/255
      Minimum MTU is 1500
      Hop count is 1

  Interface em2 - Neighbor 10.0.6.3
    Distance: 2172416, Reported Distance: 2169856, route is Internal
    Vector metric:
      Minimum bandwidth is 1544 Kbit
      Total delay is 20100 microseconds
      Reliability is 255/255
      Load is 1/255
      Minimum MTU is 1500
      Hop count is 1
</pre>

<pre>
$ eigrpctl show topology 6000::/64   
Network 6000::/64
Autonomous System 1, Address Family ipv6
DUAL State: Passive, Feasible Distance: 30720
Routes:
  Interface em2 - Neighbor fe80::c803:50ff:fe6d:1c
    Distance: 30720, Reported Distance: 28160, route is External
    Vector metric:
      Minimum bandwidth is 100000 Kbit
      Total delay is 200 microseconds
      Reliability is 255/255
      Load is 1/255
      Minimum MTU is 1500
      Hop count is 1
    External data:
      Originating router is 10.0.6.3
      AS number of route is 0
      External protocol is Connected
      External metric is 0
      Administrator tag is 0

  Interface em1 - Neighbor fe80::c803:50ff:fe6d:0
    Distance: 30720, Reported Distance: 28160, route is External
    Vector metric:
      Minimum bandwidth is 100000 Kbit
      Total delay is 200 microseconds
      Reliability is 255/255
      Load is 1/255
      Minimum MTU is 1500
      Hop count is 1
    External data:
      Originating router is 10.0.6.3
      AS number of route is 0
      External protocol is Connected
      External metric is 0
      Administrator tag is 0
</pre>

## Verification - Data Plane
<pre>
$ eigrpctl show fib family ipv4 eigrp
flags: * = valid, D = EIGRP, C = Connected, S = Static
Flags  Prio Destination          Nexthop          
*D       28 10.0.1.0/24          10.0.2.1
*D       28 10.0.4.0/24          10.0.5.3
*D       28 10.0.4.0/24          10.0.2.1
*D       28 10.0.7.0/24          10.0.2.1
*D EX    52 10.0.8.0/24          10.0.6.3
*D EX    52 10.0.8.0/24          10.0.5.3
</pre>

<pre>
$ eigrpctl show fib family ipv6 eigrp
flags: * = valid, D = EIGRP, C = Connected, S = Static
Flags  Prio Destination          Nexthop          
*D       28 5000::/64            fe80::c802:50ff:fe5d:0%em4
*D       28 5000::/64            fe80::c801:50ff:fe4e:0%em3
*D EX    52 6000::/64            fe80::c803:50ff:fe6d:1c%em2
*D EX    52 6000::/64            fe80::c803:50ff:fe6d:0%em1
</pre>

<pre>
$ ping -c 1 10.0.7.2
PING 10.0.7.2 (10.0.7.2): 56 data bytes
64 bytes from 10.0.7.2: icmp_seq=0 ttl=254 time=10.596 ms
--- 10.0.7.2 ping statistics ---
1 packets transmitted, 1 packets received, 0.0% packet loss
round-trip min/avg/max/std-dev = 10.596/10.596/10.596/0.000 ms
</pre>

<pre>
$ ping6 -c 1 5000::2
PING6(72=40+8+24 bytes) fe80::a00:27ff:fe4b:7d79%em4 --> 5000::2
32 bytes from 5000::2, icmp_seq=0 hlim=64 time=10.818 ms

--- 5000::2 ping6 statistics ---
1 packets transmitted, 1 packets received, 0.0% packet loss
round-trip min/avg/max/std-dev = 10.818/10.818/10.818/0.000 ms
</pre>

## Verification - Topology Changes

<pre>
$ eigrpctl show topology 10.0.1.0/24
Network 10.0.1.0/24
Autonomous System 1, Address Family ipv4
DUAL State: Passive, Feasible Distance: 30720
Routes:
  Interface em4 - Neighbor 10.0.3.2
    Distance: 261120, Reported Distance: 28160, route is Internal
    Vector metric:
      Minimum bandwidth is 10000 Kbit
      Total delay is 200 microseconds
      Reliability is 255/255
      Load is 1/255
      Minimum MTU is 1500
      Hop count is 1

  Interface em3 - Neighbor 10.0.2.1
    Distance: 30720, Reported Distance: 28160, route is Internal
    Vector metric:
      Minimum bandwidth is 100000 Kbit
      Total delay is 200 microseconds
      Reliability is 255/255
      Load is 1/255
      Minimum MTU is 1500
      Hop count is 1

$ route -n show -inet | grep "10.0.1/24"
10.0.1/24          10.0.2.1           UG         0        0     -    28 em3
$ ifconfig em3 down
$ eigrpctl show topology 10.0.1.0/24
Network 10.0.1.0/24
Autonomous System 1, Address Family ipv4
DUAL State: Passive, Feasible Distance: 261120
Routes:
  Interface em4 - Neighbor 10.0.3.2
    Distance: 261120, Reported Distance: 28160, route is Internal
    Vector metric:
      Minimum bandwidth is 10000 Kbit
      Total delay is 200 microseconds
      Reliability is 255/255
      Load is 1/255
      Minimum MTU is 1500
      Hop count is 1

$ route -n show -inet | grep "10.0.1/24"
10.0.1/24          10.0.3.2           UG         0        0     -    28 em4
</pre>

<pre>
# ifconfig em1 down
# ifconfig em2 down
$ eigrpctl show neighbor
AF   AS    Address            Iface       Holdtime     Uptime
ipv4 1     10.0.3.2           em4         15         01:04:10
ipv6 1     fe80::c802:50ff:fe5d:0
                              em4         15         01:04:11

$ eigrpctl show topology
  AF   AS    Destination        Nexthop         Interface    Distance
S ipv4 1     10.0.1.0/24        10.0.3.2        em4          261120/28160
S ipv4 1     10.0.2.0/24        10.0.3.2        em4          263680/30720
S ipv4 1     10.0.3.0/24        Connected       em4          258560/-
S ipv4 1     10.0.4.0/24        10.0.3.2        em4          2172416/2169856
S ipv4 1     10.0.5.0/24        10.0.3.2        em4          2174976/2172416
S ipv4 1     10.0.6.0/24        10.0.3.2        em4          2174976/2172416
S ipv4 1     10.0.7.0/24        10.0.3.2        em4          261120/28160
S ipv4 1     10.0.8.0/24        10.0.3.2        em4          2174976/2172416
S ipv4 1     172.16.100.0/24    Connected       redistribute 28160/-
S ipv4 1     192.168.0.0/22     Connected       summary      28160/-
S ipv4 1     192.168.1.0/24     Connected       em7          28160/-
F ipv4 1     192.168.1.0/24     Connected       em6          28160/-
S ipv6 1     5000::/64          fe80::c802:50ff:fe5d:0
                                                em4          30720/28160
S ipv6 1     6000::/64          fe80::c802:50ff:fe5d:0
                                                em4          2174976/2172416

$ eigrpctl show fib eigrp
flags: * = valid, D = EIGRP, C = Connected, S = Static
Flags  Prio Destination          Nexthop          
*D       28 10.0.1.0/24          10.0.3.2
*D       28 10.0.2.0/24          10.0.3.2
*D       28 10.0.4.0/24          10.0.3.2
*D       28 10.0.5.0/24          10.0.3.2
*D       28 10.0.6.0/24          10.0.3.2
*D       28 10.0.7.0/24          10.0.3.2
*D EX    52 10.0.8.0/24          10.0.3.2
*D       28 5000::/64            fe80::c802:50ff:fe5d:0%em4
*D EX    52 6000::/64            fe80::c802:50ff:fe5d:0%em4
</pre>