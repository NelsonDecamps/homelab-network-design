# Home network design: DNS control and an isolated IoT network

How I redesigned my home network so every device uses my DNS filter, and smart devices cannot reach anything else in the house.
This is a design write-up. It leaves out addresses, hostnames and exact rules on purpose.

Built with the help of Claude Code. I review and test everything I publish.

## Goals
1. Every device on the network uses my Pi-hole DNS filter, even if it tries to use its own DNS server.
2. A hacked smart plug, bulb or TV can reach the internet and DNS, and nothing else at home.
3. Every change can be undone in seconds.

## Starting point
- One flat home network behind a UniFi gateway with a zone-based firewall.
- Two Pi-hole servers (a primary and a backup) for DNS filtering.
- Admin access to servers only over a Tailscale VPN.
- IPv6 turned off, so there is no IPv6 path around the filter.
- Smart devices (plugs, bulbs, TVs) shared the same network as phones, laptops and servers.
  Only the plugs and bulbs have moved to their own network so far (see Part B).

## Part A: force every device through Pi-hole
Many devices ignore the DNS server the router gives them. Some use a hard-coded public resolver. Browsers and phones can use encrypted DNS. A filter only works if devices cannot skip it.

| Step | What it does |
|---|---|
| Redirect plain DNS | A destination NAT rule sends any DNS query (port 53) that is not already going to a Pi-hole to the primary Pi-hole. |
| Block DNS-over-TLS | A firewall policy blocks port 853 to the internet. Android "Private DNS" then falls back to normal DNS. |
| Block DNS-over-HTTPS | A blocklist of known DoH server names, plus a firewall policy that blocks the big public resolvers on port 443. Firefox's canary domain is answered so it turns DoH off. |
| Show device names | Reverse lookups go to the router, so the Pi-hole log shows "iPhone" instead of an address. |

Servers and the Pi-holes themselves are excluded from the rules, so their DNS works as before.

### What I learned in Part A
- **A redirect needs a second NAT rule.** The device and the Pi-hole are on the same network. Without source NAT, the answer comes straight back from the Pi-hole's address and the device drops it, because it asked someone else. Masquerading the redirected traffic fixes it.
- **The redirect gives a free list of misbehaving devices.** Redirected queries show up in the Pi-hole log as coming from the router. Every device listed that way has hard-coded DNS.
- **iCloud Private Relay bypasses all of this.** Safari with Private Relay on sends DNS through Apple, so the filter never sees it. I first allowed it, then found Safari skipping the filter and blocked Private Relay on the home network. The tradeoff is a warning on iPhones.

### How I tested it
I joined a spare test client to the Wi-Fi as a normal device, then checked from it:
- A query for an ad domain sent to a public resolver returned a blocked answer, which proves the redirect.
- A query for a normal domain sent to a public resolver still returned a real answer.
- Encrypted DNS requests failed.
- Normal browsing worked.
- Servers and the admin workstation were unchanged.
- Monitoring stayed green.

## Part B: isolate smart devices
| Piece | Design |
|---|---|
| New network | A separate VLAN and subnet for smart devices, in its own firewall zone ("IoT"). |
| IoT to internet | Allowed. |
| IoT to the main network | Blocked, except DNS to the two Pi-holes. |
| IoT to the router | Only DHCP and DNS. No admin page. |
| Main network to IoT | Allowed, so phones can still control devices. Replies return automatically. |
| Discovery | mDNS forwarding between the two networks, so phones still find devices. |

The Pi-holes had answered only the main network. I changed them to answer both, and kept each one limited by its own firewall. The DNS redirect from Part A was extended to the new network.

The smart-device Wi-Fi kept its name and password. Devices reconnected on their own and received addresses in the new range.

### What I learned in Part B
- **Wired IoT devices must plug into the router.** My plain switch does not carry VLANs, so a wired device would silently stay on the main network.
- **Not everything should move.** Streaming boxes and TVs use a broadcast discovery protocol (SSDP) that does not cross networks well, and Jellyfin on the TVs would need its own allow rule. I left them on the main network for now and moved only the simple devices.
- **My new-device alarm did not cover the new network.** It scans the main subnet only. New IoT devices still show up in my SIEM through the router's "client connected" log, which is enough for now.

### How I tested it
From a test client on the IoT network:
- Internet and DNS worked.
- Connections to my servers' admin interfaces, SSH to the Pi, the admin workstation and a phone all timed out.
- A smart plug still worked in its app.
- The Pi-hole log showed the new devices by name.

## Rollback
- Part A: switch off two NAT rules and two firewall policies (one toggle each), remove the DoH blocklist and clear the reverse-lookup setting.
- Part B: point the Wi-Fi back at the main network, then delete the network, zone and policies. Set the Pi-holes back to answering the main network only.

## Results
Every device uses the filter, and I can see which ones tried not to. The plugs and bulbs are walled off. The TVs, the streaming box and the Hue bridge are still on the main network, and moving them is the next step. I made each change on its own day, so any problem could be traced to one change.

## Skills shown
Network segmentation (VLANs, firewall zones), NAT, DNS security (DoT/DoH), Pi-hole, change planning with tests and rollback.
