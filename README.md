*This project has been created as part of the 42 curriculum by thacharo.*

# NetPractice

## Description

NetPractice is a hands-on introduction to computer networking. It has 10 levels, played in a local web interface. Each level shows a small network that does not work and one or more goals, such as "host A needs to communicate with host B". The task is to fix the editable fields (IP addresses, subnet masks and routing tables) until every goal passes.

The aim is to learn how TCP/IP addressing works in practice: how a subnet mask splits an address into a network part and a host part, how a host reaches other networks through its default gateway, and how switches and routers carry packets between devices. The networks are simulated and the addresses are made up. Nothing touches a real network.

This repository contains the 10 exported configurations, one per level, and this README.

## Instructions

### Requirements

- `bash`
- `python3` (its built-in `http.server` serves the pages)
- A web browser

### Run the training interface

1. Download the archive attached to the project page and extract it:

   ```sh
   tar -xzf net_practice.1.9.tgz
   cd net_practice
   ```

2. Start the interface:

   ```sh
   ./run.sh
   ```

   The script starts a local web server and opens your browser at `http://localhost:<port>`. It uses the first free port from 49152 upward, or 49242 if `ss` is not installed. Press `Ctrl-C` to stop the server.

3. If `run.sh` does not work, start the server yourself and open the page by hand:

   ```sh
   python3 -m http.server 49242
   # then open http://localhost:49242 (any free port works)
   ```

   The pages need a local web server because of browser security rules, so opening `index.html` directly from disk will not work.

### Use the interface

- **Training** tab: enter your intranet login and press **Start!**. The levels are generated from your login, and the moulinette uses the same login to check your files.
- **Evaluation** tab: generates a random configuration, which is the mode used during the defense.

On each level:

1. Read the goals at the top of the page.
2. Edit the unshaded fields. The shaded fields are fixed.
3. Press **Check again**. The log panel at the bottom follows each packet, hop by hop and in both directions, and says where it was dropped (for example `destination does not match any route`).
4. When every goal passes, a **Next level** button appears.

### Export the configurations

Before you press **Next level**, press **Get my config**. The browser downloads `levelN.json`, where N is the level number. Move the file to the root of the repository. Repeat for all 10 levels, always with your own login entered in the Training tab.

## Resources

### Networking concepts studied

#### TCP and IP

**IP (Internet Protocol)** is the layer 3 protocol that gives every network interface an address and carries **packets** from one network to another, hop by hop, through routers. It is *best effort*: each packet is routed on its own, and IP does not promise that packets arrive, arrive only once, or arrive in order. IPv4 is defined in RFC 791 and IPv6 in RFC 8200.

**TCP (Transmission Control Protocol)** is the layer 4 protocol that runs on top of IP and gives two programs a reliable connection. It:

- identifies each program by a **port** (for example 443 for HTTPS, 22 for SSH)
- opens the connection with a three-way handshake: `SYN`, `SYN-ACK`, `ACK`
- numbers the data (sequence numbers), acknowledges what arrived and resends what was lost
- puts the data back in order, and slows down when the receiver or the network is overloaded (flow control and congestion control)

TCP's unit of data is the **segment**, and it is defined in RFC 9293. Its lightweight alternative, **UDP**, has ports but no connection and no delivery guarantee, which suits DNS, video calls and games.

**TCP/IP** is the name of the whole protocol suite the Internet runs on, and of its four-layer model (see the table in the next section). In short, IP decides *where* each packet goes, and TCP makes sure the *whole message* arrives intact.

When a program sends data, each layer wraps it in its own header. This is called **encapsulation**:

```
application data
└─ TCP segment   = TCP header (ports, sequence numbers) + data
   └─ IP packet  = IP header (source and destination IP) + segment
      └─ frame   = Ethernet header (MAC addresses) + packet + trailer
         └─ bits on the cable
```

The receiver removes the headers in reverse order (decapsulation).

NetPractice only simulates the IP part. TCP never appears in the levels: a goal passes when IP packets can reach the destination and come back.

#### OSI layers

The **OSI model** (Open Systems Interconnection, standard ISO/IEC 7498-1) is a reference model that splits network communication into seven layers. Each layer offers a service to the layer above, relies on the layer below, and talks to the same layer on the other machine through its own header. It is used to teach networking and to troubleshoot it one layer at a time: is the cable connected, does the host have a valid IP, is there a route? The Internet itself runs on the simpler TCP/IP model.

