[README](README.md) | [Introduction](Introduction.md) | [Datasets](Datasets.md) | [Traceroute](Traceroute.md) | [Tasks](Tasks.md) | [Task 1](Task-1-trace.md) | Task 2 ⮕ | [Notebook](nids-bgp-refresher.ipynb)

# Task 2 Guidance: Routing Attacks

This page provides implementation guidance for Task 2 of [nids-bgp-refresher.ipynb](nids-bgp-refresher.ipynb).

The attack mechanics are in the Introduction under *Task 2 Background: Routing Attacks*. This
page covers how to find good incidents, how to classify them, and how to approach the
prevention questions.

---

## Brainstorming as an attacker

For Q7, start from the two things a BGP announcement claims: who originates a prefix, and
which ASes the route crossed. Ask what you could gain by lying about each, and what an honest
mistake in each would look like. Then ask who outside your network would see the effect first.

---

## Finding documented incidents

Good incident write-ups come from organizations that watch the global routing table and
publish analyses:

- Routing-monitoring and network-analytics companies' blogs, such as Kentik's and Cloudflare's
- Network operator and registry analyses, such as RIPE Labs articles
- Incident reports from internet-measurement firms, including archived Renesys/Dyn research posts
- Conference talks and papers about routing security

Prefer a source that shows the actual announcements: the prefixes, the ASNs involved, and the
timeline. A news article alone rarely tells you which attack type it was.

---

## Classifying an incident

Compare what was announced with what was legitimate:

| What you see | Attack type |
| --- | --- |
| The same prefix announced by the wrong origin AS | Prefix hijack |
| A more-specific piece of the victim's prefix announced by another AS | Sub-prefix hijack |
| An AS_PATH that names ASes the route never crossed, or hides ones it did | AS_PATH manipulation |

> **Gotcha:** Many famous "hijacks" are actually **route leaks** — a network re-announcing
> routes it legitimately learned to neighbors it should not have. A leak keeps the true origin
> and true path, so it is none of the three attack types above. Check that your incident
> involves a false origin or a false path before you use it.

> **Note:** An incident can be accidental. A misconfiguration that announces someone else's
> prefix is still a prefix hijack in mechanism; say in your write-up whether the cause was
> malicious, accidental, or disputed.

---

## Thinking about prevention

For Q11–Q13, name the false claim first, then ask what evidence could disprove it:

- Who is the one party that knows the truth about a prefix's legitimate origin, and how could
  they publish it so any network could check?
- How large a prefix should a legitimate origin ever announce? How could the owner say so?
- Who can vouch for each hop of an AS_PATH, and what would it take for a receiving router to
  check every hop?

A good answer says who publishes what, and who checks it.

---

## What Your Write-Up Should Address

- **Q7** A couple of ways you could steal or reroute traffic, what could go wrong by accident, and who would notice and how.
- **Q8** A real prefix hijack: overview, impacts, and why it is a prefix hijack.
- **Q9** A real sub-prefix hijack: overview, impacts, and why it is a sub-prefix hijack.
- **Q10** A real AS_PATH manipulation: overview, impacts, and why it is AS_PATH manipulation.
- **Q11** The lie a prefix hijack tells, and your prevention idea.
- **Q12** The lie a sub-prefix hijack tells, and your prevention idea.
- **Q13** The lie an AS_PATH manipulation tells, and your prevention idea.

[README](README.md) | [Introduction](Introduction.md) | [Datasets](Datasets.md) | [Traceroute](Traceroute.md) | [Tasks](Tasks.md) | [Task 1](Task-1-trace.md) | Task 2 ⮕ | [Notebook](nids-bgp-refresher.ipynb)
