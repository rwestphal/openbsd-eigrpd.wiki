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

# inet6 (add link-local addresses only)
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

#### Cisco routers
R1:
<pre>
interface FastEthernet0/0
 ip address 172.16.1.1 255.255.255.0
 !
!
</pre>

R2:
<pre>
interface FastEthernet0/0
 ip address 172.16.1.1 255.255.255.0
 !
!
</pre>

R3:
<pre>
interface FastEthernet0/0
 ip address 172.16.1.1 255.255.255.0
 !
!
</pre>

R4:
<pre>
interface FastEthernet0/0
 ip address 172.16.1.1 255.255.255.0
 !
!
</pre>

## Verification - Control Plane

## Verification - Data Plane

## Topology Changes