# Home Network Setup

Secure home network design using WPA3, VLANs, access control lists and VPN access.

## Overview

This project documents a secure home network design. The aim is simple. Trusted devices stay protected, guests and smart devices stay separate, and remote access is controlled.

It is based on my home network project work and my CompTIA Network+ studies. It is a design and learning project. It is not production work for an employer.

## Design goals

- Protect work and personal devices from guest and smart devices.
- Use strong wireless security with WPA3.
- Keep traffic between network segments controlled.
- Allow safe remote access through a VPN.
- Make faults easy to find and fix.

## Network segments

| Segment | Purpose |
| --- | --- |
| Trusted | Main computers, phones and work devices |
| Guest | Visitors and temporary devices |
| Smart devices | TV, speakers and other connected devices |
| Management | Router, switch and access point admin access |

Each segment uses its own VLAN and its own IP range. Devices only talk across segments where a rule allows it.

## Security controls

### Wireless

- WPA3 where devices support it.
- A long, unique wireless password.
- Separate wireless names for trusted, guest and smart devices.
- Router and access point firmware kept up to date.

### Access control lists

- Guest devices can reach the internet only.
- Smart devices cannot start connections to trusted devices.
- Management access is limited to trusted devices.
- Unneeded ports and services are blocked.

### VPN access

- VPN access for remote use instead of opening ports to the internet.
- Strong account passwords and updates kept current.
- Remote users land on a limited segment, not the full trusted network.

## Basic checks I use

1. Confirm the device is on the correct VLAN and has the correct IP address, gateway and DNS.
2. Test local access first, then internet access.
3. Check wireless signal, channel use and WPA3 support.
4. Review access control rules before changing them.
5. Test VPN access from outside the home network.

## Skills shown

Networking, TCP/IP, VLANs, access control lists, WPA3, VPN design and structured troubleshooting.

## About the author

Harrison Nwaonicha is a QA Tester and IT Support professional in Doncaster, UK. He is CompTIA Network+ certified and is studying for CCNA.

LinkedIn: [Harrison Nwaonicha](https://uk.linkedin.com/in/harrison-nwaonicha)