| #  | Layer        | Role                                                         | Data unit                      | In NetPractice                       |
|----|--------------|--------------------------------------------------------------|--------------------------------|--------------------------------------|
| 7  | Application  | Services that programs use (HTTP, DNS, SSH)                  | Data                           | —                                    |
| 6  | Presentation | Data format, character encoding, encryption                  | Data                           | —                                    |
| 5  | Session      | Opening, managing and closing sessions                       | Data                           | —                                    |
| 4  | Transport    | Delivery between programs, ports (TCP, UDP)                  | Segment (TCP) / datagram (UDP) | —                                    |
| 3  | Network      | Logical addressing and routing between networks (IP, ICMP)   | Packet                         | IP addresses, masks, routes, routers |
| 2  | Data link    | Delivery within one local network (Ethernet, Wi-Fi, MAC)     | Frame                          | Switches                             |
| 1  | Physical     | Bits as signals on cables, fibre or radio                    | Bit                            | The links drawn in the diagrams      |

To remember the order from layer 1 up: **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way.

The TCP/IP model groups the same functions into four layers:

| TCP/IP layer | OSI layers | Protocols            |
|--------------|------------|----------------------|
| Application  | 5–7        | HTTP, DNS, SSH       |
| Transport    | 4          | TCP, UDP             |
| Internet     | 3          | IP, ICMP             |
| Link         | 1–2        | Ethernet, Wi-Fi, ARP |

NetPractice works almost entirely at layer 3, the Internet layer.

#### TCP/IP addressing

An IPv4 address is 32 bits, written as four octets (`192.168.1.10`). The subnet mask splits it into a **network part**, which every device on the same network shares, and a **host part**, which is unique to each device. Two interfaces can talk to each other directly only if they are on the same network.

These addresses cannot be given to an interface:

- the **network address**, where all host bits are 0 (`192.168.1.0` in `192.168.1.0/24`)
- the **broadcast address**, where all host bits are 1 (`192.168.1.255` in `192.168.1.0/24`)
- anything in the loopback range `127.0.0.0/8`

The private ranges `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16` (RFC 1918) are not routed over the Internet. In levels with an Internet node, any network the Internet must reach needs public addresses.

#### IPv4 vs IPv6

IPv4 has only about 4.3 billion addresses, and IANA handed out its last free blocks in 2011. Private ranges behind NAT (many devices sharing one public address) and CIDR have stretched IPv4 since then, and IPv6 is the long-term fix. The two are not compatible on the wire, so most networks run both side by side ("dual stack").

