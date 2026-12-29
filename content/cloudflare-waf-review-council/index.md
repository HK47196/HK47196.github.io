+++
title = 'Using a 3-Agent Review Council to Safely Deploy Cloudflare WAF Rules Against Residential Botnets'
date = 2026-12-11T12:49:45-05:00
layout = 'case-study'
draft = false

[[glance]]
label = "Scale"
text = "85.8M HTTP requests and 11 TB served in 30 days (59.6% cached)"

[[glance]]
label = "Problem"
text = "residential proxy botnets rotating across ISP and broker-leased ranges"

[[glance]]
label = "Process"
text = "3-agent review council (safety, BGP/RIR/RPKI, WAF architecture) before human approval"

[[glance]]
label = "Verification"
text = "atomic JSON deploy, Request Tracer checks, and live firewall-event telemetry"
+++

Naive IP and ASN blocklists break down as soon as hostile traffic rotates through residential ISP space or broker-leased IPv4 ranges.

I operate a client's production web platform solo across two Linux servers behind Cloudflare. Over a recent 30-day window, the platform handled 85.8 million HTTP requests and 11 TB of data transfer, with 59.6% (6 TB) served from cache. A large share of that traffic comes from waves of residential proxy bots, and a sloppy WAF rule can easily 403 legitimate office workers or mobile guests.

To keep ongoing rule changes safe, I built a 3-agent AI review council that audits proposed Cloudflare WAF rules before I approve an atomic deployment.

{{< flow title="Review and deploy loop" items="traffic anomaly|3-agent council audit|human approval|Python JSON build|atomic Cloudflare deploy|Request Tracer & live telemetry" >}}

## Why a Single Agent Wasn't Enough

A single prompt asked to block an active bot wave optimizes for stopping the attack and routinely misses collateral damage. It will suggest blocking an entire transit ASN or matching a broad User-Agent substring without checking who else shares that network or header pattern.

Instead of letting one model draft and approve a rule, every proposed change goes through three separate reviewers with narrow scopes:

1. **False-Positive & Safety Auditor:** Checks how a rule affects real browsers, mobile CGNAT users, corporate firewalls, IPv6 traffic, and edge-case User-Agent strings.
2. **BGP & RIR Attribution Auditor:** Verifies exact CIDR boundaries, RIR ownership (ARIN, RIPE, APNIC, LACNIC, AFRINIC), broker-leased ranges, and RPKI ROAs so unrelated organizations aren't swept into a block.
3. **WAF Architecture & Game-Theory Reviewer:** Simplifies boolean and CIDR structure losslessly and evaluates how attackers are likely to pivot next.

The council does not deploy anything on its own. It outputs a consensus verdict and refined rule diff that still requires my approval before anything touches production.

## Three Catches from One Review Cycle

*(Hostnames, routes, ASNs, and IP ranges below are anonymized with reserved placeholders.)*

### 1. Unanimous 3-0 Veto on Blanket-Blocking a Tier-1 ASN

During an attack wave, sampled proxy hits originated from a major Tier-1 transit ASN (`AS64496`) and mapped to known proxy providers. The obvious fix was adding `AS64496` to the hard-block rule.

The council vetoed that 3-0. That transit provider originates more than 2,000 prefixes, including corporate DIA and managed SD-WAN offices. Adding `http.request.version ne "HTTP/3"` does not protect those users either, because corporate firewalls routinely block UDP/443, forcing real office browsers onto HTTP/2. A bare ASN block would also catch IPv6 traffic.

**Fix:** Move `AS64496` to the Interactive Challenge rule instead of hard-blocking it. That still traps the proxy hits while giving legitimate office users 1-click recovery.

### 2. Android "Desktop Site" Edge Case

One proposed challenge clause targeted `X11; Linux` Chrome traffic over non-HTTP/3 IPv4.

The False-Positive Auditor caught a browser quirk: Android Chrome in "Desktop site" mode sends an `X11; Linux x86_64 ... Chrome/...` User-Agent with neither `Mobile` nor `Android` in the string. Without an exemption, real mobile guests falling back to HTTP/2 over IPv4 CGNAT would hit the challenge.

**Fix:** Scope the clause to `Chrome/` and exempt requests whose `Sec-CH-UA-Platform` Client Hint identifies Android:

```text
(http.host eq "example.com" and ip.src in {0.0.0.0/0} and http.request.version ne "HTTP/3" and http.user_agent contains "X11; Linux" and http.user_agent contains "Chrome/" and not lower(http.request.headers["sec-ch-ua-platform"][0]) contains "android")
```

That keeps the rule targeted while sparing Android Desktop-site users, HTTP/3, IPv6, Linux Firefox, and Chromebooks.

### 3. Splitting a Mixed `/20` via BGP and RIR Attribution

One candidate block on a regional ISP ASN (`AS64497`) was a `/20` prefix (`198.18.0.0/20`). Before approving it, the BGP & RIR Auditor checked the underlying allocations and found unrelated organizations in the lower `/21` (`198.18.0.0/21`).

**Fix:** Narrow the block to the upper `/21` (`198.18.8.0/21`, covering only the observed proxy range) and consolidate other adjacent verified proxy `/21` ranges into a single `/19` backed by valid RPKI ROAs. Remaining broker-leased ranges were checked against RIR records to confirm zero overlap with residential US cable subscribers, and wrapped in `ne "HTTP/3"` as a hedge against future IP lease rotation. Before building the final ruleset, the Architecture Reviewer also collapsed adjacent `/16` pairs into `/15`s and factored repeated `ne "HTTP/3"` clauses so the expression stayed clean and logically equivalent.

## Deployment and Verification Loop

1. **Council Review & Approval:** The 3-agent council audits the proposed rule diff; I review the catches and approve the refined plan.
2. **Build:** A Python script compiles the approved rules into a JSON ruleset (`build_rules.py` -> `waf_rules.json`).
3. **Atomic Deploy:** Existing rule IDs and product settings are preserved across an atomic ruleset update.
4. **Trace & Verify Live:** I run Cloudflare Request Tracer checks against representative benign and hostile request profiles, then watch live `firewallEventsAdaptive` telemetry for 90 seconds to confirm hits match expectations and legitimate traffic isn't spiking in blocks.

Splitting safety, BGP attribution, and rule architecture into separate adversarial passes catches real production mistakes that a single prompt misses, while keeping final deployment behind a human gate and live telemetry verification.
