[README](README.md) | [Introduction](Introduction.md) | [Datasets](Datasets.md) | [Traceroute](Traceroute.md) | [Tasks](Tasks.md) | Task 1 ⮕ | [Task 2](Task-2-attacks.md) | [Notebook](nids-bgp-refresher.ipynb)

# Task 1 Guidance: Tracing the Route to Google Public DNS

This page provides implementation guidance for Task 1 of [nids-bgp-refresher.ipynb](nids-bgp-refresher.ipynb).

The commands themselves are in the [Traceroute](Traceroute.md) guide. This page covers how to
turn their output into an AS-level route, and what to watch for along the way.

---

## Two views of one path

You collect the route twice. Traceroute gives the **forwarding path**: the routers your packets
crossed, which you map to ASes. A looking glass gives a **BGP AS_PATH**: the route a real BGP
router selected. Q4 asks you to compare them, so keep both results.

> **Note:** The looking-glass router is not your ISP's router. Its AS_PATH starts from
> wherever that router sits, so expect its first ASes to differ from yours. Compare the
> ASes near the destination, and the origin.

---

## From hops to ASes

- Work through your traceroute output hop by hop and write down the ASN of each responding
  router, from `mtr -z` or a per-hop lookup.
- Collapse consecutive hops in the same AS into one entry. The AS-level route is the list of
  distinct ASNs in order.
- Record the AS name with each ASN — the `org` field from IPinfo gives both.

> **Gotcha:** Hops with private addresses, and hops that never answered, have no ASN. Note
> them, but do not invent an AS for them. If the ASes on either side of a `* * *` gap are the
> same, the gap is almost certainly inside that AS.

---

## Counting ASes and finding the origin

- Count your ISP and the destination AS as part of the route.
- An AS_PATH lists ASes from the nearest neighbor (left) to the origin (right). Use that rule
  for Q6, and check it against the origin AS reported for `8.8.8.8` in Task 1.2.
- For Q5, think about where large content networks connect to the rest of the internet, and
  what that does to the number of ASes between them and a typical ISP.

---

## What Your Write-Up Should Address

- **Q1** Your public IP, your ISP's ASN, and the provider name.
- **Q2** The ASN, covering prefix, and operating organization for `8.8.8.8`.
- **Q3** The ordered list of ASes on your forwarding path, with names, plus the non-responding hops and hops without an ASN.
- **Q4** Your AS-level route, the looking glass's AS_PATH, and why they might differ.
- **Q5** The number of ASes on the route, and why paths to Google tend to be short.
- **Q6** The origin AS for `8.8.8.8`'s prefix, and how an AS_PATH identifies the origin.

[README](README.md) | [Introduction](Introduction.md) | [Datasets](Datasets.md) | [Traceroute](Traceroute.md) | [Tasks](Tasks.md) | Task 1 ⮕ | [Task 2](Task-2-attacks.md) | [Notebook](nids-bgp-refresher.ipynb)
