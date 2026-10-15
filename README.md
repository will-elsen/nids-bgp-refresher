README ⮕ | [Tasks](Tasks.md) | [BGP Refresher](bgp_refresher.md) | [Trace Exercise](bgp_trace_exercise.md) | [BGP Attacks](bgp_attacks.md)

### Network Infrastructure Data Science (NIDS) Module

---

# BGP Refresher — How Internet Routing Works, and How It Breaks

## Learning Objectives

The goal of this module is to:
- build a working understanding of how BGP stitches the internet together — autonomous systems, prefix announcements, AS_PATH propagation, and best-path selection
- trace a real AS-level route from your own ISP to Google using traceroute and public looking glasses
- understand the three classes of routing attacks that BGP's trust-by-default design permits (prefix hijacking, sub-prefix hijacking, and AS_PATH manipulation) and study documented real-world incidents of each

## Overview

Start by reading **BGP Refresher**. Each file contains marked sections and questions for you to fill in as you go.

- step 1 [review the tasks index](Tasks.md) — the ordered list of tasks (1–2) in this module
- step 2 [read the BGP refresher](bgp_refresher.md) — how BGP works; write down your ideas in the *Something to think about* section (Task 1)
- step 3 [complete the trace exercise](bgp_trace_exercise.md) — reconstruct the AS-level route from your ISP to Google's public DNS and record your findings (Task 1)
- step 4 [read BGP attacks](bgp_attacks.md) — research a real-world incident for each attack type and fill in the synthesis table (Task 2)
- step 5 commit and push your completed module to github

### Directory Structure

```
bgp_refresher_module
├- Tasks.md                     # Index of every task in this module (Tasks 1-2)
├- bgp_refresher.md          ⬅  # How BGP works - ASes, prefixes, AS_PATH, path selection
├- bgp_trace_exercise.md     ⬅  # Hands-on - reconstruct the AS-level route to Google DNS
└- bgp_attacks.md            ⬅  # Prefix hijacks, sub-prefix hijacks, AS_PATH manipulation
```

### Glossary

- **BGP (Border Gateway Protocol)**: The path-vector routing protocol that exchanges reachability information between independently operated networks, deciding how traffic moves across the internet.
- **Autonomous System (AS)**: A network under a single administrative control (an ISP, cloud provider, university), identified by a globally unique **AS number (ASN)**.
- **Prefix**: A block of IP addresses (e.g. `203.0.113.0/24`) announced into BGP by the AS that can reach it.
- **AS_PATH**: The ordered list of ASes a route has traversed. Each AS prepends its own ASN as it re-advertises the route; the rightmost ASN is the origin.
- **Origin AS**: The AS that originates a prefix announcement — the rightmost ASN in the AS_PATH, and the ASN that RPKI checks for authorization.
- **Prefix hijack**: An AS announcing a prefix it does not own, so that networks preferring the bogus route send the prefix's traffic to the wrong origin.
- **Sub-prefix hijack**: Announcing a *more-specific* piece of a victim's prefix so that longest-prefix match wins everywhere, bypassing best-path policy entirely.
- **Longest-prefix match**: The forwarding rule that routers always use the most specific (longest) matching prefix, regardless of AS_PATH length or policy.
- **AS_PATH manipulation (path forgery)**: Advertising a partly or wholly fabricated AS_PATH — enabling stealthy interception (man-in-the-middle) rather than just blackholing.
- **Looking glass**: A public web interface some ISPs provide into a router that actually speaks BGP, showing the real BGP AS_PATH rather than the forwarding path.

README ⮕ | [Tasks](Tasks.md) | [BGP Refresher](bgp_refresher.md) | [Trace Exercise](bgp_trace_exercise.md) | [BGP Attacks](bgp_attacks.md)
