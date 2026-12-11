[README](README.md) | [Introduction](Introduction.md) | Tools ⮕ | [Traceroute](Traceroute.md) | [Tasks](Tasks.md) | [Task 1](Task-1-trace.md) | [Task 2](Task-2-attacks.md) | [Notebook](nids-bgp-refresher.ipynb)

# Tools

### Traceroute

Trace route is an tool installed on most machines by default that allows you to trace the path your traffic takes from your computer to a specified host. For example, running `mtr 8.8.8.8` will output the path your traffic took from your machine to 8.8.8.8, which is Google DNS.

`mtr` is the preferred traceroute tool for macOS or Linux, but is not installed on most machines by default. To install it, run `sudo apt install mtr` on Ubuntu/Debian Linux, or `brew install mtr` on macOS. On Windows, install WSL.

Your `mtr` output will tell you the following things on each line of output:

| Name | Type | Description |
| --- | --- | --- |
| Hop | integer | Position along the path, counting from your computer (1 is usually your home router) |
| IP | IPv4 address | Address of the router interface that answered; `* * *` when nothing answered |
| ASN | string | AS that announces the router's address (`mtr -z` only), e.g. `AS7922`; `AS???` when unknown |
| Loss% | float | Share of probes to this hop that got no answer (`mtr` only) |
| Host | string | Reverse-DNS hostname of the router that answered, if it has one |
| RTT | float (ms) | Round-trip time to the hop; `mtr` reports last, average, best, and worst |

### IPinfo

A public IP-geolocation and IP-to-ASN lookup service [ [webpage](https://ipinfo.io/) ].
`https://ipinfo.io/json` describes the address your request comes from; `https://ipinfo.io/<ip>/json`
describes any other address. No account is needed for occasional lookups.

| Name | Type | Description |
| --- | --- | --- |
| ip | string | The IP address described |
| hostname | string | Reverse-DNS name of the address, if any |
| city, region, country | string | Approximate location of the address |
| loc | string | Approximate latitude,longitude |
| org | string | Announcing AS and its name, e.g. `AS15169 Google LLC` |
| postal | string | Postal code of the approximate location |
| timezone | string | Time zone of the approximate location |

### Hurricane Electric BGP Toolkit and Looking Glass

Hurricane Electric (`AS6939`) publishes a web view of its global BGP table and a looking glass
into its own routers [ [BGP toolkit](https://bgp.he.net/) | [looking glass](https://lg.he.net/) ].
Searching an IP or ASN at `bgp.he.net` shows the announcing prefix and origin AS; the looking
glass runs a BGP route query on a real HE router and returns the AS_PATH that router uses.

| Name | Type | Description |
| --- | --- | --- |
| Prefix | CIDR | The most specific announced prefix covering the address |
| Origin AS | ASN | The AS that originates the prefix (rightmost ASN of the AS_PATH) |
| Description | string | The registered name of the prefix or AS |
| AS_PATH | list of ASNs | Looking glass only: the path from the queried router to the origin, leftmost = next AS |
| Next hop | IP address | Looking glass only: the neighbor the router forwards to |

### RIPEstat

The RIPE NCC's public routing-data portal  [webpage](https://stat.ripe.net/). Searching an
IP, prefix, or ASN shows its routing status, the origin AS seen by RIPE's route collectors, and
a looking-glass widget listing the AS_PATHs those collectors hold.

| Name | Type | Description |
| --- | --- | --- |
| Resource | string | The IP, prefix, or ASN queried |
| Origin AS | ASN | The AS seen originating the covering prefix |
| Prefix | CIDR | The announced prefix covering the queried address |
| Peer | ASN / IP | Looking-glass widget: the collector peer that supplied the route |
| AS path | list of ASNs | Looking-glass widget: the BGP AS_PATH that peer reports |

[README](README.md) | [Introduction](Introduction.md) | Tools ⮕ | [Traceroute](Traceroute.md) | [Tasks](Tasks.md) | [Task 1](Task-1-trace.md) | [Task 2](Task-2-attacks.md) | [Notebook](nids-bgp-refresher.ipynb)
