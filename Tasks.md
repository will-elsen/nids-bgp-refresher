[README](README.md) | Tasks ⮕ | [BGP Refresher](bgp_refresher.md) | [Trace Exercise](bgp_trace_exercise.md) | [BGP Attacks](bgp_attacks.md)

# Tasks

Complete the tasks below in order. Both tasks are written answers recorded directly in the
module's markdown files; there is no code to run.

## Task 1: Read the BGP Refresher and Complete the Trace Exercise

Detailed Guidance → [Task 1 (refresher)](bgp_refresher.md), [Task 1 (trace exercise)](bgp_trace_exercise.md)

Completed in [bgp_refresher.md](bgp_refresher.md) and
[bgp_trace_exercise.md](bgp_trace_exercise.md). Read how BGP stitches the internet
together — ASes, prefix announcements, AS_PATH propagation, and best-path selection —
and notice that all of it runs on trust. Then trace the path from your own public IP to
Google's public DNS (8.8.8.8, AS15169) and reconstruct the AS-level route — first as
packets actually flow (traceroute), then as BGP really sees it (looking glasses).

- [ ] In the refresher's *Something to think about* section, write down a couple of ways
      you could steal or reroute traffic if you ran a network
- [ ] Step 1: record your public IP and your ISP's ASN
- [ ] Step 2: record the destination ASN for 8.8.8.8
- [ ] Step 3: record the AS hops of the forwarding path from `mtr`/`traceroute`
- [ ] Step 4: reconstruct the AS-level route and reflect on how many ASes it took and
      which AS is the origin

## Task 2: Read BGP Attacks

Detailed Guidance → [Task 2](bgp_attacks.md)

Completed in [bgp_attacks.md](bgp_attacks.md). Study the three classes of routing
attacks that BGP's trust-by-default design permits, then research documented real-world
incidents.

- [ ] Research and write up a real-world **prefix hijacking** incident — an overview of
      the attack, its impacts, and why it is an example of this attack type
- [ ] Research and write up a real-world **sub-prefix hijacking** incident, covering the
      same three points
- [ ] Research and write up a real-world **AS_PATH manipulation** incident, covering the
      same three points
- [ ] Fill in the synthesis table: for each attack type, the lie it tells and your idea
      for preventing it

[README](README.md) | Tasks ⮕ | [BGP Refresher](bgp_refresher.md) | [Trace Exercise](bgp_trace_exercise.md) | [BGP Attacks](bgp_attacks.md)
