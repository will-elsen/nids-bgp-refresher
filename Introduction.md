[README](README.md) | Introduction ⮕ | [Datasets](Datasets.md) | [Traceroute](Traceroute.md) | [Tasks](Tasks.md) | [Task 1](Task-1-trace.md) | [Task 2](Task-2-attacks.md) | [Notebook](nids-bgp-refresher.ipynb)

# Introduction and Background

### Reading

- [RFC 4271 — A Border Gateway Protocol 4 (BGP-4)](https://datatracker.ietf.org/doc/html/rfc4271) (RFC) — the protocol specification
- [Kentik — BGP Routing](https://www.kentik.com/kentipedia/bgp-routing/) (webpage) — a tutorial introduction to BGP

### Prerequisite NIDS Assignments

- [nids-asn-introduction](https://github.com/CAIDA/nids-asn-introduction) — Autonomous Systems, AS numbers, and the organizations behind them
- [nids-bgp-control-plane](https://github.com/CAIDA/nids-bgp-control-plane) — the BGP control-plane basics this assignment refreshes

## BGP Refresher

**BGP (Border Gateway Protocol)** is the routing protocol that glues the internet together. It decides how traffic moves *between* independently operated networks.

### Autonomous Systems

The internet is a collection of **Autonomous Systems (ASes)** — networks under a single administrative control (an ISP, a cloud provider, a university), each identified by a globally unique **AS number (ASN)**. For example, Google operates an Autonomous System numbered AS15169 which contains Google's global network, content delivery infrastructure, and public IP blocks. BGP's job is to exchange reachability information between ASes so each one learns how to reach every block of IP addresses (**prefixes**, e.g. `192.0.2.0/24`).

### How it works

1. **Peering / sessions.** Two routers in neighboring ASes establish a BGP session over **TCP port 179**. Once up, they exchange their full routing tables, then only incremental updates thereafter.
2. **Advertisements.** An AS *announces* the prefixes it can reach. Each announcement carries **path attributes**, most importantly the **AS_PATH** — the ordered list of ASes the route traverses.
3. **Propagation.** Each AS that accepts a route **prepends its own ASN** to the AS_PATH and re-advertises it to its neighbors. This is how reachability spreads hop-by-hop across the internet.
4. **Path selection.** A router usually hears multiple routes to the same prefix. It picks one **best path** using a decision process (local preference, then shortest AS_PATH, then other tie-breakers) and installs it, advertising only that best path onward.

BGP is a **path-vector** protocol: routes carry the full AS-level path, which lets routers detect and drop loops (an AS rejects any route already containing its own ASN).

### Example: a route propagating along a short path

Suppose **AS64500** owns the prefix `203.0.113.0/24` and wants the rest of the internet to reach it. It announces the prefix to its neighbor AS64501, which announces onward to AS64502, and so on. Each AS **prepends its own ASN** to the AS_PATH before passing the route along:

```
                announce                 announce                 announce
  203.0.113.0/24  ────────►               ────────►               ────────►
  ┌──────────┐            ┌──────────┐            ┌──────────┐            ┌──────────┐
  │ AS64500  │            │ AS64501  │            │ AS64502  │            │ AS64503  │
  │ (origin) │            │          │            │          │            │          │
  └──────────┘            └──────────┘            └──────────┘            └──────────┘

  AS_PATH as seen/stored by each AS's routing table:

  AS64500:  203.0.113.0/24  AS_PATH = [64500]                  (origin — the prefix is local)
  AS64501:  203.0.113.0/24  AS_PATH = [64500]                  (learned from origin)
  AS64502:  203.0.113.0/24  AS_PATH = [64501 64500]            (64501 prepended itself)
  AS64503:  203.0.113.0/24  AS_PATH = [64502 64501 64500]      (64502 prepended itself)
```

Reading an AS_PATH **right-to-left** traces the route back to its origin: from AS64503's view, traffic to `203.0.113.0/24` goes out to AS64502 → AS64501 → AS64500. The **leftmost** ASN is the neighbor the route was learned from; the **rightmost** is always the **origin AS**.

If AS64503 later heard the same prefix via a *different*, longer path (say through AS64502 **and** some other chain), it would compare them and, all else equal, prefer the **shorter AS_PATH**. And if a route ever arrived already containing `64503` in its path, AS64503 would **reject it as a loop**.

### eBGP vs iBGP

- **eBGP (external):** sessions between routers in *different* ASes — the actual inter-domain exchange.
- **iBGP (internal):** sessions between routers *within the same* AS, used to carry externally-learned routes across the network.

### Policy and business relationships

BGP path selection is driven less by shortest-path than by **policy** reflecting commercial relationships:

- **Customer** (pays you) → **Peer** (settlement-free) → **Provider** (you pay them).
- Networks prefer routing through customers over peers over providers, and generally don't re-advertise routes in ways that would make them transit traffic for free (**valley-free routing**).

### Everything runs on trust

Notice that everything above runs on *trust*: an AS announces the prefixes it can reach, prepends its ASN to the **AS_PATH**, and its neighbors simply believe it — there is no signature, ownership record, or proof attached to any announcement.

---

## Task 1 Background: Forwarding Paths and BGP Paths

You don't run BGP — your ISP does. So you can't read the true BGP AS_PATH directly from your machine. You approximate it two ways:

1. **traceroute + AS mapping** shows the **forwarding path** — the routers your packets actually cross, each mapped to the AS that operates it.
2. **Public looking glasses**, provided by some ISPs and registries, show the **real BGP AS_PATH** from routers that actually speak BGP.

The two can differ: BGP routes by policy, not hop count, and the return path is often asymmetric to the forward one. Combining them gets you very close to the truth.

---

## Task 2 Background: Routing Attacks

Recall *how* BGP spreads reachability: an AS announces the prefixes it can reach, every AS along the way prepends its own ASN to the **AS_PATH**, and each router picks a **best path** and re-advertises it. That entire system runs on a single, unstated assumption.

**BGP believes what it is told.** When a router hears "I originate `203.0.113.0/24`" or "the path to that prefix runs through these ASes," it has *no built-in way to check whether either claim is true.* There is no signature, no ownership record, no proof. A route is accepted because a neighbor said so.

That default trust is the root of every attack in this assignment. BGP was designed in an era when the handful of networks on the internet knew and trusted each other. Today it connects tens of thousands of independently operated, mutually distrustful ASes — and the protocol still takes each of them at their word. The attacks below are all variations on a single theme: **an AS asserts something false about routing, and the rest of the internet believes it.**

It's useful to split the false assertions into two questions BGP never verifies:

1. **Origin:** *Is this AS actually allowed to announce this prefix?* (Attacks: prefix hijacking, sub-prefix hijacking.)
2. **Path:** *Is the AS_PATH a truthful record of the ASes the route really traversed?* (Attacks: path manipulation / forgery.)

### 1. Prefix Hijacking (origin hijack)

A **prefix hijack** happens when an AS announces a prefix it does not own. Because BGP has no notion of "who is authorized to originate this address block," the false origin announcement propagates just like a legitimate one, and neighbors accept it on faith.

Suppose **AS64500** legitimately owns and announces `203.0.113.0/24`. Now a different network, **AS66000**, announces the *same* prefix:

```
  Legitimate origin                          Bogus origin
  ┌──────────┐                               ┌──────────┐
  │ AS64500  │  announces 203.0.113.0/24     │ AS66000  │  ALSO announces 203.0.113.0/24
  │ (owner)  │                               │ (hijack) │
  └────┬─────┘                               └────┬─────┘
       │                                          │
       └──────────► the rest of the internet ◄────┘
                    hears TWO origins for the
                    same prefix and cannot tell
                    which one is the real owner
```

Now every other AS hears two routes to `203.0.113.0/24` with two different origins. BGP has no way to know AS64500 is the rightful owner, so each network simply applies its normal best-path logic — shortest AS_PATH, local policy, and so on. **Every AS that ends up preferring the route toward AS66000 will send that prefix's traffic to the attacker instead of the legitimate owner.** Networks "closer" (in BGP terms) to the hijacker are pulled in; the victim may not even notice, because their own local route still looks fine.

### 2. Sub-prefix Hijacking (more-specific hijack)

A prefix hijack that announces the *exact* same prefix has to win a best-path competition — some networks will still prefer the real origin. A **sub-prefix hijack** sidesteps the competition entirely by exploiting a hard rule of IP forwarding: **routers always forward to the most specific (longest) matching prefix, regardless of AS_PATH length or policy.**

If the legitimate owner announces `203.0.113.0/24`, an attacker announces a **more-specific** piece of it, such as `203.0.113.128/25`:

```
  Legitimate:  AS64500  announces  203.0.113.0/24     ( /24  = 256 addresses )
  Hijack:      AS66000  announces  203.0.113.128/25   ( /25  = the more specific half )

  A router holding both routes forwards 203.0.113.130 to the /25 —
  "longest prefix match" wins automatically. AS_PATH length never enters into it.
```

Because longest-prefix-match beats every other consideration, the more-specific route wins **everywhere it is heard**, not just where policy happens to favor the attacker. This makes sub-prefix hijacks more thorough and more dangerous than same-prefix hijacks.

### 3. AS_PATH Manipulation (path forgery)

The first two attacks lie about the *origin*. This one lies about the *path*. Recall that the AS_PATH is supposed to be an honest, append-only record: each AS prepends its own ASN as the route propagates, so reading right-to-left retraces the exact chain of networks back to the origin. **Nothing enforces that honesty.** An AS can advertise an AS_PATH that is partly or wholly fabricated — inserting ASes that never carried the route, deleting ASes that did, or claiming to be directly connected to a network it has never peered with.

Two consequences make this especially dangerous:

- **It defeats naive hijack detection.** A same-prefix hijacker who simply originates a victim's prefix is exposed as the origin (the rightmost ASN is *them*). A smarter attacker forges the AS_PATH so it *ends in the real owner's ASN*, making the route look as though it legitimately traces back to the true origin — while traffic is still diverted through the attacker along the way. The route looks authentic because the one field that could betray it has been rewritten.

- **It enables interception (man-in-the-middle), not just blackholing.** A crude hijack usually *drops* the stolen traffic (a denial of service). A carefully forged path lets the attacker **stay on a working route to the real destination**, so they can quietly **intercept, inspect, or modify traffic and then forward it on** — the victim's service still works, so nothing looks broken.

```
  What the victim's traffic is supposed to do:

     sender ───► ... ───► AS64500 (real destination)

  What a forged-path interception does:

     sender ───► AS66000 ───► ... ───► AS64500
                 (attacker      (attacker forwards on, so the
                  reads/edits    connection still "works" and
                  in transit)    the victim suspects nothing)
```

### Why the stakes are high

These are not edge-case curiosities. A false routing claim, accepted on trust, can cause:

- **Outages / denial of service.** Traffic for a prefix is pulled toward an AS that drops it. An entire service can vanish from large parts of the internet in minutes.
- **Traffic interception and eavesdropping.** Data is routed *through* an attacker who reads or alters it before passing it along, often without the victim noticing.
- **Credential and asset theft.** Rerouting the infrastructure *underneath* a service — DNS, a login endpoint, a wallet — turns a routing bug into direct financial loss.
- **Impersonation and fraud.** Hijacked address space is used to send spam, host malware, or impersonate trusted networks from IPs that "belong" to a reputable organization.
- **Scale and speed.** BGP propagates globally in seconds to minutes, and the damage reaches *every* network that believes the false route — not just the attacker's neighbors.

The common thread is that **none of these attacks require breaking into anything.** The attacker doesn't crack a password or exploit a software bug. They simply *make a routing announcement* — an ordinary, everyday BGP action — that happens to be false, and BGP's trust-by-default design does the rest. The core weakness is not a flaw in any one router; it is the absence of any mechanism to answer two basic questions:

1. **Is this AS authorized to originate this prefix?**
2. **Is this AS_PATH a truthful account of how the route actually propagated?**

Every attack above is an exploitation of the fact that, in BGP as originally designed, **nobody is ever asked to prove either one.**

[README](README.md) | Introduction ⮕ | [Datasets](Datasets.md) | [Traceroute](Traceroute.md) | [Tasks](Tasks.md) | [Task 1](Task-1-trace.md) | [Task 2](Task-2-attacks.md) | [Notebook](nids-bgp-refresher.ipynb)
