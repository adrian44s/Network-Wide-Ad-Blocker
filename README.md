# Network-Wide Ad Blocker

## Description
This project implements a network-wide ad and tracker blocker using **Pi-hole**.  
The Raspberry Pi acts as a local DNS server that blocks requests to known advertising, tracking, and telemetry domains before they reach any device.

Simply by changing the DNS used by the device, it will automatically protect **all the devices connected to the network using the DNS** without the need for browser extensions or additional software installation.


## Objectives
- Block ads and trackers at the network level.
- Improve privacy and security for all connected devices.
- Reduce bandwidth usage caused by advertising content.
- Centralize DNS filtering and network control.
- Document a practical networking and systems project.

## Technologies Used
- **Raspberry Pi**
- **Raspberry Pi OS / Linux**
- **Pi-hole**
- **DNS**
- **LAN Networking**
- **Home Router Configuration**

## What I Learned
- Basic Linux system administration.
- How DNS works and how domain resolution operates.
- Installing and managing self-hosted services.
- Configuring routers to use a custom DNS server.
- Monitoring and analyzing network traffic.

## Requirements
- Raspberry Pi (any model with network connectivity).
- MicroSD card with Raspberry Pi OS installed.
- Local network connection.
- Access to the router’s admin panel.

## Working Raspberry
![alt text](/images/Working%20Pi.jpg)

### Before
![alt text](/images/before.png)

### After
![alt text](/images/after.png)