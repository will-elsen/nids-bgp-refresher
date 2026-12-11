[README](README.md) | [Introduction](Introduction.md) | [Tools](Tools.md) | [Traceroute](Traceroute.md) | [Tasks](Tasks.md) | Task 1 ⮕ | [Task 2](Task-2-attacks.md) | [Notebook](nids-bgp-refresher.ipynb)

# Task 1 Guidance: Tracing the Route to Google Public DNS

This page provides implementation guidance for Task 1 of [nids-bgp-refresher.ipynb](nids-bgp-refresher.ipynb).

The commands themselves are in the [Traceroute](Traceroute.md) guide. This page covers how to
turn their output into an AS-level route, and what to watch for along the way.

## Finding your ASN

Utilize the ipinfo.io service to find your public IP address and ASN. It should be the first row of output. If `mtr` doesn't list the name of the ISP associated with your ASN, you can often find which organization owns an ASN by googling the AS number.

## Interpreting Traceroute output

When using `mtr`, a lot of information comes quickly. Refer to the [Traceroute guide](Traceroute.md) for guidance on interpreting it. You may find rows with little to no information: these are likely core routers that don't respond to traceroute requests in order to save time. These rows can be passed over.

When using the HE Looking glass, make sure you select the traceroute option and enter 8.8.8.8 into the IP/Hostname field. You may pick any origin router. Keep in mind your choice when answering question 4. You most likely will not get AS numbers as part of your output, but if you are curious you may use ipinfo.io to try find the ASN of the IP addresses in the path. You may still come up with no ASN.

## Counting ASes and finding the origin

- Count your ISP and the destination AS as part of the route.
- Use what you have learned about AS Paths to 
- For Q5, think about where large content networks connect to the rest of the internet, and
  what that does to the number of ASes between them and a typical ISP.

---

[README](README.md) | [Introduction](Introduction.md) | [Tools](Tools.md) | [Traceroute](Traceroute.md) | [Tasks](Tasks.md) | Task 1 ⮕ | [Task 2](Task-2-attacks.md) | [Notebook](nids-bgp-refresher.ipynb)
