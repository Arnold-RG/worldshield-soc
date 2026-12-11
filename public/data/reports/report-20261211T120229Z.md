# WorldShield SOC report

- Report generated: 2026-12-11T12:02:40Z (rule-based analyst).
- Snapshot generated: 2026-12-11T12:02:29Z.
- Label: Near-real-time cached threat activity from public feeds.
- This is a near-real-time cached snapshot built by the fetch job. It is not a live attack stream.

## Executive summary

WorldShield SOC refreshed its public-feed cache at 2026-12-11T12:02:29Z. 7 of 9 feeds returned data. Figures below are counts from those cached parses, not a live detection stream.
The parse includes 5 Feodo Tracker C2 addresses; 1,757 Spamhaus DROP networks; 482 ASN-DROP listings; 232,197 DShield source addresses (686,873,739 sensor reports, about the last 30 days); 1,825 CISA KEV catalog entries.
The highest DShield source-address counts, by country of the source and not of a victim, are United States of America (55,991 source addresses), People's Republic of China (33,631 source addresses), Russia (10,729 source addresses), Canada (7,894 source addresses), Brazil (7,126 source addresses).
The most frequently tagged malware families in this cache are QakBot (4), Emotet (1).
The newest CISA KEV entry in this cache is CVE-2026-136858 (JetBrains TeamCity Authorization Bypass Through User-Controlled Key Vulnerability), added 2026-12-10. 1 of the listed recent entries are tagged for known ransomware use.
Feeds that did not return usable data in this run: abuse.ch URLhaus, abuse.ch ThreatFox. Treat those panels as stale.
No fetched feed publishes a victim or target country, so this report does not rank target countries or draw attack paths.

## Trends

Each bar counts timestamps carried by the feeds during that hour of this cache window. An empty bar means those feeds had no timestamp then, not that an attack did not happen.
No feed timestamps fell inside this 24-hour cache window, so the timeline is empty. That is a property of the stamps, not evidence that nothing happened.
Threat-type counts over the full parse, not only the 24-hour window: drop-listing (1,757), phishing (300), sensor-source (100), QakBot (4), Emotet (1).

## Top threats

**Source countries (DShield source addresses, about 30 days of sensor reports):**
- United States of America (US): 55,991 — DShield source addresses located in this country.
- People's Republic of China (CN): 33,631 — DShield source addresses located in this country.
- Russia (RU): 10,729 — DShield source addresses located in this country.
- Canada (CA): 7,894 — DShield source addresses located in this country.
- Brazil (BR): 7,126 — DShield source addresses located in this country.
- Pakistan (PK): 7,037 — DShield source addresses located in this country.
- United Kingdom (GB): 6,557 — DShield source addresses located in this country.
- Germany (DE): 6,310 — DShield source addresses located in this country.
**Malware families (from tags the feeds themselves published):**
- QakBot: 4 indicators in the full parse.
- Emotet: 1 indicators in the full parse.
**Autonomous systems (from feed-published ASN fields and Spamhaus ASN-DROP):**
- AS14061 (DIGITALOCEAN-ASN, country US): 2 listings or indicators.
- AS14618 (AMAZON-AES, country US): 2 listings or indicators.
- AS9370 (SAKURA-B SAKURA Internet Inc., country JP): 1 listings or indicators.
- AS245 (PRC-AS, country US): 1 listings or indicators.
- AS2601 (RADIOLINK-AS, country UA): 1 listings or indicators.
- AS2702 (INTERSERVE, country US): 1 listings or indicators.
- AS3507 (IPSWAT_TEAM, country US): 1 listings or indicators.
- AS3563 (PILOT-ASN, country US): 1 listings or indicators.
- AS5060 (DE-KAT, country NL): 1 listings or indicators.
- AS5061 (DRH-RND, country NL): 1 listings or indicators.
**Local triage severity on parsed events:** high 1,762, medium 319, low 81. See the method section for how these labels are assigned.
**Recent CISA Known Exploited Vulnerabilities (catalog dates, not exploit timestamps):**
- CVE-2026-136858: JetBrains TeamCity Authorization Bypass Through User-Controlled Key Vulnerability (JetBrains TeamCity), added 2026-12-10, ransomware campaign use: Unknown.
- CVE-2026-147577: Fortinet FortiAnalyzer and FortiManager Improper Authentication Vulnerability (Fortinet FortiAnalyzer and FortiManager), added 2026-12-10, ransomware campaign use: Unknown.
- CVE-2026-0342: Palo Alto PAN-OS Improper Verification of Cryptographic Signature Vulnerability (Palo Alto Networks PAN-OS), added 2026-12-10, ransomware campaign use: Unknown.
- CVE-2026-105519: Microsoft Windows Improper Resolution of Path Equivalence Vulnerability (Microsoft Windows), added 2026-12-10, ransomware campaign use: Unknown.
- CVE-2026-23871: Meta Platforms WhatsApp Improper Input Validation Vulnerability (Meta Platforms WhatsApp), added 2026-12-09, ransomware campaign use: Unknown.
- CVE-2026-52910: Linux Kernel BPF Reuseport Race Condition Vulnerability (Linux Kernel), added 2026-12-09, ransomware campaign use: Unknown.
- CVE-2026-142748: Microsoft .NET Framework Code Injection Vulnerability (Microsoft .NET Framework), added 2026-12-09, ransomware campaign use: Known.
- CVE-2026-145717: F5 BIG-IP APM Improper Neutralization of Directives in Dynamically Evaluated Code ('Eval Injection') Vulnerability (F5 BIG-IP APM), added 2026-12-09, ransomware campaign use: Unknown.

