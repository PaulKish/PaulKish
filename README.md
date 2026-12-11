# Paul Ngumii

**Lead Software Engineer · Telecom platforms, network automation and AI-assisted operations**

Nairobi, Kenya · [ngumii.com](https://ngumii.com) · [LinkedIn](https://linkedin.com/in/paulngumii) · [paul@ngumii.com](mailto:paul@ngumii.com) · [Résumé](https://ngumii.com/resume)

I've spent 14 years in software, 9 of them in telecom (ISP and VoIP). At **Jamii Telecommunications (Faiba)** I lead a team of 5 building the customer app, its API and the network automation for Faiba, a Kenyan fibre and mobile ISP serving hundreds of thousands of customers. At **Lightup Networks** I build the tooling and AI-agent workflows that run a production VoIP network in Switzerland.

I work AI-first: coding agents do much of the building, and every production change still goes through a dry run and a human approval.

Most of this work is in private repositories, so this page summarizes it.

## What I work on

- **AI in operations:** I led the team that built an AI customer-support agent, which answers customers from live account data and the knowledge base. I've also turned VoIP operations runbooks into AI-agent workflows with dry-run and approval gates.
- **Customer platforms:** one React Native app, replacing separate Android and iOS apps, which cut duplicate work by about 50%. It ships 2–3 store releases a month. The Laravel API behind it handles payments (M-Pesa), billing and tax-compliant invoicing.
- **Network access:** NaaS is one API for setting up and troubleshooting home routers and broadband logins for tens of thousands of subscribers. It sits in front of GenieACS (TR-069) and FreeRADIUS and runs redundantly.
- **Fault automation:** fibre outage alarms from 100+ OLTs are matched to customers, ticketed and sent by SMS. Tickets close automatically once line checks confirm the fix.
- **VoIP operations:** a toolkit for a 17-server Asterisk/Kamailio network, including a 10-node call-termination cluster. It previews, backs up and verifies every change, and covers number provisioning, routing, fraud blocking and call-quality diagnostics.

## Side projects

Things I build for myself, mostly with AI coding agents:

- **[ngumii.com](https://ngumii.com):** my site (Astro, Vercel), with photography, writing and my résumé. It also hosts small installable web apps for habits and personal finance, fed by a macOS menu-bar app that imports bank and M-Pesa SMS.
- **Garmin training MCP server:** a local MCP server (Python) with 12 tools. It lets AI assistants such as Claude and Codex read my training data, plan and schedule workouts, and send them to my watch. Login tokens stay on the machine and never pass through the AI.
- **Home server:** a self-hosted Docker Compose stack of 24 services behind a Caddy reverse proxy. It runs home automation (Home Assistant), network-wide ad blocking (AdGuard Home), a media and audiobook library with automated syncing and disk-space clean-up, and system monitoring.
- **Garmin watch faces:** Connect IQ (Monkey C) watch faces, plus an altitude widget that graphs the day's elevation.
- **HDMI Viewer:** a low-latency Android app that shows a USB HDMI capture card full-screen, decoding frames in native code over libuvc.
- **RSS Reader:** a browser extension for Chrome, Edge and Brave, with unread counts, previews and background refresh.

## Tech stack

| Area | Tools |
|---|---|
| AI & agents | Claude Code, Codex, MCP servers, OpenAI and Anthropic APIs (tool calling, knowledge-base search, streaming) |
| Telecom | RADIUS (FreeRADIUS), TR-069 (GenieACS), GPON/OLT, SNMP, SIP/RTP (Kamailio, Asterisk) |
| Backend | PHP (Laravel), Go, Python, Bash, Node.js, REST, SOAP, OAuth2 |
| Frontend & mobile | TypeScript, React, Next.js, React Native, Expo |
| Data | MySQL, MariaDB Galera, PostgreSQL, MongoDB, SQL Server, Redis, RabbitMQ |
| Infrastructure | Docker, Linux, Ansible, CI/CD (Gitea and GitHub Actions) |

## Experience

| Role | Company | Dates |
|---|---|---|
| Lead Software Engineer | Jamii Telecommunications Ltd (Faiba), Nairobi | May 2019 – present |
| Software Engineer (part-time) | Lightup Networks, remote (Switzerland) | Nov 2023 – present |
| Senior Software Developer | Shimba Technologies, Nairobi | Oct 2017 – Nov 2018 |
| Independent IT Consultant | [SimpleKraft](https://simplekraft.co.ke), Nairobi | May 2014 – Oct 2017 |
| Software Developer | OpenWorld Ltd, Nairobi | Oct 2012 – May 2014 |

**Education:** BSc Computer Technology, Jomo Kenyatta University of Agriculture and Technology (Second Class Honours, Upper Division).

The full résumé is at [ngumii.com/resume](https://ngumii.com/resume).

## Get in touch

I'm open to conversations about telecom software, network automation, AI in operations and platform engineering. Email [paul@ngumii.com](mailto:paul@ngumii.com) or find me on [LinkedIn](https://linkedin.com/in/paulngumii).
