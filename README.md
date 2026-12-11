# Paul Ngumii

**Lead Software Engineer · Telecom platforms, network automation and full-stack products**

Nairobi, Kenya · [ngumii.com](https://ngumii.com) · [LinkedIn](https://linkedin.com/in/paulngumii) · [paul@ngumii.com](mailto:paul@ngumii.com) · [Résumé](https://ngumii.com/resume)

I've spent 14 years building software, 9 of them in telecom (ISP and VoIP). At **Jamii Telecommunications (Faiba)** I lead a team of 4 developers. We build the Faiba customer app, its API, and the network-access and automation platforms behind them, which serve about **300,000 subscribers**. At **Lightup Networks** I build the tooling that provisions and runs a production VoIP network.

Most of this work is in private repositories, so this page summarizes it.

## What I work on

- **Network access:** NaaS is one REST API in front of GenieACS (TR-069) and FreeRADIUS (AAA). It runs redundantly on a MongoDB replica set and MariaDB Galera, and it provisions devices according to their vendor (OUI).
- **Fibre-fault automation:** OLT alarms (LOS, low Rx) are matched to customers in billing, ticketed in CRM and sent out by SMS. Tickets close automatically once SSH/SNMP power checks confirm the line is back. This works across three OLT model families.
- **Customer platforms:** I merged the separate native Android and iOS apps into one React Native + Expo app, which cut duplicate mobile work by about 50%. Its release pipeline uses EAS, OTA updates, feature flags and forced updates. I also built the Laravel API behind it, which connects M-Pesa, Emerald billing, BSS/OCS and Sipwise.
- **VoIP operations:** Asterisk and Kamailio configs are generated and deployed with a dry run first. The `lightup` CLI manages the fleet: backups, diffs, multi-server sync, test calls and usage reports. I also built a SIP/RTP packet-capture triage tool for call-quality issues.
- **Internal tools:** JTL Hub, an HR, service desk and network operations platform built with Go services and a Next.js console. Also KRA eTIMS/ESD tax signing for billing documents.

## Tech stack

| Area | Tools |
|---|---|
| Telecom | RADIUS (FreeRADIUS), TR-069/CWMP (GenieACS), GPON/OLT, SIP/RTP (Kamailio, Asterisk), Sipwise |
| Backend | PHP (Laravel, Lumen), Go, Python, Bash, Node.js, REST, SOAP, OAuth2, queues and schedulers |
| Frontend & mobile | TypeScript, React, Next.js, React Native, Expo/EAS, Tailwind CSS, NativeWind |
| Data | MySQL, MariaDB Galera, PostgreSQL, MongoDB, SQL Server, SQLite, Redis, RabbitMQ |
| Infrastructure | Docker, Nginx, Linux, Ansible, Git, Gitea Actions and GitHub Actions CI/CD |
| Integrations | M-Pesa, Emerald billing, BSS/OCS, SAP, KRA eTIMS/ESD, CRM, SMS gateways |

## Experience

| Role | Company | Dates |
|---|---|---|
| Lead Software Engineer | Jamii Telecommunications Ltd (Faiba), Nairobi | May 2019 – present |
| Software Engineer (part-time) | Lightup Networks, remote (Switzerland) | Nov 2023 – present |
| Senior Software Developer | Shimba Technologies, Nairobi | Oct 2017 – Nov 2018 |
| Independent IT Consultant | [SimpleKraft](https://simplekraft.co.ke), Nairobi | May 2014 – Oct 2017 |
| Software Developer | OpenWorld Ltd, Nairobi | Oct 2012 – May 2014 |

**Education:** BSc Computer Technology, Jomo Kenyatta University of Agriculture and Technology (Second Class Honours, Upper Division), 2009 – 2012.

The full résumé is at [ngumii.com/resume](https://ngumii.com/resume).

## Get in touch

I'm open to conversations about telecom software, network automation and platform engineering. Email [paul@ngumii.com](mailto:paul@ngumii.com) or find me on [LinkedIn](https://linkedin.com/in/paulngumii).