## Recommended actions

1. Prioritize patching of the newest CISA KEV entries in this cache (CVE-2026-136858, CVE-2026-147577, CVE-2026-0342, CVE-2026-105519, CVE-2026-23871, CVE-2026-52910). Confirm exposure against local inventory before treating a CVE as relevant.
2. Give earlier attention to KEV items with known ransomware campaign use: CVE-2026-142748.
3. Block Feodo Tracker C2 addresses at the perimeter and review outbound traffic to those hosts. The Feodo country field is the location of the C2 address, not a victim country.
4. Apply Spamhaus DROP and ASN-DROP listings only under Spamhaus terms, and only as a network-control input. Do not republish the raw lists.
5. Hunt in local telemetry for the malware families that appear most often in this cache: QakBot, Emotet. Family names are the ones the feeds published.
6. Treat DShield country totals as sensor-reported source volume over about 30 days, not as a live attack count and not as attribution of a campaign to a government.
7. Investigate the failed feed fetch(es) (urlhaus, threatfox) and do not make operational decisions from empty panels for those sources.
8. Correlate every indicator with local logs before blocking or escalating. This cache is a near-real-time public-feed snapshot, not a substitute for internal detection.
9. Do not draw source-to-target attack paths from this data: the fetched feeds do not name a target country.

## Method and caveats

This report was produced by a deterministic rule-based analyst that reads only the cached snapshot.
It does not invent events, countries, malware families, ASNs, or source-to-target arcs.
This is a near-real-time cached snapshot built by the fetch job. It is not a live attack stream.
No fetched feed publishes a target country. DShield's target field counts destination addresses worldwide for sources located in a country, so it is not ranked here as a target country.
No arcs are drawn. A feed would have to name a source country and a target country on the same report. These feeds do not.
Severity is a local triage heuristic derived from published feed fields (for example ThreatFox confidence, Feodo C2 role, or CISA ransomware use). It is not a vendor-assigned score.
The indicator table keeps the newest rows from each feed, up to a cap. Country totals, malware-family totals, ASN totals, and the unfiltered 24 hour chart use the full parse.
IP countries that a feed does not already publish come from DB-IP Country Lite (CC BY 4.0), which is a country locator, not a street address and not a victim.
An optional LLM enrichment, when enabled, is appended in a separate section and must not override these facts.
