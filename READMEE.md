OSINT Investigation Report: Cross-Platform Audience Migration & Infrastructure Attribution
Case ID: OSINT-2026-01
Date: 10 December 2026
Analyst: Youssef Emad (Joe)
Discipline: Digital Infrastructure & Cross-Platform Threat Intelligence
Tools Used: ViewDNS.info, bgp.he.net, crt.sh, Yandex.com
Confidence Level: High (Verified via Passive IP, BGP & DNS Logs; Secondary Context Separated)
1. Executive Summary
This investigation traces cross-platform audience migration pathways linking the `wargonzo`
Telegram channel (post `38665`) to `web.max.ru`, then attributes the domain's underlying hosting
and routing infrastructure using `ViewDNS.info`, `bgp.he.net`, and `crt.sh`. Passive records confirm
Russian-hosted IP addresses in Moscow (`155.212.204.78`, `155.212.204.193`, `155.212.204.143`)
announced under `AS47764` (`155.212.192.0/20`, `LLC VK`), while noting a `WINDSTREAM` label
discrepancy in the historical IP-owner column and isolating `Yandex.com` screenshots as
background context.
2. Investigation Scope & Methodology
1. Source & Funnel Capture: Record `https://t.me/wargonzo`, `https://t.me/s/wargonzo/38665`,
and target web interface `web.max.ru` with visual captures.
2.Passive IP History (`ViewDNS.info`):
Collect historical IP resolutions, locations, and owner labels for `web.max.ru’.
3. BGP & ASN Attribution:(`bgp.he.net`): Verify prefix announcements, Origin AS, and entity
ownership for a resolved IP.
4. Certificate Transparency (`crt.sh`): numerate TLS/SSL certificates and subdomains for
`web.max.ru` / `max.ru`.
5. Contextual Separation (`Yandex.com`): Archive
search captures in a dedicated context section.
3. Key Findings
3.1. Funnel & Target Interface
Origin & Post: `https://t.me/wargonzo` and `https://t.me/s/wargonzo/38665` — *Attach screenshot
3.2. Passive IP History & Hosting Discrepancy (`ViewDNS.info`)
Historical IP lookups for `web.max.ru` show three Moscow-located addresses (`155.212.204.78`,
`155.212.204.193`, `155.212.204.143`) with a `LAST SEEN ON THIS IP` date of `2026-05-27`,
alongside a `WINDSTREAM` owner label in the IP-history view that conflicts with the BGP
announcement and must be flagged as a source-discrepancy note rather than silent agreement
3.3. BGP Routing & ASN Attribution (`bgp.he.net`)
`155.212.204.78` is announced by `AS47764`** under prefix `155.212.192.0/20`** attributed to `LLC
VK`**, with the capture also noting `Address has 0 hosts associated with it.`[span_19](start_span)
[span_19](end_span)
3.4. Certificate Transparency (`crt.sh`)
Query & Scope: Document the exact `crt.sh` search string used for `web.max.ru` / `max.ru`, key
SANs/subdomains, and earliest/latest issuance dates.
3.5. Background Context (Non-Attribution)
Four `Yandex.com` search screenshots (`IMG_2109.png`–`IMG_2112.png`) cover Belarus–Ukraine/
Russia border coverage and family-reunification articles.
---
4. Analytical Assessment:
Attribution Strength: Combining `ViewDNS.info` IP history with `bgp.he.net` (`AS47764` / `LLC VK`)
anchors the Moscow IP space more reliably than a single lookup.
5. Strategic & Governance Takeaway
Pairing outbound funnel links with permalinked DNS/BGP captures—and separating tangential
search screenshots into a context block—keeps attribution defensible during technical review and
highlights third-party metadata discrepancies early.
