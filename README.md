# 🛡️ Awesome Cybersecurity MCP

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Last Updated](https://img.shields.io/badge/updated-December%202026-blue.svg)](#)

A curated, opinionated list of **Model Context Protocol (MCP)** servers, clients, tools and resources for **every corner of cybersecurity** — offensive security, defensive operations, AppSec, cloud, ICS/OT, IoT, wireless, reverse engineering, mobile, Web3, privacy, compliance, post-quantum crypto and the security of AI/MCP itself.

> **MCP** is an open protocol that connects AI applications to external tools and data sources. Servers expose tools, prompts and resources; clients (Claude, Cursor, VS Code, Codex, OpenCode, etc.) consume them. See the [official specification](https://modelcontextprotocol.io/specification) and the [MCP Registry](https://registry.modelcontextprotocol.io/).

> ⚠️ **Authorized use only.** Many entries can scan, exploit, move laterally, crack credentials or interact with industrial equipment. Use them only on systems you own or have explicit written permission to test, in isolated environments, with human approval and audit logging. Inclusion is **not** an endorsement or a security audit.

---

## 📚 Table of Contents

- [What's New](#-whats-new)
- [Legend](#-legend)
- [Quick Start](#-quick-start)
- [Offensive Security](#-offensive-security)
  - [Aggregators & All-in-One Suites](#aggregators--all-in-one-suites)
  - [Reconnaissance & Attack Surface](#reconnaissance--attack-surface)
  - [OSINT & Social Intelligence](#osint--social-intelligence)
  - [Exploitation, C2 & Post-Exploitation](#exploitation-c2--post-exploitation)
  - [Active Directory & Identity Attacks](#active-directory--identity-attacks)
  - [Password Cracking & Credential Access](#password-cracking--credential-access)
  - [Bug Bounty Platforms](#bug-bounty-platforms)
- [Defensive Security](#-defensive-security)
  - [SIEM, SOC & SOAR](#siem-soc--soar)
  - [Threat Intelligence](#threat-intelligence)
  - [DFIR & Digital Forensics](#dfir--digital-forensics)
  - [Malware Analysis & Sandboxing](#malware-analysis--sandboxing)
  - [Detection Engineering & Purple Teaming](#detection-engineering--purple-teaming)
- [Application & Product Security](#-application--product-security)
  - [SAST, SCA & Secret Scanning](#sast-sca--secret-scanning)
  - [DAST, Web & API Testing](#dast-web--api-testing)
  - [Supply Chain Security](#supply-chain-security)
- [Cloud, Container & Infrastructure](#-cloud-container--infrastructure)
  - [Cloud Security & CSPM](#cloud-security--cspm)
  - [Kubernetes & Container Security](#kubernetes--container-security)
- [Industrial, IoT & Hardware](#-industrial-iot--hardware)
  - [ICS / OT / SCADA](#ics--ot--scada)
  - [IoT & Smart Home](#iot--smart-home)
  - [Wireless, RF & Hardware](#wireless-rf--hardware)
- [Specialized Domains](#-specialized-domains)
  - [Reverse Engineering & Binary Analysis](#reverse-engineering--binary-analysis)
  - [Mobile & APK Security](#mobile--apk-security)
  - [Cryptography & Post-Quantum](#cryptography--post-quantum)
  - [Web3 & Blockchain Security](#web3--blockchain-security)
  - [Phishing & Email Security](#phishing--email-security)
  - [Privacy, DLP & Data Security](#privacy-dlp--data-security)
  - [Compliance, GRC & Risk](#compliance-grc--risk)
  - [AI, LLM & MCP Security](#ai-llm--mcp-security)
  - [Learning, CTF & Labs](#learning-ctf--labs)
- [Directories, Clients & Resources](#-directories-clients--resources)
- [MCP Security Best Practices](#-mcp-security-best-practices)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🆕 What's New

- **Full niche coverage** — offensive, defensive, AppSec, cloud, Kubernetes, ICS/OT, IoT, wireless/RF, hardware, mobile, Web3, malware, DFIR, threat intel, crypto/PQC, compliance, privacy and AI/MCP security.
- **PR #7 incorporated** — [breachspider-mcp](https://github.com/Citedrelevance/breachspider-mcp) (ICS/OT vulnerability intelligence).
- **PR #1 incorporated** — [Dark-Moon](https://github.com/ASCIT31/Dark-Moon) (autonomous pentest host).
- **Merged contributions preserved** — Insomnia, iotaudit, pqc-tools, MCP protocol/guard docs and original entries all remain.
- **New "AI, LLM & MCP Security" section** — because the agent stack is now its own attack surface.

---

## 🏷️ Legend

| Tag | Meaning |
| --- | --- |
| 🏛️ **Official** | Maintained by the vendor/project behind the underlying tool |
| 🧩 **Community** | Third-party integration, wrapper or research project |
| ☁️ **Hosted** | Remote/Streamable HTTP endpoint you connect to |
| 🏠 **Local** | Runs on your machine over stdio (may still call remote APIs) |
| 📦 **Bundle** | Ships many tool servers or wraps a large toolset |
| ⚠️ **High risk** | Can execute commands, exploit, write to OT, or crack credentials |

---

## 🚀 Quick Start

Most servers are consumed in one of three ways:

```jsonc
// Claude Desktop / Cursor / Cline / VS Code / OpenCode — stdio example
{
  "mcpServers": {
    "nmap": {
      "command": "uvx",
      "args": ["nmap-mcp"]
    },
    "shodan": {
      "command": "npx",
      "args": ["-y", "mcp-shodan"],
      "env": { "SHODAN_API_KEY": "..." }
    }
  }
}
```

For hosted servers, add the URL (Streamable HTTP) and complete OAuth/API-key setup. Always start **read-only**, scope credentials to the minimum, and keep secrets in an OS keychain or secret manager — never in the config file.

---

# ⚔️ Offensive Security

## Aggregators & All-in-One Suites

> One server (or one Docker image) that exposes dozens of classic security tools to an agent. Great for labs and CTFs; treat every one as **high risk** and sandbox it.

- [CQR-Cybersecurity-LLC/insomnia-mcp](https://github.com/CQR-Cybersecurity-LLC/insomnia-mcp) 🧩📦 — 160-tool offensive security suite: multi-language SAST/taint, live secret validation, Web DAST, OSINT, 21,100+ 1-Day CVE checks and 29-protocol network enumeration; hosted at `https://mcp.insom.ai/mcp` or local CLI.
- [CyberStrikeus/bolt](https://github.com/CyberStrikeus/bolt) 🧩📦 — Docker-first MCP security aggregator and successor to `mcp-for-security`; 33 tools (Amass, Subfinder, Masscan, RustScan, Gobuster, FFUF, WPScan, Impacket…).
- [cyproxio/mcp-for-security](https://github.com/cyproxio/mcp-for-security) 🧩📦 — Original modular offensive platform; **no longer maintained** and migrated to Bolt — keep for reference only.
- [mcp-security-hub (maintained fork)](https://github.com/D4T4HUN73R/mcp-security-hub) 🧩📦 — 38 Dockerized MCP servers bridging 300+ offensive tools (Nmap, Ghidra, Nuclei, SQLMap, Hashcat, YARA, capa…). The original FuzzingLabs repo is offline; use the fork or the tool wrappers in Bolt.
- [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) 🧩📦⚠️ — FastMCP bridge to a 150+ tool HTTP security API (recon, web, AD, C2, fuzzing, ZAP).
- [halilkirazkaya/pentester-mcp](https://github.com/halilkirazkaya/pentester-mcp) 🧩📦 — 235 generated wrappers across Recon-ng, Dirsearch, Naabu, Certipy, Impacket, Responder, mitm6 and Arachni; broad but not every wrapper is battle-tested.
- [DMontgomery40/pentest-mcp](https://github.com/DMontgomery40/pentest-mcp) 🧩📦 — Scoped assessment server for Nmap, Gobuster, Nikto, Subfinder, HTTPX, FFUF, Nuclei, Hydra, John and Hashcat, with time/target gates and durable evidence.
- [securityfortech/secops-mcp](https://github.com/securityfortech/secops-mcp) 🧩📦 — All-in-one security toolbox (FFUF, Amass, Gospider, IPInfo and more) behind a single MCP interface.
- [vxcontrol/kali-linux-image — MCP images](https://github.com/vxcontrol/kali-linux-image/tree/master/mcp) 🧩📦 — Containerized wrappers for Nmap, Metasploit, Nuclei, SQLMap and Hashcat (Hydra/John deliberately excluded).
- [Kali `mcp-kali-server`](https://www.kali.org/tools/mcp-kali-server/) 🧩⚠️ — Kali-packaged MCP-to-API bridge that runs raw terminal commands. **Dangerous** — isolate it and use only with explicit authorization.
- [samugit83/redamon](https://github.com/samugit83/redamon) 🧩📦 — Self-hosted autonomous pentest framework: attack-surface graphing, Kali-sandbox exploitation with approval gates, auto-fix PRs and MCP both ways.
- [rfunix/tengu](https://github.com/rfunix/tengu) 🧩📦 — Pentest server integrating Nmap, Metasploit, SQLMap, Nuclei and Hydra.
- [bhavsec/autopentest-ai](https://github.com/bhavsec/autopentest-ai) 🧩 — Agentic web pentesting with 68+ tools and OWASP WSTG/PortSwigger workflows.
- [0xSteph/pentest-ai](https://github.com/0xSteph/pentest-ai) 🧩 — AI-driven web testing and bug-bounty workflows with replayable proof capsules.
- [hackersatyamrastogi/pentesting-cyber-mcp](https://github.com/hackersatyamrastogi/pentesting-cyber-mcp) 🧩📦 — 50 security-tool servers organized by recon, scanning, cloud, K8s, threat intel and code security.
- [hackerdogs-ai/hd-mcpservers-docker](https://github.com/hackerdogs-ai/hd-mcpservers-docker) 🧩📦 — Catalog of ~400 Dockerized MCP wrappers (Prowler, ScoutSuite, kube-hunter, kube-bench, Wifiphisher, Gitleaks and many more).
- [CyberSecurityUP/Offensive-MCP-AI](https://github.com/CyberSecurityUP/Offensive-MCP-AI) 🧩📦 — Offensive tool suite for AI agents.
- [aliasrobotics/CAI](https://github.com/aliasrobotics/CAI) 🧩 — Open bug-bounty-ready cybersecurity AI with hierarchical agent patterns.
- [vxcontrol/pentagi](https://github.com/vxcontrol/pentagi) 🧩 — Fully autonomous AI penetration-testing agent.
- [ASCIT31/Dark-Moon](https://github.com/ASCIT31/Dark-Moon) 🧩 — MCP host that turns a local LLM into an autonomous pentester orchestrating 80+ tools via offensive sub-agents (from PR #1).

## Reconnaissance & Attack Surface

- [vorotaai/nmap-mcp](https://github.com/vorotaai/nmap-mcp) 🧩🏠 — Nmap host discovery, port scanning, OS/service detection and NSE scripts.
- [imjdl/nmap-mcpserver](https://github.com/imjdl/nmap-mcpserver) · [PhialsBasement/nmap-mcp-server](https://github.com/PhialsBasement/nmap-mcp-server) 🧩🏠 — Alternative Nmap wrappers.
- [intelligent-ears/pd-tools-mcp](https://github.com/intelligent-ears/pd-tools-mcp) 🧩📦 — ProjectDiscovery wrappers (Subfinder, DNSX, Naabu, HTTPX, Katana, Nuclei) plus an orchestrated recon workflow.
- [MorDavid/ExternalAttacker-MCP](https://github.com/MorDavid/ExternalAttacker-MCP) 🧩📦 — External attack-surface mapping with ProjectDiscovery tooling.
- [nickpending/mcp-recon](https://github.com/nickpending/mcp-recon) 🧩 — Conversational recon for domains, IPs and ASNs.
- [Cyreslab-AI/shodan-mcp-server](https://github.com/Cyreslab-AI/shodan-mcp-server) · [BurtTheCoder/mcp-shodan](https://github.com/BurtTheCoder/mcp-shodan) 🧩☁️ — Shodan host/network recon, InternetDB, CVE lookup and alerting.
- [docs.censys.com — Censys Platform MCP](https://docs.censys.com/docs/platform-mcp-server) 🏛️☁️ — Censys-hosted Internet Map search, asset investigation, CVE research and attack-surface analysis. Community alternative: [nickpending/mcp-censys](https://github.com/nickpending/mcp-censys).
- [zoomeye-ai/mcp_zoomeye](https://github.com/zoomeye-ai/mcp_zoomeye) 🏛️🏠 — ZoomEye dork-based Internet-asset search with caching and pagination.
- [LeakIX/leakix-mcp](https://github.com/LeakIX/leakix-mcp) 🏛️☁️ — Service/leak search, host/domain lookup, subdomains, exposure reports.
- [pipeworx-io/mcp-securitytrails](https://github.com/pipeworx-io/mcp-securitytrails) 🧩☁️ — SecurityTrails domain recon, subdomains, DNS history and WHOIS.
- [Ta0ing/MCP-SecurityTools](https://github.com/Ta0ing/MCP-SecurityTools) 🧩📦 — Collection including Uncover (FOFA/Shodan), Enscan and related recon tools.
- [wappalyzer/mcp](https://github.com/wappalyzer/mcp) 🏛️🏠 — Official Wappalyzer technology fingerprinting and subdomain lookup.
- [devkindhq/whatweb-mcp](https://github.com/devkindhq/whatweb-mcp) 🧩🏠 — Dockerized WhatWeb fingerprinting with scan status and stored results.
- [BurtTheCoder/mcp-dnstwist](https://github.com/BurtTheCoder/mcp-dnstwist) 🧩🏠 — DNS fuzzing for typosquatting, phishing and brand impersonation.
- [renkagod/osint-toolbox-mcp](https://github.com/renkagod/osint-toolbox-mcp) 🧩📦 — 17 tools wrapping Sherlock, Maigret, Blackbird, Holehe, GHunt, theHarvester, SpiderFoot, Subfinder, PhoneInfoga, crt.sh and Wayback.
- [scottmartinanderson/clearfront](https://github.com/scottmartinanderson/clearfront) 🧩🏠 — Self-OSINT footprint scanner: username, email/breach, domain/IP recon and EXIF/GPS, with an evidence graph.
- [kaifcodec/user-scanner](https://github.com/kaifcodec/user-scanner) 🧩🏠 — Email/username OSINT with native MCP tools and cross-scan pivots.
- [sophymarine/openregistry](https://github.com/sophymarine/openregistry) 🧩☁️ — 27 national corporate registries (officers, shareholders, beneficial ownership, filings).
- [stefanoamorelli/companies-house-mcp](https://github.com/stefanoamorelli/companies-house-mcp) 🧩☁️ — 38 tools over UK Companies House (companies, officers, filings, PSC, insolvency).
- [APIVerve](https://github.com/apiverve/mcp-server) · [IPInfo](https://github.com/briandconnelly/mcp-server-ipinfo) · [IPGeolocation.io](https://github.com/IPGeolocation/ipgeolocation-io-mcp) 🧩☁️ — WHOIS/DNS/ASN, IP geolocation and IP security enrichment.
- [theluckystrike/subdomain-finder-mcp](https://github.com/theluckystrike/subdomain-finder-mcp) 🧩☁️ — Passive subdomain enumeration from certificate transparency with dangling-CNAME checks.
- [Mearman/mcp-wayback-machine](https://github.com/Mearman/mcp-wayback-machine) 🧩🏠 — CDX search, snapshot retrieval/saving and snapshot comparison.
- [badchars/osint-mcp-server](https://github.com/badchars/osint-mcp-server) 🧩📦 — Multi-source OSINT across Shodan, VirusTotal, Censys, SecurityTrails, DNS, WHOIS, CT and BGP.
- [scottycwilsono/threat-intel-toolkit](https://github.com/scottycwilsono/threat-intel-toolkit) 🧩📦 — AbuseIPDB + VirusTotal + Shodan IP-enrichment workflows.

## OSINT & Social Intelligence

- [BurtTheCoder/mcp-maigret](https://github.com/BurtTheCoder/mcp-maigret) 🧩🏠 — Username footprinting across thousands of sites.
- [elementalsouls/Claude-OSINT](https://github.com/elementalsouls/Claude-OSINT) 🧩 — Claude skills pack for external recon (100+ capabilities, dorks, secret regexes).
- [OpenOSINT/OpenOSINT](https://github.com/OpenOSINT/OpenOSINT) 🧩🏠 — AI-powered OSINT agent with REPL, CLI and MCP server.
- [frishtik/osint-tools-mcp-server](https://github.com/frishtik/osint-tools-mcp-server) 🧩🏠 — Sherlock, Blackbird, Maigret, Holehe, GHunt, theHarvester and SpiderFoot in one server.
- [eliasbiondo/linkedin-mcp-server](https://github.com/eliasbiondo/linkedin-mcp-server) 🧩🏠 — LinkedIn people/company/job search and structured profile extraction (session cookie).
- [firecrawl/firecrawl-mcp-server](https://github.com/firecrawl/firecrawl-mcp-server) 🧩☁️ — Web search, scrape, crawl and map to Markdown (JS-heavy pages and PDFs).
- [Cyreslab-AI/crunchbase-mcp-server](https://github.com/Cyreslab-AI/crunchbase-mcp-server) 🧩☁️ — Crunchbase company/funding data for corporate reconnaissance.
- [MorDavid/NetworksDB-MCP](https://github.com/MorDavid/NetworksDB-MCP) 🧩☁️ — IP ranges, ASNs and DNS records.
- [iosifache/annas-mcp](https://github.com/iosifache/annas-mcp) 🧩🏠 — Search and download documents from Anna's Archive.
- [lidless-labs/maltego-mcp](https://github.com/lidless-labs/maltego-mcp) 🧩🏠 — Author Maltego `.mtgx` graphs with WHOIS, DNS, ASN and crt.sh lookups.
- [marc-shade/world-intel-mcp](https://github.com/marc-shade/world-intel-mcp) 🧩📦 — 120+ tools for geopolitical/cyber situational awareness (GDELT, ACLED, ADS-B, maritime, sanctions, disasters, geospatial).
- [badchars/satellite-mcp](https://github.com/badchars/satellite-mcp) 🧩📦 — 171 geospatial-intelligence tools (Sentinel/Landsat, FIRMS, aircraft/vessels, change detection).
- [cyanheads/gdelt-mcp-server](https://github.com/cyanheads/gdelt-mcp-server) 🧩🏠 — GDELT news search, coverage timelines, tone analysis and TV transcripts.
- [Velocity (ADS-B/AIS)](https://github.com/soxoj/awesome-osint-mcp-servers#geospatial--geopolitical-intelligence) 🧩🏠 — Self-hosted flight and ship tracker over live public ADS-B/AIS feeds with GPS-jamming cells (see the OSINT directory for the current repo).
- [soxoj/national-id-mcp](https://github.com/soxoj/national-id-mcp) 🧩🏠 — Validate/decode 222 national ID, tax, company, VAT and passport formats across 108 countries.
- [cyanheads/sanctions-screening-mcp-server](https://github.com/cyanheads/sanctions-screening-mcp-server) 🧩🏠 — Offline OFAC/EU/UK/UN screening with GLEIF ownership chains.
- [mefos-lab/sift](https://github.com/mefos-lab/sift) 🧩📦 — 80 tools cross-referencing OpenSanctions, ICIJ Aleph, Companies House, SEC, CourtListener, GLEIF and land registries.
- [scottmartinanderson/clearfront](https://github.com/scottmartinanderson/clearfront) · [renkagod/osint-toolbox-mcp](https://github.com/renkagod/osint-toolbox-mcp) — see above.
- [OSINT Expert lists](https://github.com/soxoj/awesome-osint-mcp-servers) 📚 — Full OSINT MCP directory including SOCMINT, public records, media verification and blockchain intelligence.

## Exploitation, C2 & Post-Exploitation

- [Rapid7 — native Metasploit MCP (`msfmcpd`)](https://github.com/rapid7/metasploit-framework/blob/master/docs/metasploit-framework.wiki/How-to-use-Metasploit-MCP-Server.md) 🏛️🏠 — 16 tools, read-only by default with dangerous actions gated off.
- [GH05TCREW/MetasploitMCP](https://github.com/GH05TCREW/MetasploitMCP) 🧩🏠 — Community Metasploit Framework control for scanning and exploitation.
- [Cobalt-Strike/cobaltstrike-mcp-server](https://github.com/Cobalt-Strike/cobaltstrike-mcp-server) 🏛️🏠 — Official beacon listing, command execution, artifacts, downloads, screenshots and team-server info (Cobalt Strike 4.13+).
- [BishopFox/sliver — native MCP](https://github.com/BishopFox/sliver/blob/master/docs/sliver-docs/pages/docs/md/MCP.md) 🏛️🏠 — Sessions/beacons, remote filesystem operations (experimental).
- [x746b/sliver-mcp](https://github.com/x746b/sliver-mcp) 🧩🏠 — Community complement to Sliver with ~74 tools (execution, listeners, implants, armory).
- [nbaertsch/Mythic-MCP](https://github.com/nbaertsch/Mythic-MCP) 🧩🏠 — 147 Mythic C2 tools (callbacks, tasks, payloads, listeners, files).
- [xpn/mythic_mcp](https://github.com/xpn/mythic_mcp) 🧩🏠 — Alternative Mythic C2 integration.
- [BC-SECURITY/Empire-MCP-Plugin](https://github.com/BC-SECURITY/Empire-MCP-Plugin) 🏛️🏠 — Empire 7+ C2 and post-exploitation tools with a shared registry and audit trail.
- [mitre/mcp](https://github.com/mitre/mcp) 🏛️🏠 — MITRE Caldera plugin MCP servers for CTI ingestion, ability/adversary creation and operations.
- [cowboy-samurai/caldera-mcp](https://github.com/cowboy-samurai/caldera-mcp) 🧩🏠 — Standalone MCP control surface for Caldera.
- [cyberbuff/atomic-red-team-mcp](https://github.com/cyberbuff/atomic-red-team-mcp) 🧩🏠 — Search, validate and execute Atomic Red Team tests with execution gating.
- [capture0x/AdStrike](https://github.com/capture0x/AdStrike) 🧩🏠 — AD attack framework wrapping Impacket, NetExec, Certipy, BloodHound, PowerView and Rubeus.
- [mpgn/NetExec-mcp](https://github.com/mpgn/NetExec-mcp) 🧩🏠 — All ten NetExec protocols/modules with fail-closed scoping and audit logging.
- [adityatelange/evil-winrm-py — MCP mode](https://github.com/adityatelange/evil-winrm-py/blob/main/docs/usage.md#mcp-server-mode) 🧩🏠 — WinRM login, command execution and session listing.
- [happyhackingspace/mcp-hydra](https://github.com/happyhackingspace/mcp-hydra) 🧩🏠 — THC-Hydra credential brute forcing.
- [MorDavid/hashcat-mcp](https://github.com/MorDavid/hashcat-mcp) 🧩🏠 — Natural-language Hashcat orchestration.
- [addcontent/nuclei-mcp](https://github.com/addcontent/nuclei-mcp) · [spritualkb/nuclei-mcp](https://github.com/spritualkb/nuclei-mcp) 🧩🏠 — Nuclei template-based vulnerability scanning.
- [six2dez/burp-ai-agent](https://github.com/six2dez/burp-ai-agent) 🧩🏠 — Burp Suite extension with MCP access, scoped targets and approval tiers.
- [weldpua2008/nikto-mcp](https://github.com/weldpua2008/nikto-mcp) 🧩🏠 — Nikto web-server scanning.
- [samcsta/mcp-ffuf](https://github.com/samcsta/mcp-ffuf) 🧩🏠 — Path/parameter/vhost fuzzing with mandatory host scope and rate limits.
- [JordyZomer/codeql-mcp](https://github.com/JordyZomer/codeql-mcp) 🧩🏠 — Run CodeQL queries for variant analysis.
- [0xKoda/WireMCP](https://github.com/0xKoda/WireMCP) 🧩🏠 — Real-time network analysis through tshark.
- [mcpcap/mcpcap](https://github.com/mcpcap/mcpcap) 🧩🏠 — PCAP parsing, packet inspection and network traffic analysis.
- [khuynh22/mcp-wireshark](https://github.com/khuynh22/mcp-wireshark) 🧩🏠 — Live capture, display filters, stream following and JSON export.
- [dnakov/frida-mcp](https://github.com/dnakov/frida-mcp) 🧩🏠 — Dynamic instrumentation and hooking with Frida.

## Active Directory & Identity Attacks

- [mwnickerson/bloodhound_mcp](https://github.com/mwnickerson/bloodhound_mcp) 🧩🏠 — 13 composite tools for BloodHound CE/Enterprise attack-path analysis, Cypher, ADCS and OpenGraph.
- [MorDavid/BloodHound-MCP-AI](https://github.com/MorDavid/BloodHound-MCP-AI) 🧩🏠 — Natural-language AD attack-path analysis.
- [atomicchonk/roadrecon_mcp_server](https://github.com/atomicchonk/roadrecon_mcp_server) 🧩🏠 — Azure AD / Entra ID enumeration and analysis.
- [stevenyu113228/bloodhound-mcp](https://github.com/stevenyu113228/bloodhound-mcp) 🧩🏠 — Alternative BloodHound integration.
- [capture0x/AdStrike](https://github.com/capture0x/AdStrike) · [mpgn/NetExec-mcp](https://github.com/mpgn/NetExec-mcp) · [adityatelange/evil-winrm-py](https://github.com/adityatelange/evil-winrm-py) — see above.
- [auth0/auth0-mcp-server](https://github.com/auth0/auth0-mcp-server) 🏛️☁️ — Auth0 Management API (applications, Actions, logs, tenants).
- [okta/okta-mcp-server](https://github.com/okta/okta-mcp-server) 🏛️🏠 — Okta identity administration through Okta APIs.
- [hashicorp/vault-mcp-server](https://github.com/hashicorp/vault-mcp-server) 🏛️🏠 — Vault secrets, mounts and PKI operations.

## Password Cracking & Credential Access

- [MorDavid/hashcat-mcp](https://github.com/MorDavid/hashcat-mcp) 🧩🏠 — Hashcat orchestration.
- [happyhackingspace/mcp-hydra](https://github.com/happyhackingspace/mcp-hydra) 🧩🏠 — Hydra brute forcing.
- John the Ripper, Medusa, NXC and Impacket wrappers are exposed by [Pentester-MCP](https://github.com/halilkirazkaya/pentester-mcp) and [Bolt](https://github.com/CyberStrikeus/bolt).
- [jstjep00/dehashed-mcp](https://github.com/jstjep00/dehashed-mcp) 🧩☁️ — DeHashed breach/credential search with policy-based authorization.
- [haveibeenpwned.com — HIBP MCP](https://haveibeenpwned.com/Docs/MCP) 🏛️☁️ — Breach metadata, account/domain exposure, pastes, stealer logs and k-anonymity password ranges.
- [darrenjrobinson/HIBP-MCP-Server](https://github.com/darrenjrobinson/HIBP-MCP-Server) 🧩🏠 — Local HIBP breach, paste and password queries.
- [badchars/darknet-mcp-server](https://github.com/badchars/darknet-mcp-server) 🧩🏠 — Breach, ransomware, stealer-log, Tor and blockchain intelligence (66 tools).
- [CheckLeaked](https://checkleaked.cc/developers) 🧩☁️ — Breach lookups, stealer logs, hash cracking and password checks (40+ tools).
- [XposedOrNot](https://github.com/XposedOrNot/XposedOrNot-API) 🧩☁️ — Email/domain breach history and public breach catalog.

## Bug Bounty Platforms

- [Hacker0x01/hackerone-graphql-mcp-server](https://github.com/Hacker0x01/hackerone-graphql-mcp-server) 🏛️☁️ — HackerOne GraphQL API for programs and reports with configurable mutations.
- [alpernae/intigriti-mcp](https://github.com/alpernae/intigriti-mcp) 🧩☁️ — Intigriti Researcher API: programs, submissions, scopes and workflows.
- [Miro-sh/yeswehack-mcp](https://github.com/Miro-sh/yeswehack-mcp) 🧩☁️ — Read-only YesWeHack hunter account access (programs, scopes, reports).
- [telmon95/VulneraMCP](https://github.com/telmon95/VulneraMCP) 🧩🏠 — Bug-bounty recon and testing (subfinder, httpx, gau, ffuf, XSS/SQLi/IDOR/CSRF) with reporting.
- [BehiSecc/awesome-bugbounty-mcp](https://github.com/BehiSecc/awesome-bugbounty-mcp) 📚 — Focused bug-bounty MCP list.

---

# 🛡️ Defensive Security

## SIEM, SOC & SOAR

- [CiscoDevNet/Splunk-MCP-Server-official](https://github.com/CiscoDevNet/Splunk-MCP-Server-official) 🏛️☁️ — Splunk-supported SPL execution/generation and data exploration.
- [Ewiges-M/splunk-soar-mcp](https://github.com/Ewiges-M/splunk-soar-mcp) 🧩☁️ — Splunk SOAR playbooks, containers, artifacts and cases.
- [Microsoft Sentinel MCP](https://learn.microsoft.com/en-us/azure/sentinel/datalake/sentinel-mcp-get-started) 🏛️☁️ — Microsoft-hosted Sentinel data exploration, hunting, graph analysis and triage.
- [MenkW/Defender-MCP](https://github.com/MenkW/Defender-MCP) 🧩☁️ — Microsoft Defender XDR incidents, alerts, machines and advanced hunting.
- [CrowdStrike/falcon-mcp](https://github.com/CrowdStrike/falcon-mcp) 🏛️☁️ — Falcon detections, incidents, behaviors, threat intel and hunting.
- [Sentinel-One/purple-mcp](https://github.com/Sentinel-One/purple-mcp) 🏛️☁️ — Read-only Purple AI, PowerQuery events, alerts, vulnerabilities and inventory.
- [elastic/mcp-server-elasticsearch](https://github.com/elastic/mcp-server-elasticsearch) 🏛️☁️ — Elastic Security SIEM and threat hunting.
- [gbrigandi/mcp-server-wazuh](https://github.com/gbrigandi/mcp-server-wazuh) 🧩☁️ — Wazuh alerts, agents, vulnerabilities and indexer/API access.
- [IBM/qradar-mcp](https://github.com/IBM/qradar-mcp) 🏛️☁️ — QRadar offenses, AQL, reference data, assets and vulnerability data.
- [vinaythupili/exabeam-mcp-server](https://github.com/vinaythupili/exabeam-mcp-server) 🧩☁️ — Exabeam event search, investigations, cases and timelines.
- [robemmerson/devo-mcp](https://github.com/robemmerson/devo-mcp) 🧩☁️ — Devo LINQ queries, alert triage and Activeboards.
- [jperelli/graylog-mcp](https://github.com/jperelli/graylog-mcp) 🧩☁️ — Multi-instance Graylog log search for incident investigation.
- [jklnr/logzio-mcp-server](https://github.com/jklnr/logzio-mcp-server) 🧩☁️ — Logz.io Lucene search and statistics.
- [rajfirke/sumo-logic-mcp](https://github.com/rajfirke/sumo-logic-mcp) 🧩☁️ — Sumo Logic search, monitors, alerts, dashboards and lookups.
- [StrangeBeeCorp/TheHiveMCP](https://github.com/StrangeBeeCorp/TheHiveMCP) 🏛️☁️ — TheHive alerts, cases, observables and IR operations (read-only default).
- [gbrigandi/mcp-server-thehive](https://github.com/gbrigandi/mcp-server-thehive) 🧩☁️ — Community TheHive integration.
- [jeremy-cayrasso/xsoar-mcp](https://github.com/jeremy-cayrasso/xsoar-mcp) 🧩☁️ — Cortex XSOAR incidents, commands, playbooks and indicator hunting.
- [panther-labs/mcp-panther](https://github.com/panther-labs/mcp-panther) 🏛️☁️ — Panther detection engineering, alert triage and log investigation.
- [Security-Onion-Solutions/securityonion-mcp](https://github.com/Security-Onion-Solutions/securityonion-mcp) 🏛️☁️ — Security Onion events and alert-investigation playbooks.
- [SigmaHQ/sigma-mcp-server](https://github.com/SigmaHQ/sigma-mcp-server) 🏛️🏠 — Sigma rule creation and validation via pySigma.
- [vectra-ai-research/vectra-ai-mcp-server](https://github.com/vectra-ai-research/vectra-ai-mcp-server) 🏛️☁️ — Threat investigation, visualizations, reports and response actions.
- [ExtraHop/agent-mcp](https://github.com/ExtraHop/agent-mcp) 🏛️☁️ — ExtraHop threats, metrics, records and network telemetry.
- [nuoframework/darktrace-mcp](https://github.com/nuoframework/darktrace-mcp) 🧩☁️ — Darktrace SOC investigation and incident response.
- [JoaquinHernandez/soc-siem-mcp-](https://github.com/JoaquinHernandez/soc-siem-mcp-) 🧩☁️ — Cross-SIEM hunting across Securonix, QRadar, Sentinel, Splunk and Wazuh.
- [weihong-xu-hpe/humio-mcp](https://github.com/weihong-xu-hpe/humio-mcp) 🧩☁️ — LogScale/Humio searches and dashboards.
- [google/mcp-security](https://github.com/google/mcp-security) 🏛️☁️ — Google SecOps/Chronicle, SOAR, Google Threat Intelligence and Security Command Center.

## Threat Intelligence

- [VirusTotal/virustotal-mcp](https://github.com/VirusTotal/virustotal-mcp) 🏛️☁️ — File/URL/domain/IP intelligence with explicit submission controls.
- [MISP/misp-mcp](https://github.com/MISP/misp-mcp) 🏛️☁️ — Read-only MISP events, attributes, objects, tags, galaxies and feeds.
- [OpenCTI native MCP](https://docs.opencti.io/latest/deployment/mcp-server/) 🏛️☁️ — Threat-intelligence search and knowledge-graph management (XTM One / CE).
- [GreyNoise-Intelligence/greynoise-mcp-server](https://github.com/GreyNoise-Intelligence/greynoise-mcp-server) 🏛️☁️ — IP context, GNQL search and threat-intelligence investigation.
- [AbuseIPDB MCP](https://www.abuseipdb.com/tutorial/abuseipdb-mcp) 🏛️☁️ — IP reputation and abuse reports ([source](https://github.com/AbuseIPDB/AbuseIPDB-MCP)).
- [mrwadams/otx-mcp](https://github.com/mrwadams/otx-mcp) 🧩☁️ — AlienVault OTX feeds and threat intel.
- [mukul975/cve-mcp-server](https://github.com/mukul975/cve-mcp-server) 🧩☁️ — CVE research/triage across NVD, EPSS, CISA KEV, OSV and more.
- [roadwy/cve-search_mcp](https://github.com/roadwy/cve-search_mcp) 🧩☁️ — Query vendors, products, recent updates and CVE IDs.
- [MRFrazer25/Vulnerability-Exposure-MCP](https://github.com/MRFrazer25/Vulnerability-Exposure-MCP) 🧩🏠 — Confirmed-vulnerability checks across NVD ranges, KEV, EPSS, distro backports, Shodan and exploits.
- [Technisanct/falconfeeds-mcp](https://github.com/Technisanct/falconfeeds-mcp) 🏛️☁️ — IOCs, CVEs, TTPs, threat actors and feeds.
- [Jam0k/Threat-Intelligence-MCP](https://github.com/Jam0k/Threat-Intelligence-MCP) 🧩☁️ — Clustered incidents from 20,000+ sources, IOCs, CVE lookup and ransomware leak-site victims.
- [hexablob/ismalicious-mcp-server](https://github.com/hexablob/ismalicious-mcp-server) 🧩☁️ — IP/domain/URL/hash reputation, CVE lookups and prompt-injection scanning of untrusted text.
- [pipeworx-io/mcp-urlscan-io](https://github.com/pipeworx-io/mcp-urlscan-io) 🧩☁️ — URL/phishing investigation through urlscan.io search, retrieval and submission.
- [badchars/darknet-mcp-server](https://github.com/badchars/darknet-mcp-server) 🧩🏠 — Ransomware tracking, stealer logs, HIBP/IntelX, Tor, MalwareBazaar/ThreatFox/URLhaus feeds and Bitcoin intel.
- [Excession Labs CVE intelligence](https://excessionlabs.ai/cve-intelligence/) 🧩☁️ — CVE and software/version evidence with CISA KEV and EPSS (free, no key).
- [Voidly MCP](https://www.npmjs.com/package/@voidly/mcp-server) 🧩☁️ — Global internet-censorship intelligence (OONI/IODA/CensoredPlanet).
- [marc-shade/world-intel-mcp](https://github.com/marc-shade/world-intel-mcp) 🧩📦 — Cyber-threat and geopolitical OSINT with semantic search.
- [OpenCTI community MCP](https://github.com/zxzinn/opencti-mcp) 🧩🏠 — Natural-language access to OpenCTI reports, campaigns, patterns and indicators.
- [Wazuh](https://github.com/gbrigandi/mcp-server-wazuh) · [MISP](https://github.com/MISP/misp-mcp) · [OpenCTI](https://docs.opencti.io/latest/deployment/mcp-server/) — see SIEM/DFIR sections.

## DFIR & Digital Forensics

- [bornpresident/Volatility-MCP-Server](https://github.com/bornpresident/Volatility-MCP-Server) 🧩🏠 — Automated memory forensics with Volatility 3.
- [0xhackerfren/Windows-Memory-Forensics-MCP](https://github.com/0xhackerfren/Windows-Memory-Forensics-MCP) 🧩🏠 — Memory dumps via Volatility 3, MemProcFS, CLR/SOS and YARA.
- [socfortress/velociraptor-mcp-server](https://github.com/socfortress/velociraptor-mcp-server) 🧩☁️ — Velociraptor DFIR querying and investigation workflows.
- [jasonmull/ChainsawMCP](https://github.com/jasonmull/ChainsawMCP) 🧩🏠 — Chainsaw Windows event-log hunting against supplied evidence.
- [Yamato-Security/mecha-hayabusa](https://github.com/Yamato-Security/mecha-hayabusa) 🏛️🏠 — Hayabusa results, DFIR timelines, event drill-down, IOC extraction and reports.
- [mdfranz/osqueryi-mcp](https://github.com/mdfranz/osqueryi-mcp) 🧩🏠 — Host osquery tables/queries for endpoint investigation and threat hunting.
- [lflare/arkime-mcp](https://github.com/lflare/arkime-mcp) 🧩☁️ — 55 read-only Arkime session and network-investigation tools.
- [Arkime native MCP endpoint](https://arkime.com/settings#mcp-settings) 🏛️☁️ — Built-in `POST /mcp` for session search, aggregations and cont3xt.
- [nagameTW/mcp-server-malcolm](https://github.com/nagameTW/mcp-server-malcolm) 🧩☁️ — Malcolm Zeek/Suricata/Arkime/NetBox queries (read-only default).
- [Fleet MCP](https://fleetdm.com/guides/fleet-mcp) 🏛️☁️ — osquery data, host policies and vulnerabilities.

## Malware Analysis & Sandboxing

- [VirusTotal/virustotal-mcp](https://github.com/VirusTotal/virustotal-mcp) 🏛️☁️ — Hash/URL/domain/IP intelligence and explicit submissions.
- [mytechnotalent/MalwareBazaar_MCP](https://github.com/mytechnotalent/MalwareBazaar_MCP) 🧩☁️ — MalwareBazaar sample metadata and threat intel.
- [CAPESandbox/CAPE-mcp](https://github.com/CAPESandbox/CAPE-mcp) 🏛️🏠 — CAPE API v2 queries during malware analysis.
- [scanmalware/mcp-server](https://github.com/scanmalware/mcp-server) 🧩☁️ — Sandboxed URL analysis plus archive pivots by JARM, favicon, fuzzy hash, OCR and JS fingerprint (128 tools).
- [0xhackerfren/Windows-Memory-Forensics-MCP](https://github.com/0xhackerfren/Windows-Memory-Forensics-MCP) 🧩🏠 — YARA matching during memory analysis.
- [badchars/darknet-mcp-server](https://github.com/badchars/darknet-mcp-server) 🧩🏠 — Malware feeds (MalwareBazaar, ThreatFox, URLhaus) and Tor infrastructure checks.
- [ReversingLabs Spectra Assure MCP](https://github.com/reversinglabs/rl-mcp-community) 🏛️☁️ — Package/manifest malware, vulnerability, tampering and policy checks.

## Detection Engineering & Purple Teaming

- [SigmaHQ/sigma-mcp-server](https://github.com/SigmaHQ/sigma-mcp-server) 🏛️🏠 — Sigma rule authoring, validation and conversion.
- [cyberbuff/atomic-red-team-mcp](https://github.com/cyberbuff/atomic-red-team-mcp) 🧩🏠 — Atomic Red Team test search, validation and gated execution.
- [mitre/mcp](https://github.com/mitre/mcp) 🏛️🏠 — MITRE Caldera adversary emulation and CTI ingestion.
- [SafeBreach/safebreach-mcp](https://github.com/SafeBreach/safebreach-mcp) 🏛️☁️ — Breach-and-attack-simulation console operations.
- [lyonzin/cymulate-mcp-tools](https://github.com/lyonzin/cymulate-mcp-tools) 🧩☁️ — Cymulate BAS, exposure validation, ASM and purple teaming.
- [horizon3ai/h3-cli — NodeZero MCP](https://github.com/horizon3ai/h3-cli/tree/public/mcp) 🏛️☁️ — NodeZero Find/Fix/Verify workflows.
- [Sentinel-One/purple-mcp](https://github.com/Sentinel-One/purple-mcp) 🏛️☁️ — Purple AI and threat-hunting data.
- [panther-labs/mcp-panther](https://github.com/panther-labs/mcp-panther) 🏛️☁️ — Detection engineering and alert triage.

---

# 🧑‍💻 Application & Product Security

## SAST, SCA & Secret Scanning

- [semgrep/semgrep](https://github.com/semgrep/semgrep) 🏛️🏠 — `semgrep mcp`: static analysis, vulnerability patterns and custom rule authoring.
- [snyk/studio-mcp](https://github.com/snyk/studio-mcp) 🏛️🏠 — Code, dependency, IaC, container, secret, SBOM and package-health scans.
- [snyk/saw-mcp](https://github.com/snyk/saw-mcp) 🏛️☁️ — DAST target onboarding, authenticated scans and finding triage (formerly Probely).
- [SonarSource/sonarqube-mcp-server](https://github.com/SonarSource/sonarqube-mcp-server) 🏛️☁️ — Code analysis, issue triage and security-hotspot review.
- [aquasecurity/trivy-mcp](https://github.com/aquasecurity/trivy-mcp) 🏛️🏠 — Filesystem, repository, container and misconfiguration scanning.
- [SocketDev/socket-mcp](https://github.com/SocketDev/socket-mcp) 🏛️☁️ — Supply-chain and package-risk analysis.
- [JordyZomer/codeql-mcp](https://github.com/JordyZomer/codeql-mcp) 🧩🏠 — CodeQL queries for variant analysis.
- [reversinglabs/rl-mcp-community](https://github.com/reversinglabs/rl-mcp-community) 🏛️☁️ — Package/manifest malware, tampering and policy checks.
- [salemalem/npmscan-mcp-plugin](https://github.com/salemalem/npmscan-mcp-plugin) 🧩☁️ — npm malware/AI-payload audit before install, plus vulnerabilities and maintainer history.
- [gitleaks/gitleaks](https://github.com/gitleaks/gitleaks) · [trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog) 🏛️🏠 — Secret scanning; MCP wrappers available via [hackerdogs](https://github.com/hackerdogs-ai/hd-mcpservers-docker).
- [github/github-mcp-server](https://github.com/github/github-mcp-server) 🏛️☁️ — Repository, issue, PR and diff access for secret/code triage.
- [aristiun/aribot-mcp](https://github.com/aristiun/aribot-mcp) 🧩☁️ — STRIDE/LINDDUN threat modeling mapped to NIST/ISO 27001/SOC 2, plus code/CI/CD/cloud/API scanning.

## DAST, Web & API Testing

- [PortSwigger/mcp-server](https://github.com/PortSwigger/mcp-server) 🏛️🏠 — Official Burp Suite extension (Streamable HTTP, SSE or stdio proxy) with approval controls.
- [PortSwigger Burp MCP (BApp Store)](https://portswigger.net/bappstore/9952290f04ed4f628e624d0aa9dccebc) 🏛️ — Installable Burp extension.
- [dtkmn/mcp-zap-server](https://github.com/dtkmn/mcp-zap-server) 🧩🏠 — OWASP ZAP spidering, active/passive scans, API imports, findings and reports.
- [McxM123/acunetix-mcp-server](https://github.com/McxM123/acunetix-mcp-server) 🧩☁️ — Acunetix/Invicti targets, scans, vulnerabilities and reports.
- [sjinks/wpscan-mcp-server](https://github.com/sjinks/wpscan-mcp-server) 🧩☁️ — WordPress core/plugin/theme vulnerability lookups.
- [bhavsec/autopentest-ai](https://github.com/bhavsec/autopentest-ai) · [0xSteph/pentest-ai](https://github.com/0xSteph/pentest-ai) — agentic web testing.
- [Cyreslab-AI/shodan-mcp-server](https://github.com/Cyreslab-AI/shodan-mcp-server) · [Rapid7 NodeZero](https://github.com/horizon3ai/h3-cli/tree/public/mcp) — exposure and validation.
- [Akto MCP Server](https://www.akto.io/mcp) 🧩☁️ — API discovery and security testing (BOLA/BFLA, auth, etc.).
- [modelcontextprotocol/servers — Fetch](https://github.com/modelcontextprotocol/servers/tree/main/src/fetch) 🏛️🏠 — Lightweight HTTP fetch for manual request crafting.

## Supply Chain Security

- [SocketDev/socket-mcp](https://github.com/SocketDev/socket-mcp) 🏛️☁️ — Package risk, malware and supply-chain analysis.
- [salemalem/npmscan-mcp-plugin](https://github.com/salemalem/npmscan-mcp-plugin) 🧩☁️ — npm package audit before installation.
- [reversinglabs/rl-mcp-community](https://github.com/reversinglabs/rl-mcp-community) 🏛️☁️ — Artifact/package assurance.
- [jonadas-tech/agentic-perimeter](https://github.com/jonadas-tech/agentic-perimeter) 🧩🏠 — MCP supply-chain provenance, DNS-AID/DNSSEC/DANE and OAuth metadata audit.
- [Paraphern/rugsnare](https://github.com/Paraphern/rugsnare) 🧩🏠 — Pin/diff MCP tool contracts to catch silent schema and instruction drift.
- [hexablob/ismalicious-mcp-server](https://github.com/hexablob/ismalicious-mcp-server) 🧩☁️ — Reputation and prompt-injection checks before an agent acts.

---

# ☁️ Cloud, Container & Infrastructure

## Cloud Security & CSPM

- [awslabs/mcp](https://github.com/awslabs/mcp) 🏛️☁️ — Official AWS MCP servers, including the Well-Architected Security server (GuardDuty, Security Hub, Inspector, IAM Access Analyzer).
- [awslabs/sra-verify-mcp](https://github.com/awslabs/sra-verify-mcp) 🏛️☁️ — AWS Security Reference Architecture checks across 20 security services.
- [cloudflare/mcp-server-cloudflare](https://github.com/cloudflare/mcp-server-cloudflare) 🏛️☁️ — WAF, edge logs, Cloudflare One CASB and SaaS misconfiguration checks.
- [cohere-ai/cohere-security-toolkit — Wiz](https://github.com/cohere-ai/cohere-security-toolkit/tree/main/wiz-security) 🧩☁️ — Wiz issue triage, toxic combinations, CVEs, posture and compliance.
- [Chichis/Prisma-Cloud-MCP](https://github.com/Chichis/Prisma-Cloud-MCP) 🧩☁️ — Read-only alerts, asset search, compliance, vulnerabilities and policies.
- [zscaler/zscaler-mcp-server](https://github.com/zscaler/zscaler-mcp-server) 🏛️☁️ — Zscaler product management and policy operations.
- [johnneerdael/privateaccess-mcp](https://github.com/johnneerdael/privateaccess-mcp) 🧩☁️ — Netskope NPA publishers, apps, brokers, policies and alerts.
- [crowdsecurity/crowdsec-local-mcp](https://github.com/crowdsecurity/crowdsec-local-mcp) 🏛️🏠 — Generate, validate and deploy CrowdSec WAF rules/scenarios.
- [badchars/cloud-audit-mcp](https://github.com/badchars/cloud-audit-mcp) 🧩🏠 — 38 tools / 60+ AWS, Azure and GCP misconfiguration, IAM and exposure checks.
- [Su1ph3r/Nubicustos](https://github.com/Su1ph3r/Nubicustos) 🧩🏠 — Normalizes Prowler/ScoutSuite/Trivy/Checkov/TruffleHog, correlates attack paths and exposes an MCP server.
- [prowler-cloud/prowler](https://github.com/prowler-cloud/prowler) 🏛️🏠 — 500+ CSPM/compliance checks; MCP wrapper available via [hackerdogs](https://github.com/hackerdogs-ai/hd-mcpservers-docker).
- [nccgroup/ScoutSuite](https://github.com/nccgroup/ScoutSuite) 🏛️🏠 — Multi-cloud auditing; MCP wrapper via hackerdogs.
- [bridgecrewio/checkov](https://github.com/bridgecrewio/checkov) 🏛️🏠 — IaC security scanning; MCP wrapper via hackerdogs.
- [hashicorp/terraform-mcp-server](https://github.com/hashicorp/terraform-mcp-server) 🏛️🏠 — Terraform IaC analysis for cloud misconfigurations and hardcoded secrets.
- [ritvikindupuri/FalcoMCP](https://github.com/ritvikindupuri/FalcoMCP) 🧩🏠 — Falco/Falcosidekick alert triage and Kubernetes correlation.
- [technoxi/cilium-mcp](https://github.com/technoxi/cilium-mcp) 🧩🏠 — Cilium/Hubble investigation and network-policy analysis.
- [aadhilam/mcp-whisker-go](https://github.com/aadhilam/mcp-whisker-go) 🧩🏠 — Calico Whisker flow-log and policy analysis.
- [Snowflake-Labs/mcp](https://github.com/Snowflake-Labs/mcp) 🏛️☁️ — Snowflake data access/audit (useful for exfiltration simulation).

## Kubernetes & Container Security

- [Flux159/mcp-server-kubernetes](https://github.com/Flux159/mcp-server-kubernetes) 🧩🏠 — Enumerate and manage clusters, pods, RBAC and security settings.
- [aquasecurity/kube-hunter](https://github.com/aquasecurity/kube-hunter) 🏛️🏠 — Kubernetes penetration testing; MCP wrapper via hackerdogs.
- [aquasecurity/kube-bench](https://github.com/aquasecurity/kube-bench) 🏛️🏠 — CIS Kubernetes benchmark; MCP wrapper via hackerdogs.
- [aquasecurity/trivy-mcp](https://github.com/aquasecurity/trivy-mcp) 🏛️🏠 — Container image and workload vulnerability/misconfiguration scanning.
- [ritvikindupuri/FalcoMCP](https://github.com/ritvikindupuri/FalcoMCP) 🧩🏠 — Runtime threat detection.
- [technoxi/cilium-mcp](https://github.com/technoxi/cilium-mcp) · [aadhilam/mcp-whisker-go](https://github.com/aadhilam/mcp-whisker-go) — Network policy analysis.
- [stacklok/toolhive](https://github.com/stacklok/toolhive) 🧩🏠 — Secure MCP server deployment and registry (runs MCP servers in containers).

---

# 🏭 Industrial, IoT & Hardware

## ICS / OT / SCADA

- [Citedrelevance/breachspider-mcp](https://github.com/Citedrelevance/breachspider-mcp) 🧩☁️ — ICS/OT and IT vulnerability intelligence: matches devices by vendor, product and firmware version to the CVEs affecting that exact version, with vendor CSAF/CISA ICS/NVD advisories, fixes and CISA KEV status (**from PR #7**).
- [0xhackerfren/ICS-Explotation-MCP](https://github.com/0xhackerfren/ICS-Explotation-MCP) 🧩🏠⚠️ — OPC-UA, S7comm, BACnet, Modbus and EtherNet/IP discovery, enumeration, variable read/write and trust-list testing.
- [aqamahn/MCP-server-Tenable-OT-V2](https://github.com/aqamahn/MCP-server-Tenable-OT-V2) 🧩🏠⚠️ — Tenable OT asset inventory, vulnerabilities, events and policies, with opt-in dry-run-by-default writes.
- [pepe57/ot-security-mcp](https://github.com/pepe57/ot-security-mcp) 🧩🏠 — Query IEC 62443, NIST 800-82, NIST 800-53 and MITRE ATT&CK for ICS as a standards reference.
- [shriramkv/opcua-mcp](https://github.com/shriramkv/opcua-mcp) 🧩🏠 — OPC-UA read/write with read-only default, allowlists and typed writes.
- [IndustriAgents/OPCUA-MCP](https://github.com/industriagents/opcua-mcp) 🧩🏠 — Observe/operator/full profiles, alarms, subscriptions and audit logging.
- [kevin-rieck/managed-opcua-mcp](https://github.com/kevin-rieck/managed-opcua-mcp) 🧩🏠 — Read access plus operator-defined semantic controls; high-risk writes rejected.
- [alikup-ai/otgate](https://github.com/alikup-ai/otgate) 🧩🏠 — OT-aware authorization gateway: value ranges, rate limits, interlocks and human approval before writes.
- [winccoa/winccoa-ae-js-mcpserver](https://github.com/winccoa/winccoa-ae-js-mcpserver) 🏛️🏠⚠️ — Siemens WinCC OA SCADA integration with granular read/write tool selection.
- [0xhackerfren/Windows-Memory-Forensics-MCP](https://github.com/0xhackerfren/Windows-Memory-Forensics-MCP) 🧩🏠 — Also used for OT/forensic host analysis.

## IoT & Smart Home

- [emirmrkaljevic/iotaudit](https://github.com/emirmrkaljevic/iotaudit) 🧩🏠 — Local MCP server/CLI to audit smart-home devices: traffic destinations/countries, plaintext traffic, open ports, default credentials, UPnP forwards and A–F grades.
- [badchars/wifi-security-mcp-server](https://github.com/badchars/wifi-security-mcp-server) 🧩🏠 — 34 tools / 9 knowledge bases covering WiFi, Bluetooth, RF, NFC/RFID, cellular/5G, Zigbee, Z-Wave, MQTT, LoRaWAN, MouseJack and drone RF.
- [pdubbbbbs/blueguard-mcp-server](https://github.com/pdubbbbbs/blueguard-mcp-server) 🧩🏠 — BLE scanning, GATT interrogation, threat scoring, baselines and continuous monitoring.
- [jonastbrg/FlipperAgent](https://github.com/jonastbrg/FlipperAgent) 🧩🏠⚠️ — 67+ tools for Flipper Zero and ESP32 Marauder across BLE, WiFi, Sub-GHz, IR, NFC/RFID and BadUSB.
- [morepriyam/triclops](https://github.com/morepriyam/triclops) 🧩🏠⚠️ — On-device orchestration of Flipper Zero, ESP32 Marauder and AWOK Biscuit (238 tools, danger-gated).

## Wireless, RF & Hardware

- [badchars/wifi-security-mcp-server](https://github.com/badchars/wifi-security-mcp-server) 🧩🏠 — Full-spectrum wireless security analysis (no active transmission).
- [jonastbrg/FlipperAgent](https://github.com/jonastbrg/FlipperAgent) 🧩🏠⚠️ — Real hardware control (Sub-GHz replay, NFC/RFID clone, BadUSB).
- [morepriyam/triclops](https://github.com/morepriyam/triclops) 🧩🏠⚠️ — 238 tools across three wireless chips, human-confirmed attacks.
- [pdubbbbbs/blueguard-mcp-server](https://github.com/pdubbbbbs/blueguard-mcp-server) 🧩🏠 — BLE threat detection.
- [zent7x/mcp-guard](https://github.com/zent7x/mcp-guard) 🧩🏠 — Local hardware/forensics tools: WiFi, Bluetooth, USB, ARP, port/banner scanning, secrets and persistence checks.
- [badchars/wifi-security-mcp-server](https://github.com/badchars/wifi-security-mcp-server) · [hackerdogs Wifiphisher](https://github.com/hackerdogs-ai/hd-mcpservers-docker) 🧩📦⚠️ — WiFi phishing/credential-harvesting wrapper.

---

# 🔬 Specialized Domains

## Reverse Engineering & Binary Analysis

- [LaurieWired/GhidraMCP](https://github.com/LaurieWired/GhidraMCP) 🧩🏠 — Ghidra decompilation, symbols and program inspection.
- [Bamimore-Tomi/ghidra_mcp](https://github.com/Bamimore-Tomi/ghidra_mcp) 🧩🏠 — Alternative Ghidra binary-analysis server.
- [clearbluejar/pyghidra-mcp](https://github.com/clearbluejar/pyghidra-mcp) 🧩🏠 — Headless-first/GUI Ghidra with project-wide analysis and cross-binary tracing.
- [HexRaysSA/ida-mcp](https://github.com/HexRaysSA/ida-mcp) 🏛️🏠 — Official Hex-Rays IDA 9.4+ server (GUI and headless).
- [mrexodia/ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp) 🧩🏠 — Community IDA Pro server with GUI and `idalib` modes.
- [MxIris-Reverse-Engineering/ida-mcp-server](https://github.com/MxIris-Reverse-Engineering/ida-mcp-server) 🧩🏠 — Remote commands to IDA Pro.
- [fosdickio/binary_ninja_mcp](https://github.com/fosdickio/binary_ninja_mcp) 🧩🏠 — Binary Ninja decompilation, cross-references, types and editing.
- [MCPPhalanx/binaryninja-mcp](https://github.com/MCPPhalanx/binaryninja-mcp) 🧩🏠 — Alternative Binary Ninja integration.
- [radareorg/radare2-mcp](https://github.com/radareorg/radare2-mcp) 🏛️🏠 — Disassembly and binary analysis over stdio/HTTP with optional auth.
- [NadavLor/windbg-ext-mcp](https://github.com/NadavLor/windbg-ext-mcp) 🧩🏠 — AI-assisted kernel debugging and live crash-dump analysis.
- [svnscha/mcp-windbg](https://github.com/svnscha/mcp-windbg) 🧩🏠 — WinDbg/CDB crash-dump analysis and execution control.
- [bromoket/x64dbg_mcp](https://github.com/bromoket/x64dbg_mcp) 🧩🏠 — 152 Windows debugging, memory-analysis and anti-debug tools.
- [signal-slot/mcp-gdb](https://github.com/signal-slot/mcp-gdb) · [stass/lldb-mcp](https://github.com/stass/lldb-mcp) · [pwno-io/pwno-mcp](https://github.com/pwno-io/pwno-mcp) 🧩🏠 — GDB/LLDB/pwndbg exploitation workflows.
- [dnakov/frida-mcp](https://github.com/dnakov/frida-mcp) 🧩🏠 — Dynamic instrumentation and hooking.
- [Adancurusul/embedded-debugger-mcp](https://github.com/Adancurusul/embedded-debugger-mcp) 🧩🏠 — ARM/RISC-V embedded debugging via probe-rs.
- [LING71671/open-reverselab](https://github.com/LING71671/open-reverselab) 🧩🏠 — 100+ RE tools (Ghidra headless, Frida, x64dbg, Rizin, YARA) with a CTF/APK/PE knowledge base.
- [morluto/rea](https://github.com/morluto/rea) 🧩🏠 — Agent-assisted RE of native binaries, Electron/JS apps and .NET assemblies with evidence provenance.
- [dagoSte/reverseai](https://github.com/dagoSte/reverseai) 🧩🏠 — Offline static RE of ELF/PE/Mach-O, APK and JS packages with independent review.
- [JordyZomer/codeql-mcp](https://github.com/JordyZomer/codeql-mcp) 🧩🏠 — CodeQL variant analysis for source-level vulnerability research.

## Mobile & APK Security

- [zinja-coder/jadx-ai-mcp](https://github.com/zinja-coder/jadx-ai-mcp) 🧩🏠 — JADX plugin and MCP server for Android decompilation, inspection, renaming, cross-references and debugging.
- [zinja-coder/jadx-mcp-server](https://github.com/zinja-coder/jadx-mcp-server) 🧩🏠 — Static APK analysis via Jadx with remote command execution.
- [mobilehackinglab/jadx-mcp-plugin](https://github.com/mobilehackinglab/jadx-mcp-plugin) 🧩🏠 — JADX decompiler plugin exposing MCP tools.
- [zinja-coder/apktool-mcp-server](https://github.com/zinja-coder/apktool-mcp-server) 🧩🏠 — Decompile and inspect Android manifests and resources.
- [pullkitsan/mobsf-mcp-server](https://github.com/pullkitsan/mobsf-mcp-server) 🧩🏠 — Scan/analyze APK/IPA with Mobile Security Framework (MobSF).
- [mobile-next/mobile-mcp](https://github.com/mobile-next/mobile-mcp) 🧩🏠 — Cross-platform iOS/Android automation on emulators and devices.
- [nim444/mcp-android-server-python](https://github.com/nim444/mcp-android-server-python) 🧩🏠 — Android automation and UI inspection via uiautomator2.

## Cryptography & Post-Quantum

- [quantakrypto/pqc-tools](https://github.com/quantakrypto/pqc-tools) 🧩🏠 — Post-quantum readiness: scan code/dependencies for quantum-vulnerable RSA/ECDSA/ECDH, plan migration and verify fixes (offline, zero deps, Apache-2.0).
- [acumenix/astracipher](https://github.com/acumenix/astracipher) 🧩🏠 — W3C DID/VC identity with NIST ML-DSA-65 (FIPS 204) hybrid PQC signatures and capability-bounded authorization.
- [MorDavid/hashcat-mcp](https://github.com/MorDavid/hashcat-mcp) 🧩🏠 — Hash cracking and cryptographic workflow orchestration.
- [zent7x/mcp-guard](https://github.com/zent7x/mcp-guard) 🧩🏠 — Local JWT decode and algorithm/expiry/security warnings.
- [hashicorp/vault-mcp-server](https://github.com/hashicorp/vault-mcp-server) 🏛️🏠 — PKI, secrets and key-material operations.

## Web3 & Blockchain Security

- [trailofbits/slither-mcp](https://github.com/trailofbits/slither-mcp) 🏛️🏠 — Static analysis for Solidity smart contracts with Trail of Bits' Slither.
- [Cyfrin/aderyn](https://github.com/Cyfrin/aderyn) 🏛️🏠 — Fast Solidity static analysis.
- [GoPlusSecurity/goplus-mcp](https://github.com/GoPlusSecurity/goplus-mcp) 🏛️☁️ — Token security, malicious-address and phishing detection, NFT/approval security across EVM, Solana, Tron and Sui.
- [blockscout/mcp-server](https://github.com/blockscout/mcp-server) 🏛️☁️ — Multi-chain balances, tokens, NFTs, contract metadata/ABI and read-only contract calls.
- [EzequielLech/chainguard-mcp](https://github.com/EzequielLech/chainguard-mcp) 🧩☁️ — EVM/Solana wallet security: EIP-7702 hijacks, ERC-20 allowances, Token-2022 audits.
- [iriscan.app/mcp](https://iriscan.app/mcp) 🧩☁️ — Wallet attribution, funding sources, mixer/bridge tracing and labels.
- [LakeSky/bridge-watch](https://github.com/LakeSky/bridge-watch) 🧩☁️ — On-chain address intelligence and bridge-transfer alerts.
- [mcpdotdirect/evm-mcp-server](https://github.com/mcpdotdirect/evm-mcp-server) 🧩☁️ — General EVM interaction across Ethereum, Base, Arbitrum, Polygon and more.
- [sumsun-dev/awesome-web3-claude](https://github.com/sumsun-dev/awesome-web3-claude/blob/main/README_EN.md) 📚 — Web3 MCP/agent directory including onchain, smart-contract and DeFi servers.

## Phishing & Email Security

- [pipeworx-io/mcp-urlscan-io](https://github.com/pipeworx-io/mcp-urlscan-io) 🧩☁️ — URL/phishing investigation, search, result retrieval and scan submission.
- [BurtTheCoder/mcp-dnstwist](https://github.com/BurtTheCoder/mcp-dnstwist) 🧩🏠 — Typosquatting and phishing-domain detection.
- [Geoff-Robin/Email-Phishing-Detection-MCP](https://github.com/Geoff-Robin/Email-Phishing-Detection-MCP) 🧩🏠 — ONNX classifier that labels email text as normal or phishing.
- [ExposureGuard/exposureguard-mcp](https://github.com/ExposureGuard/exposureguard-mcp) 🧩☁️ — 8-check domain audit: SPF, DMARC, SSL, headers, DNSSEC, ports and fix snippets.
- [hexablob/ismalicious-mcp-server](https://github.com/hexablob/ismalicious-mcp-server) 🧩☁️ — Reputation and prompt-injection scans of untrusted text.
- [OpenBait lookalike domains](https://openbait.com/tools/typosquat-check) 🧩☁️ — Brand-lookalike domain discovery.
- [GoPlusSecurity/goplus-mcp](https://github.com/GoPlusSecurity/goplus-mcp) 🧩☁️ — Crypto phishing-site detection.
- [badchars/darknet-mcp-server](https://github.com/badchars/darknet-mcp-server) 🧩🏠 — Credential/breach and phishing infrastructure intelligence.

## Privacy, DLP & Data Security

- [r3352/redact-mcp](https://github.com/r3352/redact-mcp) 🧩🏠 — Auto-obfuscate sensitive data with regex and AI/NER detection.
- [Strac MCP DLP](https://www.strac.io/blog/mcp-dlp) 🧩☁️ — Data-loss prevention for MCP deployments.
- [zent7x/mcp-guard](https://github.com/zent7x/mcp-guard) 🧩🏠 — Local secret scanning, file hashing and persistence checks.
- [eqtylab/mcp-guardian](https://github.com/eqtylab/mcp-guardian) 🧩🏠 — Proxy and access control for MCP servers.
- [ressl/mcp-firewall](https://github.com/ressl/mcp-firewall) 🧩🏠 — Policy enforcement, threat detection and compliance-ready audit logging.
- [Alepha188838884/context-firewall](https://github.com/Alepha188838884/context-firewall) 🧩🏠 — Provenance-aware MCP proxy that blocks untrusted tool-result data flows.

## Compliance, GRC & Risk

- [aristiun/aribot-mcp](https://github.com/aristiun/aribot-mcp) 🧩☁️ — STRIDE/LINDDUN threat modeling with NIST/ISO 27001/SOC 2 traceability and remediation.
- [pepe57/ot-security-mcp](https://github.com/pepe57/ot-security-mcp) 🧩🏠 — IEC 62443, NIST 800-82/800-53 and ATT&CK for ICS.
- [cyanheads/sanctions-screening-mcp-server](https://github.com/cyanheads/sanctions-screening-mcp-server) 🧩🏠 — OFAC/EU/UK/UN sanctions and GLEIF ownership.
- [mefos-lab/sift](https://github.com/mefos-lab/sift) 🧩📦 — Shell-company, nominee, phoenix and circular-ownership detection across public records.
- [itulo/eu-nordic-open-data-mcp](https://github.com/itulo/eu-nordic-open-data-mcp) 🧩🏠 — EU sanctions, TED tenders, VIES VAT, GLEIF, recalls and EUVD.
- [sophymarine/openregistry](https://github.com/sophymarine/openregistry) 🧩☁️ — Global corporate registry data for KYB.
- [stefanoamorelli/companies-house-mcp](https://github.com/stefanoamorelli/companies-house-mcp) 🧩☁️ — UK Companies House compliance records.
- [TheSkeenAdvantage/mcp-bitisght](https://github.com/TheSkeenAdvantage/mcp-bitisght) 🧩☁️ — BitSight third-party security-risk monitoring.
- [CallMarcus/security-scorecard-mcp](https://github.com/CallMarcus/security-scorecard-mcp) 🧩☁️ — SecurityScorecard issue triage, asset discovery and score analysis.
- [leroylim/upguard-cyberrisk-mcp-server-nodejs](https://github.com/leroylim/upguard-cyberrisk-mcp-server-nodejs) 🧩☁️ — UpGuard CyberRisk assessment.

## AI, LLM & MCP Security

> The agent supply chain is now a first-class security domain. These tools audit MCP servers, defend agents, and test LLM workflows.

- [invariantlabs-ai/mcp-scan](https://github.com/invariantlabs-ai/mcp-scan) 🧩🏠 — Detects prompt injection, tool poisoning and MCP security issues.
- [snyk/agent-scan](https://github.com/snyk/agent-scan) 🧩🏠 — Security scanner for AI agents, MCP servers and agent skills.
- [cisco-ai-defense/mcp-scanner](https://github.com/cisco-ai-defense/mcp-scanner) 🧩🏠 — Scans MCP servers for threats and findings.
- [tayler-id/mcphound](https://github.com/tayler-id/mcphound) 🧩🏠 — Attack paths, tool poisoning, typosquats, CVEs, trust scores and rug-pull detection.
- [tamish560/mcprobe](https://github.com/tamish560/mcprobe) 🧩🏠 — Go single-binary scanner for tool-description injection, shadowing and drift (text/JSON/SARIF).
- [ModelContextProtocol-Security/mcpserver-audit](https://github.com/ModelContextProtocol-Security/mcpserver-audit) 🧩🏠 — CSA MCP Security initiative server audit.
- [slowmist/MCP-Security-Checklist](https://github.com/slowmist/MCP-Security-Checklist) 📚 — Comprehensive MCP security checklist.
- [ressl/mcp-firewall](https://github.com/ressl/mcp-firewall) 🧩🏠 — Runtime policy enforcement and audit logging.
- [General-Analysis/mcp-guard](https://github.com/General-Analysis/mcp-guard) · [GenTelLab/MCP-Guard](https://github.com/GenTelLab/MCP-Guard) 🧩🏠 — Prompt-injection defense and defense-in-depth research framework.
- [promptfoo](https://www.promptfoo.dev/docs/red-team/mcp-security-testing/) 🧩 — Red-team testing framework with MCP proxy.
- [eqtylab/mcp-guardian](https://github.com/eqtylab/mcp-guardian) 🧩🏠 — Proxy and access control.
- [riseandignite/mcp-shield](https://github.com/riseandignite/mcp-shield) 🧩🏠 — Security scanner for MCP servers.
- [stacklok/toolhive](https://github.com/stacklok/toolhive) 🧩🏠 — Secure MCP deployment/registry.
- [shinzo-labs/heimdall](https://github.com/shinzo-labs/heimdall) 🧩🏠 — Access control and governance for MCP tools.
- [Paraphern/rugsnare](https://github.com/Paraphern/rugsnare) 🧩🏠 — Pin and diff tool contracts to catch silent drift.
- [Alepha188838884/context-firewall](https://github.com/Alepha188838884/context-firewall) 🧩🏠 — Provenance gateway rejecting untrusted tool-result flows.
- [jonadas-tech/agentic-perimeter](https://github.com/jonadas-tech/agentic-perimeter) 🧩🏠 — Supply-chain and transport provenance auditing.
- [hashgraph-online/hol-guard](https://github.com/hashgraph-online/hol-guard) 🧩🏠 — Local-first security controls for agent actions and MCP tool calls.
- [SiliconPsycheLabs/gate](https://github.com/SiliconPsycheLabs/gate) 🧩🏠 — Cedar-based tool-call policy gate (enforce mode required for blocking).
- [msoedov/agentic_security](https://github.com/msoedov/agentic_security) 🧩 — Vulnerability scanner for agent workflows and LLMs.
- [agentfence/agentfence](https://github.com/agentfence/agentfence) 🧩 — Platform for testing AI-agent security.
- [harishsg993010/damn-vulnerable-MCP-server](https://github.com/harishsg993010/damn-vulnerable-MCP-server) 🧩🏠 — Deliberately vulnerable MCP server for CTF/training.
- [invariantlabs-ai/mcp-injection-experiments](https://github.com/invariantlabs-ai/mcp-injection-experiments) 🧩 — Tool-poisoning/injection PoCs.
- [slowmist/MasterMCP](https://github.com/slowmist/MasterMCP) 🧩 — Cross-MCP attack research toolkit.
- [trustabl/agent-reliability-analyzer](https://github.com/trustabl/agent-reliability-analyzer) 🏛️🏠 — Deterministic scanner for agent and MCP server code that flags vague tool descriptions, untyped parameters, missing timeouts, absent guardrails and over-broad tool grants, and applies fixes (text/JSON/SARIF).
- [trustabl/agent-network-access-probe](https://github.com/trustabl/agent-network-access-probe) 🏛️🏠 — Runs an agent tool in a network-blocked sandbox and drafts a least-privilege egress allow list from the destinations it actually reaches, with Sigstore-signed run manifests.
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/) · [OWASP MCP Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html) · [NSA MCP Security Guide](https://media.defense.gov/2026/Jun/02/2003943289/-1/-1/0/CSI_MCP_SECURITY.PDF) 📚 — Standards and guidance.
- [tamish560/awesome-mcp-security](https://github.com/tamish560/awesome-mcp-security) · [Puliczek/awesome-mcp-security](https://github.com/Puliczek/awesome-mcp-security) 📚 — Curated MCP security tooling and research.

## Learning, CTF & Labs

- [harishsg993010/damn-vulnerable-MCP-server](https://github.com/harishsg993010/damn-vulnerable-MCP-server) 🧩🏠 — Deliberately vulnerable MCP CTF.
- [microsoft/CyberBattleSim](https://github.com/microsoft/CyberBattleSim) 🧩 — Attack/defense simulation for autonomous agents.
- [invariantlabs-ai/mcp-injection-experiments](https://github.com/invariantlabs-ai/mcp-injection-experiments) 🧩 — MCP injection PoCs.
- [AKCodez/hackingtool-plugin](https://github.com/AKCodez/hackingtool-plugin) 🧩 — Claude Code plugin wrapping 183+ pentest/OSINT tools.
- [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) 📚 — 817 structured cybersecurity skills mapped to MITRE ATT&CK and other frameworks (skills, not MCP servers).
- [elementalsouls/Claude-OSINT](https://github.com/elementalsouls/Claude-OSINT) 🧩 — OSINT skills pack (not an MCP server).
- [msoedov/agentic_security](https://github.com/msoedov/agentic_security) 🧩 — Agent/LLM vulnerability scanner.

---

## 📚 Directories, Clients & Resources

### MCP directories & awesome lists

- [Official MCP Registry](https://registry.modelcontextprotocol.io/) — Discovery (not a security certification).
- [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) — Large general MCP directory.
- [wong2/awesome-mcp-servers](https://github.com/wong2/awesome-mcp-servers) — Community MCP list.
- [okanyildiz/awesome-security-mcp](https://github.com/okanyildiz/awesome-security-mcp) — Verified security MCP list (source for many entries).
- [mordavid/awesome-cyber-security-mcp](https://github.com/mordavid/awesome-cyber-security-mcp) — Cyber-security MCP tools by niche.
- [soxoj/awesome-osint-mcp-servers](https://github.com/soxoj/awesome-osint-mcp-servers) — OSINT MCP servers.
- [r00t-kim/awesome-offensive-mcp](https://github.com/r00t-kim/awesome-offensive-mcp) — Offensive/red-team MCP.
- [BehiSecc/awesome-bugbounty-mcp](https://github.com/BehiSecc/awesome-bugbounty-mcp) — Bug-bounty MCP.
- [raphabot/awesome-cybersecurity-agentic-ai](https://github.com/raphabot/awesome-cybersecurity-agentic-ai) — Agentic cybersecurity AI and MCP.
- [scboln/Offensive-MCP-Servers-List](https://github.com/scboln/Offensive-MCP-Servers-List) — Offensive MCP servers.
- [ismailkho/awesome-mcp-servers-security](https://github.com/ismailkho/awesome-mcp-servers-security) — Scored security MCP directory.
- [mcp.so](https://mcp.so) · [Glama](https://glama.ai/mcp/servers) · [Not Human Search](https://nothumansearch.ai) · [Signal Lab](https://signal-lab.qdt.ai) — Directories and discovery.

### Clients & hosts

- [Claude Desktop / Connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) · [Claude Code](https://code.claude.com/docs/en/mcp) — Anthropic clients.
- [Cursor](https://cursor.com/docs/mcp) · [Cline](https://docs.cline.bot/mcp/mcp-overview) · [Roo Code](https://roocodeinc.github.io/Roo-Code/features/mcp/using-mcp-in-roo/) · [Continue](https://docs.continue.dev/customize/mcp-tools) · [VS Code Copilot](https://code.visualstudio.com/docs/agent-customization/mcp-servers) · [Windsurf Cascade](https://docs.devin.ai/windsurf/plugins/cascade/mcp) · [Zed](https://zed.dev/docs/ai/mcp).
- [OpenAI Codex](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) · [Gemini CLI](https://geminicli.com/docs/tools/mcp-server/) · [Kimi Code](https://www.kimi.com/code/docs/en/kimi-code-cli/customization/mcp.html) · [Kiro](https://kiro.dev/docs/mcp/configuration/) · [OpenCode](https://opencode.ai/docs/mcp-servers/).
- [goose](https://goose-docs.ai/) · [LibreChat](https://www.librechat.ai/docs/features/mcp) — Open-source MCP-native clients.
- [open-webui/mcpo](https://github.com/open-webui/mcpo) — Bridge Web UI to MCP backends.

### Documentation

- [MCP Specification](https://modelcontextprotocol.io/specification) — Protocol, transports, authorization.
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) — Official testing/debugging UI.
- [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) — Reference servers (Fetch, Filesystem, Git, Memory, Time, Everything).
- [MCP Security Best Practices](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices).

---

## 🔐 MCP Security Best Practices

1. **Treat all tool metadata and results as untrusted input.** Tool descriptions, schemas, web pages, documents, emails and returned data can carry indirect prompt injection. Filtering alone is not authorization.
2. **Vet and pin servers and tool definitions.** Review source, publisher, install command, dependencies and schemas; pin versions/hashes; re-review on change. Registry presence or stars ≠ trust.
3. **Default to least privilege and read-only.** Enable only required servers/tools, use read-only roles/scopes, filesystem allowlists and narrowly scoped cloud identities.
4. **Require risk-appropriate approval.** Show full arguments and confirm writes, deletes, payments, credential changes, scans, exploitation and other irreversible actions.
5. **Handle secrets as credentials, not prompts.** Use OS keychains or a secret manager, short-lived tokens and minimal env vars; never put secrets in repos, prompts, URLs or logs.
6. **Validate remote authorization correctly.** Use TLS/OAuth, validate audience and issuer, reject tokens not issued for the server, avoid token passthrough, never put tokens in query strings, and use PKCE plus issuer binding (`iss`, RFC 9207) and single-use `state`.
7. **Harden the transport.** stdio does not sandbox the child; Streamable HTTP removed protocol-level sessions — bind state to the authenticated principal, validate `Origin`/`Host`, bind local services to loopback, and enforce header/body consistency at gateways.
8. **Sandbox local servers.** Dedicated unprivileged identity, restricted filesystem/process/network, no sensitive mounts or Docker socket unless required.
9. **Constrain network and exfiltration paths.** Egress allowlists, SSRF protections, URL/redirect validation, private-address blocking, timeouts, rate and output-size limits.
10. **Add offensive-security-specific controls.** Isolated authorized environments, target allowlists, non-root identities, read-only defaults, bounded scans, approval gates and complete audit logs. Avoid unrestricted shell wrappers.
11. **Log without creating another secret store.** Record actor, server, tool, arguments, status and timestamp; redact secrets and sensitive content; alert on new tools, definition drift and unusual call frequency.
12. **Warn about submissions and samples.** VirusTotal and similar services may share submitted files/URLs. A hash lookup is not permission to upload the underlying file.

---

## 🤝 Contributing

Contributions are very welcome! To add a server:

1. Open a PR editing `README.md` (one logical change per PR is ideal).
2. Place the entry in the most specific niche section, alphabetically where practical.
3. Use the format: `- [owner/repo](https://github.com/owner/repo) 🏷️ — One-sentence, factual description.`
4. Verify the link resolves, the project is MCP-related, and the description matches the current README.
5. Mark official/vendor projects with 🏛️, hosted services with ☁️, and dangerous capabilities with ⚠️.
6. Disclose affiliation if you are the maintainer.
7. No duplicates, dead links, pure marketing, or general-purpose non-security tools.

> Security tools are dual-use. By contributing you confirm the project is intended for authorized testing and that you have the right to share it.

---

## 📄 License

This list is released under the [MIT License](LICENSE). Individual projects retain their own licenses — check each repository before use.

---

<sub>Maintained by [JoasASantos](https://github.com/JoasASantos) and contributors. Last reviewed December 2026. Inclusion is not an endorsement; always audit before connecting a server to your environment.</sub>
