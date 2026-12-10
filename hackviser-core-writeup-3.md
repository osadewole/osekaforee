# Networking Basics — Notes

Despite the spread of careers in the cybersecurity field, all professionals can agree on
one thing: it's fundamental to at least have knowledge of the networking basics.

## What is a network?

A network is a digital structure that enables communication and the exchange of data
between different devices. Because we have a wide range of devices, it's important to have
protocols that ensure uniformity.

Various organizations are responsible for developing these standards: IEEE, IETF, ANSI,
W3C, ISO, ITU, and others. The most notable:
- **ISO (International Organization for Standardization):** creates standards across a wide
  range of industries.
- **IEEE (Institute of Electrical and Electronics Engineers):** notable for contributions
  to LAN and WAN technologies.

## Types of networks

There are different types, LANs, WANs, and MANs, each with its own function and limits.

A key distinction is internet vs intranet. The **internet** connects billions of devices
worldwide, so devices in vastly different geographical areas can exchange data. An
**intranet** is a private network for a set number of users, typically set up within
businesses and organizations.

## Hardware components

- **Network Interface Card (NIC):** lets a computer connect to a network. It has a unique
  MAC address and can be wired or wireless.
- **Hub:** connects devices and sends incoming data to **all** ports; each device takes the
  data meant for it and discards the rest.
- **Switch:** an upgrade from the hub. Using MAC addresses, it sends data only to the
  intended device rather than every port, making transmission more efficient (and
  incidentally more secure, since data isn't broadcast to everyone).
- **Router:** connects different networks to one another and directs data based on IP
  addresses.
- **Access Point:** lets wireless devices connect to a wired network.

## Standards vs protocols

A **standard** defines the technical specifications and protocols needed for devices to
operate compatibly. A **protocol** is the set of rules applied during data transmission,
and protocols operate across the various layers of the network.

## Network models in practice

There are two models: the **OSI model** (7 layers) and the **TCP/IP model** (4 layers).
For my study I'm focusing on the TCP/IP model. Moving **top to bottom**:

- **Application Layer:** provides the interfaces and protocols for end users to interact
  with network applications and browsers. Protocols such as HTTP, HTTPS, DNS, etc.
- **Transport Layer:** home of **TCP and UDP**. Responsible for end-to-end communication;
  TCP ensures packets arrive reliably and in the right order (UDP does not).
- **Internet Layer:** manages data routing via IP addresses. Uses protocols such as ICMP
  and ARP.
- **Network Access Layer (Link Layer):** combines the data link and physical layers. It
  defines how data is sent over the physical network and performs hardware (MAC)
  addressing before the data reaches its destination.

## Protocols and ports

A protocol is a set of rules determining how data is handled during communication. A
**port** is a virtual endpoint for protocols to run on, and there are **65,536** of them
(numbered 0–65535).

There are other key concepts too, such as subnetting and VLANs, both important for getting
the most out of networks.
With subnetting, there is FLSM and VLSM but VSLM is preferred because the subnets can be tailored to meet specific needs.
