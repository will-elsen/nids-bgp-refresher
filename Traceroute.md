[README](README.md) | [Introduction](Introduction.md) | [Tools](Tools.md) | Traceroute ⮕ | [Tasks](Tasks.md) | [Task 1](Task-1-trace.md) | [Task 2](Task-2-attacks.md) | [Notebook](nids-bgp-refresher.ipynb)

# Traceroute Guide: Forwarding Paths, ASNs, and Looking Glasses

This guide covers the three tools Task 1 uses: an IP-to-ASN lookup, a traceroute that shows
the forwarding path hop by hop, and a looking glass that shows a real BGP AS_PATH.

> **Note:** The commands differ between Linux/macOS and Windows PowerShell. WSL (Windows
> Subsystem for Linux) gives Windows users the Linux versions and is recommended.

## 1. Looking up an IP's ASN

### 1.1 Check your own public IP and ASN

Run these commands in your linux terminal to find your public IP address and the AS it belongs to.
```bash
curl -s https://ipinfo.io               # Linux / macOS / WSL: full JSON for your IP
curl -s https://ipinfo.io/org           # just "AS#### <ISP>"
```

For windows users, run this instead:
```powershell
curl.exe -s https://ipinfo.io/json | ConvertFrom-Json     # Windows PowerShell
```

IPInfo.org returns a json containing networking information about your ip. The `ip` field is your public IP address. The `org` field holds your ISP's ASN and name, e.g. `AS7922 Comcast Cable Communications`.

### 1.2 Checking IPs that aren't your own:

Add the address to the URL:

```bash
curl -s https://ipinfo.io/8.8.8.8/json           # Returns information about 8.8.8.8 (Google DNS)
```

Searching the same address at [bgp.he.net](https://bgp.he.net/) also shows the announcing
prefix and its origin AS.



## 2. Tracing the forwarding path

### 2.1 `mtr` with ASNs

`mtr` is short for My Traceroute, combines traceroute and ping, and with `-z` annotates each hop with its ASN.

```bash
mtr -zbw 8.8.8.8
#   -z  show AS number per hop
#   -b  show both hostname and IP
#   -w  report mode (runs a fixed number of cycles, then prints a table)
```

### 2.2 Plain traceroute

```bash
traceroute 8.8.8.8        # Linux / macOS
tracert 8.8.8.8           # Windows (no ASN column)
```

If you use a method without an ASN column, look each hop's IP up using ipinfo.io, as demonstrated above.

### 2.3 Reading the output

- Each line is one router, in order from your computer outward. The first hop or two are
  usually your home router and your ISP's access network.
- `* * *` gaps are normal — many core routers don't respond to the TTL-expired probes that
  traceroute uses.
- Private addresses (`10.x`, `172.16–31.x`, `192.168.x`) have no ASN; they belong to the
  network you are inside.
- Consecutive hops with the same ASN are one AS. The AS-level path is the sequence of
  distinct ASNs.

> **Gotcha:** Google (`AS15169`) peers extremely widely, so you will often reach it in just
> 2–4 ASes. A short path is not a sign that something went wrong.


## 3. Seeing the real BGP AS_PATH

### 3.1 Forwarding path versus BGP path

Traceroute shows where packets went. The BGP AS_PATH is what a router *chose* among the
routes it heard, by policy rather than hop count. The two often agree on the ASes but can
differ, and the path back to you may differ again.

### 3.2 Using a looking glass

A looking glass is a public web interface into a router that actually speaks BGP. At
[lg.he.net](https://lg.he.net/), pick a router location, choose a BGP route query, and enter
`8.8.8.8`. The answer lists the prefix that covers the address and the AS_PATH that router
uses to reach it. Read the AS_PATH right to left: the rightmost ASN is the origin.

The same page can run a traceroute from the chosen router: pick the traceroute command
instead and enter `8.8.8.8`. The hops it lists start at that HE router, not at your computer.

### 3.3 RIPEstat

At [stat.ripe.net](https://stat.ripe.net/), search `8.8.8.8`. The routing-status view names
the covering prefix and origin AS, and the looking-glass widget lists AS_PATHs as RIPE's route
collectors see them from many vantage points.


## 4. Quick command reference

```bash
# Who am I (BGP-wise)?
curl -s https://ipinfo.io/json          # full JSON for your IP
curl -s https://ipinfo.io/org           # just "AS#### <ISP>"

# Forwarding path to Google DNS, with ASNs
mtr -zbw 8.8.8.8                         # Linux/macOS/WSL
tracert 8.8.8.8                          # Windows (no ASN column)

# Look up any IP's ASN
curl -s https://ipinfo.io/8.8.8.8/json

# Real BGP AS_PATH: bgp.he.net / stat.ripe.net / lg.he.net (web)
```

[README](README.md) | [Introduction](Introduction.md) | [Tools](Tools.md) | Traceroute ⮕ | [Tasks](Tasks.md) | [Task 1](Task-1-trace.md) | [Task 2](Task-2-attacks.md) | [Notebook](nids-bgp-refresher.ipynb)
