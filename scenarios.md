# Name the attack, then the control

Made-up scenarios I wrote for myself. No real network, I invented all of them. Answers are at the bottom, so cover them first.

1. On the office switch, a laptop starts answering for the gateway's IP address. Two staff PCs send their traffic through that laptop for ten minutes.
2. A user types bank.example.com and lands on a page that looks identical, with a padlock, but the certificate was issued to a lookalike name.
3. An attacker sends frames tagged with two VLAN IDs at once. One of the tags is the native VLAN of the first switch.
4. A contractor plugs in a small router that broadcasts the office SSID with no password. Three phones join it.
5. A cafe network drops every client off the wifi every 30 seconds.
6. One server opens 50,000 half-open connections to the office web server until it stops answering.
7. A botnet of 20,000 devices sends 400 Gbps at a company's public address.
8. A laptop's port negotiates a trunk link, and the attacker can now see traffic for every VLAN on the switch.

## Answers

1. ARP spoofing. Control: dynamic ARP inspection, static ARP for the gateway, port security.
2. DNS poisoning pointing at a lookalike site. Control: DNSSEC for the integrity of the answer, and the user checking the name. A padlock only proves the certificate matches the name you actually reached.
3. VLAN double tagging (VLAN hopping). Control: keep user traffic off the native VLAN, no auto trunking, unused ports disabled.
4. Evil twin / rogue AP. Control: 802.1X with certificate validation, WPA3, rogue AP monitoring.
5. Deauthentication attack. Control: WPA3 protected management frames, monitor for deauth floods.
6. DoS from one source. Control: rate limiting, connection limits, upstream filtering.
7. DDoS. Control: upstream scrubbing, a CDN or anycast to absorb the volume.
8. Switch spoofing (VLAN hopping). Control: disable DTP on access ports, no auto trunking.
