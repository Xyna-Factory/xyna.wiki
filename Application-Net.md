

Here are some examples how the XMOM-classes and services of the Xyna Net application can be used.

## base.net.IPv4

### Convert To IPv6
* Input: base.net.IPv4
  * Address = "255.15.240.241"
* Output: base.net.IPv6
  * Address = "2002:ff0f:f0f1::"

### get As Long
* Input: base.net.IPv4
  * Address = "0.0.1.10"
* Output: 266

### Get Previous IP
* Input: base.net.IPv4
  * Address = "255.15.240.241"
* Output: base.net.IPv4
  * Address = "255.15.240.240"

### Get Subsequent IP
* Input: base.net.IPv4
  * Address = "255.15.240.241"
* Output: base.net.IPv4
  * Address = "255.15.240.242"

### Get With Offset
* Input: base.net.IPv4
  * Address = "255.15.240.241"
* Input: base.net.IPv4
  * Address = "0.1.2.3"
* Output: base.net.IPv4
  * Address = "255.16.242.244"

### Is Broadcast Address (Example 1)
* Input: base.net.IPv4
  * Address = "0.255.0.255"
* Input: base.net.IPv4Netmask
  * Mask = "255.255.255.0"
* Output: true

### Is Broadcast Address (Example 2)
* Input: base.net.IPv4
  * Address = "0.255.0.10"
* Input: base.net.IPv4Netmask
  * Mask = "255.255.255.0"
* Output: false

### Is Gateway Address (Example 1)
* Input: base.net.IPv4
  * Address = "0.255.0.1"
* Input: base.net.IPv4Netmask
  * Mask = "255.255.255.0"
* Output: true

### Is Gateway Address (Example 2)
* Input: base.net.IPv4
  * Address = "0.255.0.10"
* Input: base.net.IPv4Netmask
  * Mask = "255.255.255.0"
* Output: false

### Is Link Local
* Input: base.net.IPv4
  * Address = "169.254.0.10"
* Output: true

### Is Local Loopback
* Input: base.net.IPv4
  * Address = "127.10.10.10"
* Output: true

### Is Multicast
* Input: base.net.IPv4
  * Address = "224.10.10.10"
* Output: true

### Is Network Address (Example 1)
* Input: base.net.IPv4
  * Address = "0.255.0.0"
* Input: base.net.IPv4Netmask
  * Mask = "255.255.255.0"
* Output: true

### Is Network Address (Example 2)
* Input: base.net.IPv4
  * Address = "0.255.0.10"
* Input: base.net.IPv4Netmask
  * Mask = "255.255.255.0"
* Output: false

### Is Private
* Input: base.net.IPv4
  * Address = "172.16.10.10"
* Output: true


### To Zero Padding Decimal Representation
* Input: base.net.IPv4
  * Address = "172.16.10.10"
* Output: "172.016.010.010"


## base.net.IPv4Netmask

### Prefix Length
* Input: base.net.IPv4Netmask
  * Mask = "255.255.255.248"
* Output: 29


## base.net.IPv4Subnet

### All IPs in Subnet
* Input: base.net.IPv4Subnet
  * Network.Address = "10.11.12.0"
  * Mask.Mask = "255.255.255.252"
* Output: List of base.net.IPv4
  * [0].Address = "10.11.12.1"
  * [1].Address = "10.11.12.2"

### Broadcast Address
* Input: base.net.IPv4Subnet
  * Network.Address = "10.11.12.0"
  * Mask.Mask = "255.255.255.252"
* Output: base.net.IPv4
  * Address = "10.11.12.3"

### Gateway Address
* Input: base.net.IPv4Subnet
  * Network.Address = "10.11.12.0"
  * Mask.Mask = "255.255.255.252"
* Output: base.net.IPv4
  * Address = "10.11.12.1"

### IP within Subnet (Example 1)
* Input: base.net.IPv4Subnet
  * Network.Address = "10.11.12.0"
  * Mask.Mask = "255.255.255.252"
* Input: base.net.IPv4
  * Address = "10.11.12.0"
* Output: true

### IP within Subnet (Example 2)
* Input: base.net.IPv4Subnet
  * Network.Address = "10.11.12.0"
  * Mask.Mask = "255.255.255.252"
* Input: base.net.IPv4
  * Address = "10.11.12.4"
* Output: false

### Next Free IP
* Input: base.net.IPv4Subnet
  * Network.Address = "10.11.12.0"
  * Mask.Mask = "255.255.255.252"
* Input: List of base.net.IPv4
  * [0].Address = "10.11.12.1"
* Output: base.net.IPv4
  * Address = "10.11.12.2"

### To Wildcard Mask
* Input: base.net.IPv4Subnet
  * Network.Address = "10.11.12.0"
  * Mask.Mask = "255.255.255.252"
* Output: base.net.IPv4
  * Address = "0.0.0.3"


## base.net.IPv6

### Is 6 To 4 Address
* Input: base.net.IPv6
  * Address = "2002::"
* Output: true  

### Is Unique Local Address
* Input: base.net.IPv6
  * Address = "fd00::"
* Output: true  

### Is Unique Local Unicast
* Input: base.net.IPv6
  * Address = "fc00::"
* Output: true  

### Is Unspecified Address
* Input: base.net.IPv6
  * Address = "::"
* Output: true  


### To Full Hex Representation
* Input: base.net.IPv6
  * Address = "2002:ff:ffff:ffff:ffff:ffff:ffff:ffff"
* Output: "2002:00ff:ffff:ffff:ffff:ffff:ffff:ffff"

### To Short Hex Representation
* Input: base.net.IPv6
  * Address = "0001:0002:0003:0004:0005:0006:0007:0008"
* Output: "1:2:3:4:5:6:7:8"


## base.net.IPv6Netmask

### Slashed Prefix Length
* Input: base.net.IPv6Netmask
  * Mask = "24"
* Output: "/24"

## base.net.IPv6Subnet

### Broadcast Address
* Input: base.net.IPv6Subnet
  * Mask.Mask = "24"
  * Network.Address = "1::"
* Output: base.net.IPv6
  * Address = "1:ff:ffff:ffff:ffff:ffff:ffff:ffff"


## base.net.MACAddress

### Dot Separated
* Input: base.net.MACAddress
  * Address = "12:34:56:ab:cd:ef"
* Output = "1234.56ab.cdef"

### Hyphen Separated
* Input: base.net.MACAddress
  * Address = "12:34:56:ab:cd:ef"
* Output = "12-34-56-ab-cd-ef"
