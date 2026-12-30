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

#### TCP/IP addressing

An IPv4 address is 32 bits, written as four octets (`192.168.1.10`). The subnet mask splits it into a **network part**, which every device on the same network shares, and a **host part**, which is unique to each device. Two interfaces can talk to each other directly only if they are on the same network.

These addresses cannot be given to an interface:

- the **network address**, where all host bits are 0 (`192.168.1.0` in `192.168.1.0/24`)
- the **broadcast address**, where all host bits are 1 (`192.168.1.255` in `192.168.1.0/24`)
- anything in the loopback range `127.0.0.0/8`

The private ranges `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16` (RFC 1918) are not routed over the Internet. In levels with an Internet node, any network the Internet must reach needs public addresses.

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

#### OSI layers

| #  | Layer        | Role                                              | In NetPractice                         |
|----|--------------|---------------------------------------------------|----------------------------------------|
| 7  | Application  | Services that programs use (HTTP, DNS)            | —                                      |
| 6  | Presentation | Data format, encoding, encryption                 | —                                      |
| 5  | Session      | Opening, managing and closing sessions            | —                                      |
| 4  | Transport    | End-to-end delivery, ports (TCP, UDP)             | —                                      |
| 3  | Network      | Logical addressing and routing (IP)               | IP addresses, masks, routes, routers   |
| 2  | Data link    | Delivery within one local network (Ethernet, MAC) | Switches                               |
| 1  | Physical     | Bits on cables or radio                           | The links drawn in the diagrams        |

NetPractice works almost entirely at layer 3. The TCP/IP model groups the same functions into four layers: Link (1–2), Internet (3), Transport (4) and Application (5–7).

### References

- [RFC 791 — Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 950 — Internet Standard Subnetting Procedure](https://www.rfc-editor.org/rfc/rfc950)
- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 4632 — Classless Inter-domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632)
- [Cisco — IP Addressing and Subnetting for New Users](https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/13788-3.html)
- [Cloudflare Learning — What is the OSI model?](https://www.cloudflare.com/learning/ddos/glossary/open-systems-interconnection-model-osi/)
- Wikipedia: [Subnet](https://en.wikipedia.org/wiki/Subnet), [Classless Inter-Domain Routing](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing), [Default gateway](https://en.wikipedia.org/wiki/Default_gateway), [Network switch](https://en.wikipedia.org/wiki/Network_switch), [Router (computing)](https://en.wikipedia.org/wiki/Router_(computing)), [OSI model](https://en.wikipedia.org/wiki/OSI_model)
- [Python documentation — `http.server`](https://docs.python.org/3/library/http.server.html)

### AI usage

- **This README:** an AI assistant (Claude) drafted the structure and wording from the subject's README requirements, including the concept summaries above, and checked the routing notes against the interface's simulator code. I reviewed and edited the result.
- **The 10 levels:** *[describe whether and how you used AI while solving the levels, for example asking it to explain CIDR blocks and then checking the answer yourself and with peers]*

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

- Only what is in the repository is evaluated, so double-check the file names before you push.
- The training interface itself (`run.sh` and the HTML, JS and CSS files) is not part of the submission.
- During the defense you must complete three random levels within a time limit. External tools are not allowed. A simple calculator such as `bc` is the limit:

  ```sh
  echo "2^(32-27) - 2" | bc   # usable hosts in a /27 → 30
  ```