|                     | IPv4                                                   | IPv6                                                                    |
|---------------------|--------------------------------------------------------|-------------------------------------------------------------------------|
| Address size        | 32 bits                                                | 128 bits                                                                |
| Number of addresses | 2^32 ≈ 4.3 billion                                     | 2^128 ≈ 3.4 × 10^38                                                     |
| Written as          | 4 decimal numbers (0–255) separated by dots            | 8 groups of 4 hex digits separated by colons                           |
| Example             | `192.168.1.10`                                         | `2001:db8::ff00:42:8329`                                                |
| Network part        | Subnet mask or prefix (`255.255.255.0` = `/24`)        | Prefix only; `/64` is the usual size of one subnet                     |
| Broadcast           | Yes (all host bits set to 1)                           | None; multicast replaces it                                            |
| Getting an address  | Manual or DHCP                                         | Manual, DHCPv6, or SLAAC (the device builds its own address from the router's prefix) |
| Private addresses   | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, behind NAT | Unique local `fc00::/7`; NAT is not needed                         |
| Link-local          | `169.254.0.0/16`                                       | `fe80::/10`, present on every interface                                |
| Loopback            | `127.0.0.1` (`127.0.0.0/8`)                            | `::1`                                                                   |
| Header              | 20–60 bytes, with a checksum; routers may fragment     | Fixed 40 bytes, no checksum; only the sender fragments                 |
| Standard            | RFC 791                                                | RFC 8200                                                                |

An IPv6 address can be shortened in two steps (RFC 5952): drop the leading zeros in each group, then replace the longest run of all-zero groups with `::`, which can appear only once per address.

```
2001:0db8:0000:0000:0000:ff00:0042:8329   full form
2001:db8:0:0:0:ff00:42:8329               leading zeros dropped
2001:db8::ff00:42:8329                    zero groups replaced by ::
```

**And in 42's NetPractice?** All 10 levels use IPv4 only, with masks such as `255.255.255.224` on interfaces and prefixes such as `/27` in routes. Most of what the project teaches carries over to IPv6 unchanged: an address is a network prefix plus a host part, subnets must not overlap, and hosts reach other networks through a gateway and a routing table. Only the address size and notation change. What does not carry over is the broadcast address, the dotted-decimal mask, and the private-range-plus-NAT setup.

#### Subnet masks

A mask is a run of 1-bits followed by 0-bits. CIDR notation gives the number of 1-bits, so `255.255.255.224` is `/27`.

| CIDR | Mask            | Block size | Usable hosts |
|------|-----------------|-----------:|-------------:|
| /24  | 255.255.255.0   | 256        | 254          |
| /25  | 255.255.255.128 | 128        | 126          |
| /26  | 255.255.255.192 | 64         | 62           |
| /27  | 255.255.255.224 | 32         | 30           |
| /28  | 255.255.255.240 | 16         | 14           |
| /29  | 255.255.255.248 | 8          | 6            |
| /30  | 255.255.255.252 | 4          | 2            |

- Usable hosts = 2^(32 − prefix) − 2, because the network and broadcast addresses can't be used.
- Network address = IP AND mask. In the octet where the mask is neither 255 nor 0, the block size is 256 minus that octet, and each network starts at a multiple of the block size.

Worked example: `169.177.202.194/27` has a block size of 32, so its network is `169.177.202.192`, its broadcast is `169.177.202.223`, and the usable hosts are `.193` to `.222`.

#### Default gateways

If a destination is not on any of a host's own networks, the host sends the packet to a **gateway**: the router interface on the host's own subnet. In NetPractice, a route is written as `destination => next hop`, and the default route is written as `default` or `0.0.0.0/0`:

```
default => 169.177.202.193
```

- The next hop must be in the same subnet as one of the sender's interfaces. It must also be the exact IP of the router interface at the other end of the link, or the router drops the packet as "not for me".
- A device tries its directly connected networks first and only then its routing table.
- Real routers choose the most specific matching route (longest prefix). The NetPractice simulator uses the **first** matching route in the list, so `default` belongs last.
- Routing has to work in both directions. The reply needs its own route back, and the logs check the reverse path as well as the forward path.

#### Routers and switches

- A **switch** (layer 2) connects devices into one network. It has no IP address and does no routing, so every interface plugged into the same switch must be in the same subnet, with no duplicate addresses.
- A **router** (layer 3) connects different networks. Each of its interfaces sits in its own subnet, those subnets must not overlap, and the router forwards packets between them using its routing table.
- A direct cable between two interfaces, for example from router to router, is a network of its own. A `/30` gives exactly the two usable addresses it needs.

### References

- [RFC 791 — Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 950 — Internet Standard Subnetting Procedure](https://www.rfc-editor.org/rfc/rfc950)
- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 4632 — Classless Inter-domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632)
- [RFC 9293 — Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 8200 — Internet Protocol, Version 6 (IPv6) Specification](https://www.rfc-editor.org/rfc/rfc8200)
- [RFC 4291 — IP Version 6 Addressing Architecture](https://www.rfc-editor.org/rfc/rfc4291)
- [RFC 5952 — A Recommendation for IPv6 Address Text Representation](https://www.rfc-editor.org/rfc/rfc5952)
- [Cisco — IP Addressing and Subnetting for New Users](https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/13788-3.html)
- [Cloudflare Learning — What is the OSI model?](https://www.cloudflare.com/learning/ddos/glossary/open-systems-interconnection-model-osi/)
- Wikipedia: [Internet protocol suite](https://en.wikipedia.org/wiki/Internet_protocol_suite), [Transmission Control Protocol](https://en.wikipedia.org/wiki/Transmission_Control_Protocol), [IPv6](https://en.wikipedia.org/wiki/IPv6), [Subnet](https://en.wikipedia.org/wiki/Subnet), [Classless Inter-Domain Routing](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing), [Default gateway](https://en.wikipedia.org/wiki/Default_gateway), [Network switch](https://en.wikipedia.org/wiki/Network_switch), [Router (computing)](https://en.wikipedia.org/wiki/Router_(computing)), [OSI model](https://en.wikipedia.org/wiki/OSI_model)
- [Python documentation — `http.server`](https://docs.python.org/3/library/http.server.html)

### AI usage

- **Finding resources** Let AI finding the resources about network and go checking by myself, also using it to create a conclusion slide for recap myself understanding
- **The 10 levels:** Using for debugging the output to find the mistake/misconception and find the cause.

## Submission details

- The repository must contain **10 exported configuration files, one per level, at the root**. Each one is exported with **Get my config** while logged in as `thacharo` in the Training tab:

  ```
  .
  ├── README.md
  ├── level1.json
  ├── level2.json
  ├── level3.json
  ├── level4.json
  ├── level5.json
  ├── level6.json
  ├── level7.json
  ├── level8.json
  ├── level9.json
  └── level10.json
  ```
