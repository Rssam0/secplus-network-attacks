# Network attacks and what actually stops them

Study notes for the network attacks part of Security+ (SY0-701). Day 23 in this series.

I keep getting these wrong on practice questions because I can name the attack but not the control that actually stops it. So this one is written as pairs first, then a short section on each.

| Attack | What actually stops it |
| --- | --- |
| On-path (MITM) | TLS with certificate validation, HSTS, mutual TLS inside |
| ARP spoofing | Dynamic ARP inspection, static ARP for critical hosts, port security |
| DNS poisoning | DNSSEC, DoH or DoT to a resolver you trust, split-view internal DNS |
| DoS | Rate limiting, connection limits, upstream filtering |
| DDoS | Scrubbing upstream, a CDN or anycast absorbing the volume |
| VLAN hopping | No auto trunking, user traffic off the native VLAN, unused ports disabled |
| Rogue AP / evil twin | 802.1X with certificate validation, WPA3, rogue AP monitoring |
| Deauthentication | WPA3 protected management frames, monitoring for deauth floods |

## On-path / MITM

The attacker gets between two parties and reads or changes the traffic. ARP spoofing and a rogue AP are two ways to get there. The attack is not broken encryption, it is the attacker standing in the middle.

What stops it: encryption with a check on the other end. TLS with certificate validation means the middlebox cannot present a valid certificate for the site. HSTS stops the downgrade to plain HTTP that would make the middle position easy. Inside a network, mutual TLS does the same job between services.

Exam wording: on-path is the newer name for MITM.

## ARP spoofing

ARP has no authentication. Anyone can answer that an IP is at their MAC. Poison two hosts and their traffic comes to you.

What stops it: dynamic ARP inspection on the switch, which checks ARP replies against the DHCP snooping table. Static ARP entries for the gateway on critical hosts. Port security so a random device cannot join the same segment.

## DNS poisoning

If you can lie in DNS answers, you send the user to your server and the address bar still looks right. Cache poisoning puts the lie in the resolver, so everyone who asks gets it.

What stops it: DNSSEC signs the answers, so a forged one fails validation. DoH or DoT protects the query on the way to the resolver. Split-view internal DNS keeps internal names resolvable only inside.

## DoS and DDoS

DoS is one source exhausting a resource: connections, CPU, bandwidth. DDoS is many sources, usually a botnet, so blocking one address does nothing.

What stops it: rate limiting and connection limits help against DoS and small floods. Real DDoS volume has to be absorbed upstream, by scrubbing or by a CDN and anycast spreading the traffic out.

The exam distinction: DoS is a single source, DDoS is distributed. A firewall rule that blocks one IP is not a DDoS defense.

## VLAN hopping

Two ways in. Switch spoofing: the attacker's port negotiates a trunk and then sees every VLAN. Double tagging: the attacker tags a frame twice, the first switch strips one tag and forwards the frame into another VLAN.

What stops it: no auto trunking on access ports, so the port must not accept DTP. User traffic kept off the native VLAN. Unused ports shut down and parked in an unused VLAN.

## Rogue AP and evil twin

A rogue AP is an unauthorised access point on the network. An evil twin copies your SSID so clients join it instead, and then it is on-path.

What stops it: 802.1X with EAP-TLS, so the client and the network both prove themselves with certificates, plus WPA3, plus clients that actually validate the network certificate. And wireless monitoring for access points that should not be there.

## Deauthentication

Deauth frames used to be unauthenticated, so anyone could kick clients off an access point. In practice it is used to push a client onto an evil twin.

What stops it: WPA3 with protected management frames, so a forged deauth gets dropped. Monitoring catches the flood.

## What the exam asks

- Pair the attack with the control, not just the name.
- DoS is a single source, DDoS is distributed.
- VLAN hopping defenses: no auto trunking, native VLAN, unused ports.
- Evil twin: the client has to validate the network, not the other way round.
- DNSSEC protects the integrity of DNS answers, it does not encrypt them.
