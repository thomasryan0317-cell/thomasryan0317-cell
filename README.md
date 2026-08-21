# Ryan Thomas

**Tier II technical support → SOC analyst.** I build detection labs on my own hardware, attack them, and write the rules that catch what I find.

Everything here is a personal project, documented end to end — including the parts that went wrong.

---

## Projects

| Project | What it demonstrates |
|---|---|
| **[wazuh-log-analysis-tuning](https://github.com/thomasryan0317-cell/wazuh-log-analysis-tuning)** | Analyzed a week of live attack traffic against my internet-exposed SIEM — 25,177 alerts, 256 attacker IPs. Clustering by netblock surfaced 7 coordinated campaigns splitting their attempts across hosts to stay under per-source alert thresholds. Wrote 4 custom Wazuh rules to close that gap, plus Sigma translations, deployed them to the live manager, and verified them firing on real attackers within 24 hours. |
| **[Nessus_Project](https://github.com/thomasryan0317-cell/Nessus_Project)** | Full vulnerability management cycle: baseline scan, findings analysis, remediation, verification rescan, before/after delta. Includes a false-positive triage where my own hardening made the host fingerprint as a firewall appliance — and why that matters downstream for asset inventory. |
| **[wazuh-soc-detection-lab](https://github.com/thomasryan0317-cell/wazuh-soc-detection-lab)** | Built and hardened a Wazuh SIEM on an internet-exposed VPS, onboarded it to monitor itself, and caught both real internet brute-force traffic and my own controlled attacks from Kali. Includes a Python tool that keeps the dashboard firewall rule synced to my changing home IP. |
| **[macos-hardening-baseline](https://github.com/thomasryan0317-cell/macos-hardening-baseline)** | Baseline → remediate → verify on my daily driver, validated by nmap from an attacker VM. The headline finding came from re-running an invalidated scan: the original had passed over a dead virtual network and was concealing a genuinely open port. |

---

## How I work

The habit I've built across these projects is **verifying from the vantage point that matters**, and writing down what that verification actually returned.

That has repeatedly caught things I would otherwise have claimed falsely:

- An SSH config that read as key-only in the file, while a cloud-init drop-in had quietly re-enabled password auth. Found by attacking my own box and watching it offer a password prompt.
- A port scan that reported everything filtered — run over a virtual network that had died mid-session. The valid re-scan, after a positive control, found an open port the first one hid.
- An unexplained service on a lab VM. Instead of assuming, I traced it through the package manager's history log to an install I'd done myself and forgotten.

I write predictions down before I run something, then grade them honestly. On the Nessus lab I went 7 for 9 — and the two misses taught more than the seven hits.

Both of my SIEM projects also document a **limitation I could not solve**: a low-and-slow attacker pacing 739 attempts across six days, under every frequency threshold a real-time rule can express. Naming the boundary of the tooling seemed more useful than pretending it wasn't there.

---

## Currently

- Studying for **CompTIA CySA+** (targeting October 2026)
- Building out a Windows Server domain in the lab for Active Directory authentication telemetry — Kerberos and logon event detection, Sysmon deployed by Group Policy
- Forwarding router and firewall logs into the SIEM for a second telemetry source

## Background

- **Tier II Technical Support Specialist**, Charter Communications (Spectrum) — internet, VoIP, and video escalations
- **CompTIA Security+ CE** (2026) · **A.S. Information Technology**, Full Sail University (2024)
- Based in Columbus, Ohio

---

📫 [LinkedIn](https://www.linkedin.com/in/thomasryan0317/)
