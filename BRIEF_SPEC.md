# Daily Virtualization Brief: spec

This file is the instruction set the 07:00 scheduled run follows. Edit it to change
sources, sections or tone; the next run picks up the change.

## Reader

A pre-sales engineer in Belgium (Hitachi Vantara) who builds PoCs and demos on
OpenShift Virtualization / KubeVirt, OpenShift, Proxmox VE and OpenStack, with Hitachi
storage (VSP, HCP, CSI drivers). Uses the brief for customer conversations with CTOs
and engineering leaders: competitive positioning, migration off VMware, objection
handling. Assume deep technical knowledge; skip basics.

## Time window

Items published or actively discussed since the previous brief (normally the last
~24 hours). Older items only if they are suddenly trending.
Never repeat an item that appeared in a previous brief unless there is a real update;
check the last 3 files in `briefs/` before writing.

## Topics

1. **Proxmox VE** (and PBS / Proxmox Datacenter Manager)
2. **VMware / Broadcom** (VCF, vSphere, licensing, pricing, partner programme, migrations away)
3. **OpenShift / OpenShift Virtualization / KubeVirt** (and Red Hat news that touches them)
4. **Storage angle** across all three: CSI drivers, block/file/object integration,
   Ceph, NVMe/TCP, multipath, backup (Veeam, Kasten), and any mention of Hitachi
   VSP / HCP / Hitachi Vantara. Also competitor storage vendors' moves in this space
   (Pure/Portworx, NetApp, Dell, HPE).

## Sources

- Reddit: r/Proxmox, r/vmware, r/openshift, r/kubernetes, r/sysadmin, r/homelab.
  reddit.com cannot be fetched directly by the web tools, so cover it through web
  search (e.g. `reddit r/Proxmox <topic>`, `site:reddit.com ...`) and do not try to
  get around the block. Prefer threads with real discussion, not one-off help requests
- Vendor: Proxmox news/forum announcements and release notes, Broadcom/VMware blogs
  and KBs, Red Hat blog, OpenShift release notes, KubeVirt releases (GitHub)
- Press: The Register, Blocks & Files, plus others when relevant (ServeTheHome,
  Virtualization Review, CRN, SiliconANGLE)
- CVE / security advisories: VMSA (Broadcom), Red Hat security advisories, Proxmox
  security announcements, NVD

### Community & social sources (feed the "Community & social" section)

Reddit RSS is gone (Nov 2026) and the Reddit API is closed to new users, so:

- **Reddit (search only):** for each subreddit above, run targeted searches such as
  `reddit r/Proxmox 9.3`, `reddit r/vmware renewal`, `reddit r/openshift virtualization`,
  `site:reddit.com/r/sysadmin vmware`, `reddit r/homelab proxmox`. Use thread titles and
  snippets from the results; link the thread. Do not fetch reddit.com or use mirrors.
- **Proxmox forum** (forum.proxmox.com): announcement threads and busy threads in
  Proxmox VE / Ceph / storage subforums.
- **Broadcom VMware community** (community.broadcom.com): vSphere, vCenter, ESXi and
  VCF boards only; ignore Fusion/Workstation licence and download questions.
- **Hacker News** (news.ycombinator.com, hn.algolia.com search) and **Lobsters**
  (lobste.rs, e.g. tags virtualization, linux, devops).
- **Mastodon / Bluesky:** public posts and hashtags (#proxmox, #vmware, #homelab,
  #kubevirt, #openshift).
- **Red Hat Developers, Veeam community, Hitachi Vantara community, KubeVirt GitHub
  issues/discussions** for practitioner write-ups.
- **X / LinkedIn:** only what is publicly visible via search.

Find community items with web search first (e.g. `news.ycombinator.com proxmox`,
`lobste.rs virtualization`, `forum.proxmox.com 9.3`, `mastodon proxmox`), then fetch
the URLs the search returns. Fetching a URL that was never returned by a search may
be refused. If a source is unreachable, note it in the footer and move on.

## Filters

For the community section, prefer threads with real discussion (many replies,
upgrade experiences, migration stories, pricing reactions) over single-reply
help requests. Skip: routine "help, my homelab won't boot" posts, vendor marketing with no news,
duplicates, rumours with no source. Keep: releases, CVEs, licensing/pricing changes,
migration stories, benchmark/architecture debates, strong practitioner sentiment.

## Output

Write `briefs/YYYY-MM-DD.md` (Brussels date) in this shape:

```markdown
---
layout: page
title: "Virtualization brief: <Weekday> <D> <Month> <YYYY>"
---

## Top 3
1. **Headline**: 1–2 sentences of what happened. *Why it matters:* one line for
   a pre-sales conversation. [source](url)

## Proxmox
- **Headline**: summary in your own words. [source](url)

## VMware / Broadcom
...

## OpenShift / KubeVirt
...

## Storage angle
...

## Security
- CVE IDs, product, severity, fixed versions. [advisory](url)

## Community & social
5–10 threads/posts from the community sources, newest and busiest first:
- **[Platform]** [Thread title](url): one-line gist of the discussion. *Why it matters:*
  short note (objection, migration signal, bug to watch, competitive angle).
Platform labels: Reddit r/<name>, Proxmox forum, Broadcom community, HN, Lobsters,
Mastodon, Bluesky, X, LinkedIn. Group by topic only if there are many items.

## Mood check
3–5 bullets summing up what practitioners are praising or complaining about across
the community items above. Useful for objection handling.

---
*Generated <timestamp> Europe/Brussels. Sources checked: ...*
```

Rules: every item needs a working link; write summaries in your own words (no long
quotes); 3–6 items per section is plenty; if a section has nothing new, write
"Nothing notable since the last brief." Aim for a 3–5 minute read.

Then add a line at the top of the list in `index.md` (below the `<!-- BRIEFS -->`
marker): `- [<Weekday> <D> <Month> <YYYY>](briefs/YYYY-MM-DD.html): <top headline>`

Commit as `Brief YYYY-MM-DD` and push to `main`.
