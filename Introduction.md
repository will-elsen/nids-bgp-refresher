[README](README.md) | Introduction ⮕ | [Tools](Tools.md) | [Traceroute](Traceroute.md) | [Tasks](Tasks.md) | [Task 1](Task-1-trace.md) | [Task 2](Task-2-attacks.md) | [Notebook](nids-bgp-refresher.ipynb)

# Introduction and Background

### Prerequisite NIDS Assignments

- [nids-asn-introduction](https://github.com/CAIDA/nids-asn-introduction) — Autonomous Systems, AS numbers, and the organizations behind them
- [nids-bgp-control-plane](https://github.com/CAIDA/nids-bgp-control-plane) — the BGP control-plane basics this assignment refreshes

## BGP Refresher

**BGP (Border Gateway Protocol)** is the routing protocol that glues the internet together. It decides how traffic moves *between* independently operated networks.

### Autonomous Systems

The internet is a collection of **Autonomous Systems (ASes)** — networks under a single administrative control (an ISP, a cloud provider, a university), each identified by a globally unique **AS number (ASN)**. For example, Google operates an Autonomous System numbered `AS15169` which contains Google's global network, content delivery infrastructure, and public IP blocks. BGP's job is to transmit routing information between ASes so they can reach IP addresses outside their own network.

### How it works

1. **Advertisements.** An AS *announces* the prefixes it can reach. Each announcement carries **path attributes**, most importantly the **AS_PATH** — the ordered list of ASes the route traverses.
2. **Propagation.** Each AS that accepts a route **prepends its own ASN** to the AS_PATH and advertises the updated route to its neighbors. This is how paths branch out across the internet.
3. **Path selection.** A router usually hears multiple routes to the same prefix. It picks one **best path** based on local preference, then shortest AS_PATH, then other tie-breakers and only advertises that best route onwards.

Routes carry the full AS-level path, which lets routers detect and drop loops (an AS rejects any route already containing its own ASN).

### Example: a route propagating along a short path

Suppose `AS64500` owns the prefix `203.0.113.0/24` and wants the rest of the internet to reach it. It announces the prefix to its neighbor `AS64501`, which announces onward to `AS64502`, and so on. Each AS **prepends its own ASN** to the AS_PATH before passing the route along:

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

The AS_PATH **left-to-right** is the path traffic will take to the route's origin. Traffic coming from `AS64503` heading to `AS64500` will go from `AS64503` ─► `AS64502` ─► `AS64501` ─► `AS64500`. The **leftmost** ASN is the neighbor the route was learned from; the **rightmost** is always the **origin AS**.

If `AS64503` later heard the same prefix via a *different*, longer path (say through `AS64502` **and** some other chain), it would compare them and, all else equal, prefer the **shorter AS_PATH**. If a route ever arrived already containing `64503` in its path, `AS64503` would **reject it as a loop**.

### Policy and business relationships

BGP path selection is driven less by shortest-path than by **policy** reflecting commercial relationships:

- **Customer** (pays you) → **Peer** (settlement-free) → **Provider** (you pay them).
- Networks prefer routing through customers over peers over providers, and generally don't re-advertise routes in ways that would make them transit traffic for free (**valley-free routing**).

### Everything runs on trust

Notice that everything above runs on *trust*: when as AS recieves a route from it's neighbors, it assumes that the route is correct. There is no verification of truth built in to BGP.



## Task 1 Background: Forwarding Paths and BGP Paths

Since BGP is run by the larger network, you can't read the BGP AS_PATH directly from your machine. You approximate it two ways:

1. **traceroute + AS mapping** shows the **forwarding path** — the routers your packets actually cross, each mapped to the AS that operates it.
2. **Public looking glasses**, provided by some ISPs and registries, show the **real BGP AS_PATH** from routers that actually speak BGP.



## Task 2 Background: Routing Attacks

Recall *how* BGP spreads reachability: an AS announces the prefixes it can reach, every AS along the way prepends its own ASN to the **AS_PATH**, and each router picks a **best path** and re-advertises it. That entire system runs on a single, unstated assumption.

**BGP believes what it is told.** When a router hears "I originate `203.0.113.0/24`" or "the path to that prefix runs through these ASes," it has *no way to check whether either claim is true.* It simply believes the route without questioning.

That trust can be exploited. The attacks below are all variations on a single theme: **an AS asserts something false about routing, and the rest of the internet believes it.**

We can classify the false statements spread through BGP into two categories:

1. **Origin:** *Is this AS actually allowed to announce this prefix?*
2. **Path:** *Is the AS_PATH a truthful record of the ASes the route really traversed?*

### 1. Prefix Hijacking (origin hijack)

A **prefix hijack** happens when an AS announces a prefix it does not own. BGP has no way to verify that the AS advertising a prefix owns it, so the false origin announcement propagates just like a legitimate one.

Suppose **`AS64500`** legitimately owns and announces `203.0.113.0/24`. Now a different network, **`AS66000`**, announces the *same* prefix:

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

Now every other AS hears two routes to `203.0.113.0/24` with two different origins. BGP has no way to know `AS64500` is the rightful owner, so each network simply applies its normal best-path logic — shortest AS_PATH, local policy, and so on. **Every AS that ends up preferring the route toward AS66000 will send that prefix's traffic to the attacker instead of the legitimate owner.** Traffic intended for AS64500 will be snatched by AS66000, because it's route will be preferrable to the legitimate one for some routers.

### 2. Sub-prefix Hijacking (more-specific hijack)

An important rule of BGP routing is that a router will always forward traffic to the **most specific (longest) prefix**. A router can have multiple routes to the same space with different length prefixes. For example, a router can have routes to `203.0.0.0/16` and `203.0.113.0/24`, and traffic destined for `203.0.113.245` will always follow the path to `203.0.113.0/24`, following the **most specific prefix** rule.

If the legitimate owner of `203.0.113.0/24` announces that route, and an attacker announces a **more-specific** piece of it, such as `203.0.113.128/25`, the attacker's route will always win:

```
  Legitimate:  AS64500  announces  203.0.113.0/24     ( /24  = 256 addresses )
  Hijack:      AS66000  announces  203.0.113.128/25   ( /25  = the more specific half )

  A router holding both routes forwards 203.0.113.130 to the /25 —
  "longest prefix match" wins automatically, without considering other factors.
```

Because longest-prefix-match beats every other consideration, the more-specific route wins **everywhere it is heard**, not just where policy happens to favor the attacker. This makes sub-prefix hijacks more thorough and more dangerous than same-prefix hijacks.

### 3. AS_PATH Manipulation (path forgery)

AS_PATH manipulation attacks BPG on a different vector than prefix hijacking. Recall that the AS_PATH is supposed to be an honest, prepend-only record: each AS prepends its own ASN as the route propagates, and traffic follows that route back to the origin AS. An AS can advertise an AS_PATH that is partly or wholly fabricated — inserting ASes that never carried the route, deleting ASes that did, or claiming to be directly connected to a network it has never peered with.

Here's an example of AS Path forgery, reusing the path from earlier. An attacker (`AS66000`) modifies a legitimate route from `AS64503` to `AS46500` so that all traffic along that path passes through `AS66000`. 

```
  Routes to 203.0.113.0/24 as seen by AS64503:

  1. Legitimate route:

     Advertised AS_PATH = [64502 64501 64500]                  (3 ASes)
     traffic:  AS64503 ─► AS64502 ─► AS64501 ─► AS64500

  2. Forged route:

     Advertised AS_PATH = [66000 64500]                        (2 ASes)
     traffic:  AS64503 ─► AS66000 ─► AS64501 ─► AS64500
```

 By removing `64501` from the AS_PATH, the attacker advertises a short path to `AS64500` that does not exist, and traffic from `AS64503` will prefer the shorter path. Since `AS64501` keeps using its own direct route, the attacker can send on the traffic to `AS64500` after reading it without breaking the connection.

[README](README.md) | Introduction ⮕ | [Tools](Tools.md) | [Traceroute](Traceroute.md) | [Tasks](Tasks.md) | [Task 1](Task-1-trace.md) | [Task 2](Task-2-attacks.md) | [Notebook](nids-bgp-refresher.ipynb)
