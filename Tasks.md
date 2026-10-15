[README](README.md) | [Introduction](Introduction.md) | [Datasets](Datasets.md) | [Traceroute](Traceroute.md) | Tasks ⮕ | [Task 1](Task-1-trace.md) | [Task 2](Task-2-attacks.md) | [Notebook](nids-bgp-refresher.ipynb)

# Tasks

Complete the tasks below in order. All tasks are performed inside [nids-bgp-refresher.ipynb](nids-bgp-refresher.ipynb) — there is no code to write; answer each question in the markdown answer slot that follows it.

---

## Task 0: Setup

- step 1. Access NRP's JupyterHub: [How to access NRP](https://www.caida.org/projects/nids/how-to/nrp-access/)
- step 2. Upload `nids-bgp-refresher.ipynb` and open it

> **Note:** Run every Task 1 command on your own computer, on the network you normally use.
> The exercise traces the path from *your* ISP; a traceroute run on NRP would trace NRP's
> network instead. The notebook on NRP only records your results.

- [ ] Verify that the notebook opens on NRP and that you can edit and save an answer slot
- [ ] Verify that `curl -s https://ipinfo.io/json` returns your public IP on your own computer
- [ ] Verify that `mtr`, `traceroute`, or `tracert` runs on your own computer

---

## Task 1: Trace the Route to Google Public DNS

Detailed guidance: [Task 1 — Tracing the route](Task-1-trace.md)

Trace the path from your own public IP to Google's public DNS server, `8.8.8.8`, and
reconstruct the AS-level route — first as packets actually flow (traceroute), then as BGP
really sees it (a looking glass).

### Task 1.1 — Find your ASN

Look up your public IP and the AS that announces it.

- [ ] **Q1** What is your public IP address, and what is the ASN and provider name of your ISP?

### Task 1.2 — Identify the destination ASN

Look up the AS that announces `8.8.8.8`.

- [ ] **Q2** Which ASN announces `8.8.8.8`, which prefix covers it, and which organization operates that AS?

### Task 1.3 — Traceroute the forwarding path

Run `mtr -zbw 8.8.8.8` (or `traceroute` / `tracert` plus per-hop ASN lookups) and map each
responding hop to its AS.

- [ ] **Q3** List the ASes on your forwarding path to `8.8.8.8` in order, with each AS's name. Which hops did not respond, and which hops had no ASN?

### Task 1.4 — Reconstruct the AS-level route

Line up what you found, then query a looking glass for the BGP route to `8.8.8.8`.

- [ ] **Q4** Write out the AS-level route from your ISP to Google (start, middle, destination). How does it compare with the AS_PATH a looking glass reports for `8.8.8.8`, and why might the two differ?
- [ ] **Q5** How many ASes did the route take? Why is the path to Google often this short?
- [ ] **Q6** Which AS is the origin AS for the prefix covering `8.8.8.8`, and how do you identify the origin from an AS_PATH?

---

## Task 2: Routing Attacks

Detailed guidance: [Task 2 — Routing attacks](Task-2-attacks.md)

Study the three classes of routing attacks that BGP's trust-by-default design permits, then
research documented real-world incidents.

### Task 2.1 — Think like an attacker

Everything in BGP runs on trust: neighbors believe whatever an AS announces.

- [ ] **Q7** Imagine you were in charge of a network. What are a couple of ways you could steal or reroute other networks' traffic? What might go wrong by accident, and who would notice, and how?

### Task 2.2 — A real prefix hijack

- [ ] **Q8** Research a real-world prefix hijacking incident, malicious or accidental. Give an overview of the attack, its impacts, and explain why it is an example of prefix hijacking.

### Task 2.3 — A real sub-prefix hijack

- [ ] **Q9** Research a real-world sub-prefix hijacking incident, malicious or accidental. Give an overview of the attack, its impacts, and explain why it is an example of sub-prefix hijacking.

### Task 2.4 — A real AS_PATH manipulation

- [ ] **Q10** Research a real-world AS_PATH manipulation incident. Give an overview of the attack, its impacts, and explain why it is an example of AS_PATH manipulation.

### Task 2.5 — How would you stop these attacks?

For each attack type, name the lie the attacker tells, and propose one way an AS
administrator could disprove that false information or protect their own resources from
being impersonated — whether the attack happens by accident or by malice.

- [ ] **Q11** Prefix hijacking: what lie does it tell, and what is your idea for preventing it?
- [ ] **Q12** Sub-prefix hijacking: what lie does it tell, and what is your idea for preventing it?
- [ ] **Q13** AS_PATH manipulation: what lie does it tell, and what is your idea for preventing it?

[README](README.md) | [Introduction](Introduction.md) | [Datasets](Datasets.md) | [Traceroute](Traceroute.md) | Tasks ⮕ | [Task 1](Task-1-trace.md) | [Task 2](Task-2-attacks.md) | [Notebook](nids-bgp-refresher.ipynb)
