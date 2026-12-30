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

Sending a big file over a network is like mailing a book by post, one page per envelope. Two protocols share the work:

- **IP (Internet Protocol)** is the postal service. It writes the sender's address and the receiver's address on every envelope (a **packet**) and passes it from router to router until it reaches the right machine. Each packet travels on its own, and IP makes no promises: a packet can get lost, arrive twice, or arrive after the one sent behind it.
- **TCP (Transmission Control Protocol)** works on top of IP and fixes those problems. It numbers the pages (these are called **sequence numbers**), the receiver confirms which pages it got, and TCP sends again any page that went missing. At the end it puts the pages back in order, so the program on the other side gets the whole book exactly as it was sent.

|                 | IP                                                  | TCP                                                                     |
|-----------------|-----------------------------------------------------|-------------------------------------------------------------------------|
| Job             | Bring each packet to the right **machine**          | Bring the whole message to the right **program**, complete and in order |
| Address it uses | IP address, e.g. `192.168.1.10`                     | Port number, e.g. `443` (HTTPS) or `22` (SSH)                           |
| Reliable?       | No: packets can be lost, duplicated or out of order | Yes: it numbers the data, confirms it arrived and resends what was lost |
| OSI layer       | 3, Network                                          | 4, Transport                                                            |
| Unit of data    | Packet                                              | Segment                                                                 |
| Standard        | RFC 791 (IPv4), RFC 8200 (IPv6)                     | RFC 9293                                                                |

**TCP/IP** is the name for the whole family of protocols the Internet uses, and for its four-layer model (see the table in the next section).

Before data leaves a machine, each layer adds its own **header**: a label with the information that layer needs, like putting a letter in an envelope and the envelope in a box. This is called **encapsulation**:

```
application data
└─ TCP segment   = TCP header (ports, sequence numbers) + data
   └─ IP packet  = IP header (source and destination IP) + segment
      └─ frame   = Ethernet header (MAC addresses) + packet + trailer
         └─ bits on the cable
```

The receiving machine opens them in reverse order (decapsulation).

NetPractice only works with the IP part: addresses, masks and routes. TCP and ports never appear in the levels. A goal passes when packets can travel from one host to the other and back.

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

#### CIDR

**CIDR (Classless Inter-Domain Routing, RFC 4632)** is how IPv4 addresses are divided into networks today. It gives a short way to write a network, and it lets a network be any power-of-two size.

**Reading the notation.** `192.168.1.0/24` means "the network that starts at `192.168.1.0`, whose first 24 bits are the network part". The number after the slash is the **prefix length**: how many bits, counted from the left, are the same for every address in the network. The remaining bits are free for hosts.

```
192.168.1.0/24  =  11000000.10101000.00000001 . 00000000
                   └─── 24 network bits ───┘   └ 8 host bits ┘

8 host bits → 2^8 = 256 addresses: 192.168.1.0 to 192.168.1.255
```

An address belongs to the network if its first 24 bits match. `192.168.1.77` is inside, and `192.168.2.77` is not.

**Prefix and mask are the same information.** `/24` means 24 ones followed by 8 zeros, which is the mask `255.255.255.0`. To turn any prefix into a mask, write the ones, fill up to 32 bits with zeros, and convert each group of 8 bits to decimal:

```
/27  =  11111111.11111111.11111111.11100000
     =    255   .  255   .  255   .  224
```

Each extra bit in the prefix halves the network: a `/24` has 256 addresses, a `/25` has 128, a `/26` has 64, and so on. **Bigger prefix, smaller network.**

**Why "classless"?** Before CIDR (1993), the first number of an address decided the size of its network:

| Class | First octet | Fixed mask              | Addresses per network |
|-------|-------------|-------------------------|----------------------:|
| A     | 0–127       | `/8` (255.0.0.0)        | 16,777,216            |
| B     | 128–191     | `/16` (255.255.0.0)     | 65,536                |
| C     | 192–223     | `/24` (255.255.255.0)   | 256                   |

There were no sizes in between. An organization that needed 300 addresses got a class B with 65,536 and wasted the rest. CIDR removed the classes, so a network can be any size from `/0` to `/32`, and that organization can get a `/23` (512 addresses) instead. This slowed down the IPv4 address shortage.

**One route for many networks.** Because a prefix can have any length, a router can cover several neighbouring networks with one shorter prefix. This is called route **summarization** (or aggregation), and it keeps routing tables small:

```
192.168.0.0/24
192.168.1.0/24    →    one route: 192.168.0.0/22
192.168.2.0/24         (192.168.0.0 to 192.168.3.255)
192.168.3.0/24
```

In NetPractice you write routes in CIDR notation. In level 10, for example, the single Internet route `169.177.192.0/18` (`169.177.192.0` to `169.177.255.255`) covers all the smaller `169.177.202.x` subnets of the level. The shortest prefix of all, `0.0.0.0/0`, matches every address: that is the default route.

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

An **RFC** (Request for Comments) is an official, numbered document that defines an Internet protocol or rule, mostly written by the IETF (Internet Engineering Task Force). Once published, an RFC never changes: a new RFC updates or replaces it instead.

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
