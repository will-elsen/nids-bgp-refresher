[README](README.md) | [Introduction](Introduction.md) | [Tools](Tools.md) | [Traceroute](Traceroute.md) | [Tasks](Tasks.md) | [Task 1](Task-1-trace.md) | Task 2 ⮕ | [Notebook](nids-bgp-refresher.ipynb)

# Task 2 Guidance: Routing Attacks

The attack mechanics are in the Introduction under *Task 2 Background: Routing Attacks*. This
page provides guidance for finding good incidents, how to classify them, and how to think about preventing attacks.

## Brainstorming as an attacker

For Q6, start from the two things a BGP announcement claims: who originates a prefix, and
which ASes the route crossed. Ask what you could gain by lying about each, and what an honest
mistake in each would look like. Then ask who outside your network would see the effect first.

## Finding documented incidents

Good incident write-ups come from organizations that watch the global routing table and
publish analyses:

- Routing-monitoring and network-analytics companies' blogs, such as Kentik's and Cloudflare's
- Network operator and registry analyses, such as RIPE Labs articles
- Incident reports from internet-measurement firms, including archived Renesys/Dyn research posts
- Conference talks and papers about routing security

Prefer a source that shows the actual announcements: the prefixes, the ASNs involved, and the
timeline. A news article alone rarely tells you which attack type it was. AI can be very useful for researching events such as these, but take care to validate that the sources you find are high quality.

## Classifying an incident

Think about what went wrong in the incident:

| What you see | Attack type |
| --- | --- |
| The same prefix announced by the wrong origin AS | Prefix hijack |
| A more-specific piece of the victim's prefix announced by another AS | Sub-prefix hijack |
| An AS_PATH that names ASes the route never crossed, or hides ones it did | AS_PATH manipulation |

Not all incidents are malicious. Keep in mind that sometimes ASes will accidentally announce routes that aren't theirs, or announce a more specific prefix than they should.

## Thinking about prevention

For Q10–Q12, explain what exactly is wrong in each kind of incident, then ask what you could do to verify that kind of information:

- How could you verify that a prefix is being announced by its real owner?
- How can you know how large of a prefix should be announced by an AS?
- How could you verify that an AS Path hasn't been changed?

For these questions, any well-thought-out idea about how to prevent these incidents will be accepted.

---

[README](README.md) | [Introduction](Introduction.md) | [Tools](Tools.md) | [Traceroute](Traceroute.md) | [Tasks](Tasks.md) | [Task 1](Task-1-trace.md) | Task 2 ⮕ | [Notebook](nids-bgp-refresher.ipynb)
