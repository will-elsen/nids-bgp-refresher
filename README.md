README ⮕ | [Introduction](Introduction.md) | [Tools](Tools.md) | [Traceroute](Traceroute.md) | [Tasks](Tasks.md) | [Task 1](Task-1-trace.md) | [Task 2](Task-2-attacks.md) | [Notebook](nids-bgp-refresher.ipynb)


# BGP Refresher

**GitHub:** https://github.com/CAIDA/nids-bgp-refresher

## Learning Objectives - COME BACK AND REWORK

### In this assignment, students will
- Refresh their understanding of the Border Gateway protocol
- See examples of how BGP works in the real world and trace an AS Path from their machine to a server
- Understand prefix hijacking, sub-prefix hijacking, and AS_PATH manipulation attacks
- Research a real world example of each attack
- Think critically about how these attacks might be prevented

## Overview

Start by reading **Introduction** to get the background needed to understand the assignment. **Tools** explains each tool and lookup service and how to reach it, and **Traceroute** explains the commands you will run.

- step 1 [read the introduction](Introduction.md)
- step 2 [read the tools overview](Tools.md)
- step 3 [read the traceroute guide](Traceroute.md)
- step 4 [review the tasks](Tasks.md)
- step 5 [complete the bgp refresher notebook](nids-bgp-refresher.ipynb)
  - run the Task 1 commands on your own computer and record the results in the notebook
  - answer all questions
- step 6 download your working notebook and replace ⬅ deliverable
- step 7 commit and push to github

### Useful Reading (Optional)

- [RFC 4271 — A Border Gateway Protocol 4 (BGP-4)](https://datatracker.ietf.org/doc/html/rfc4271) (RFC) — the protocol specification
- [Kentik — BGP Routing](https://www.kentik.com/kentipedia/bgp-routing/) (webpage) — a tutorial introduction to BGP


### Directory Structure

```text
nids-bgp-refresher
├- Introduction.md                  # Introduction and background: BGP and routing attacks
├- Tools.md                         # Tools overview: traceroute output, IPinfo, bgp.he.net, RIPEstat
├- Traceroute.md                    # Tool guide: traceroute/mtr, IP-to-ASN lookup, looking glasses
├- Tasks.md                         # Task checklist and instructions
├- Task-1-trace.md                  # Guidance for Task 1
├- Task-2-attacks.md                # Guidance for Task 2
├- nids-bgp-refresher.ipynb     ⬅  # Complete / Commit / Push
```

### Glossary

- **AS_PATH**: The BGP path attribute listing, in order, the ASes a route has traversed. Each AS prepends its own ASN as it re-advertises the route; the leftmost ASN is the neighbor the route came from and the rightmost is the origin.
- **AS_PATH manipulation**: Advertising a partly or wholly fabricated AS_PATH — inserting, deleting, or inventing ASes — often so a hijacked route appears to end at the real owner, enabling interception (also called path forgery).
- **Autonomous System (AS)**: A network under a single administrative control, such as an ISP, cloud provider, or university, that exchanges routes with other networks using BGP.
- **Autonomous System Number (ASN)**: The globally unique number identifying an AS, written like `AS15169`.
- **Best path**: The single route a BGP router selects among all the routes it heard for a prefix — by local preference, then shortest AS_PATH, then other tie-breakers — and advertises onward.
- **BGP (Border Gateway Protocol)**: The path-vector routing protocol that exchanges reachability information between ASes, deciding how traffic moves across the internet [[RFC 4271](https://datatracker.ietf.org/doc/html/rfc4271)].
- **Customer, peer, provider**: The three business relationships between ASes: a customer pays its provider for transit, and peers exchange traffic between their own customers without payment.
- **eBGP (external BGP)**: BGP sessions between routers in different ASes — the inter-domain exchange of routes.
- **iBGP (internal BGP)**: BGP sessions between routers inside the same AS, used to carry externally learned routes across that network.
- **IPinfo**: A public web service that maps an IP address to its announcing AS, organization, and approximate location [[webpage](https://ipinfo.io/)].
- **ISP (Internet Service Provider)**: A network that sells internet connectivity; your ISP's AS is where your traffic enters BGP routing.
- **Longest-prefix match**: The forwarding rule that a router always uses the most specific matching prefix for a destination, regardless of AS_PATH length or policy.
- **Looking glass**: A public web interface into a router that speaks BGP, showing the real BGP AS_PATH that router uses rather than the forwarding path [[HE looking glass](https://lg.he.net/)].
- **MITM (man-in-the-middle)**: An attack in which traffic is diverted through an attacker who can read or alter it before forwarding it on to the real destination.
- **mtr**: A command-line tool that combines traceroute and ping; with `-z` it annotates each hop with its ASN.
- **Origin AS**: The AS that originates a prefix announcement — the rightmost ASN in the AS_PATH.
- **Path-vector protocol**: A routing protocol whose routes carry the full path they traveled, letting routers detect loops; BGP is one.
- **Prefix**: A block of IP addresses written in CIDR notation (e.g. `203.0.113.0/24`) and announced into BGP by the AS that can reach it.
- **Prefix hijack**: An AS announcing a prefix it does not own, so that networks preferring the bogus route send the prefix's traffic to the wrong origin.
- **RFC (Request for Comments)**: The IETF's numbered document series that defines internet protocols; BGP-4 is RFC 4271.
- **RIPEstat**: The RIPE NCC's public portal for routing data about any IP, prefix, or ASN, including a looking-glass view from RIPE's route collectors [[webpage](https://stat.ripe.net/)].
- **Route leak**: A route re-announced in violation of business policy; the origin and path are genuine but the propagation is wrong.
- **Sub-prefix hijack**: Announcing a more-specific piece of a victim's prefix so that longest-prefix match sends traffic to the attacker everywhere the route is heard.
- **TCP (Transmission Control Protocol)**: The reliable transport protocol BGP sessions run over, on port 179.
- **traceroute**: A tool that reveals the routers along the forwarding path to a destination by sending probes with increasing TTL; `tracert` on Windows.
- **TTL (Time To Live)**: An IP header counter decremented at each router; when it reaches zero the router discards the packet and reports back, which traceroute exploits.
- **Valley-free routing**: The convention that ASes do not carry traffic between two providers or peers for free, so routes go up to providers, across at most one peer link, then down to customers.

README ⮕ | [Introduction](Introduction.md) | [Tools](Tools.md) | [Traceroute](Traceroute.md) | [Tasks](Tasks.md) | [Task 1](Task-1-trace.md) | [Task 2](Task-2-attacks.md) | [Notebook](nids-bgp-refresher.ipynb)
