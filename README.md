# Umami Analytics (ATD)

Privacy-focused, self-hosted pageview and event analytics for City of Austin Transportation Department public-facing sites.

---

## Overview

This repo holds deployment config and documentation for TPW's self-hosted [Umami](https://umami.is) instance for website analytics. The dashboard is available at **https://umami.austinmobility.io**. We use it to collect privacy-friendly pageview and event data from public-facing sites such as:

- [Moped Editor](https://mobility.austin.gov/moped/)
- [Vision Zero Viewer](https://visionzero.austin.gov/viewer/)
- coming soon: [Data & Performance Hub](https://data.mobility.austin.gov) (including the Traffic Cameras page)

All data stays on our AWS infrastructure; no cookies or PII are collected.

## Getting started

**Use the live dashboard:** Open [https://umami.austinmobility.io](https://umami.austinmobility.io) and log in with the credentials in 1Password (**"Umami Analytics Login"**).

**Run Umami locally (optional):** With Docker and Docker Compose installed, clone this repo, add a `.env` from `.env.bastion.example` (set `POSTGRES_PASSWORD` and `APP_SECRET`), then run `docker compose up -d`. The app will be at http://localhost:3000.

- `docker-compose.bastion.yml` -> bastion/HAProxy setup (Umami + DB only)

**Manage the server (SSH + Docker):** Connect to the [RDS bastion host](https://app.gitbook.com/o/-LzDQOVGhTudbKRDGpUA/s/-M4Ul-hSBiM-3KkOynqS/servers/rds-bastion-host-ec2-instance), then run Docker Compose from the Umami project directory. Common commands:

| Command                                                                                                                              | Purpose                                                             |
| ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------- |
| See [bastion host docs](https://app.gitbook.com/o/-LzDQOVGhTudbKRDGpUA/s/-M4Ul-hSBiM-3KkOynqS/servers/rds-bastion-host-ec2-instance) | Connect to the bastion host                                         |
| `cd /srv/umami-analytics`                                                                                                            | Go to the Umami app directory on the bastion                        |
| `docker compose -f docker-compose.bastion.yml ps`                                                                                    | List bastion containers (umami, umami-db) and their status          |
| `docker compose -f docker-compose.bastion.yml logs -f umami`                                                                         | Stream Umami app logs                                               |
| `docker compose -f docker-compose.bastion.yml logs -f umami-db`                                                                      | Stream PostgreSQL logs                                              |
| `docker compose -f docker-compose.bastion.yml restart umami`                                                                         | Restart the Umami app only                                          |
| `docker compose -f docker-compose.bastion.yml up -d`                                                                                 | Start (or recreate) bastion services in the background              |
| `docker compose -f docker-compose.bastion.yml down`                                                                                  | Stop bastion services (add `-v` to remove DB volume; use with care) |
| `docker compose -f docker-compose.bastion.yml pull && docker compose -f docker-compose.bastion.yml up -d`                            | Pull latest images and restart                                      |

## Deployment (AWS)

Umami runs on a single EC2 instance in **us-east-1**. For permanent infrastructure, bastion uses `docker-compose.bastion.yml` (Umami + PostgreSQL), and HTTPS/DNS routing is handled by the shared HAProxy stack (`dts-services-haproxy`) and Route 53.

**Quick links (AWS Console, same account):**

- [EC2 instance](https://us-east-1.console.aws.amazon.com/ec2/home?region=us-east-1#InstanceDetails:instanceId=i-02fbf493d09a0e395)
- [Security group](https://us-east-1.console.aws.amazon.com/ec2/home?region=us-east-1#SecurityGroup:groupId=sg-0e4068bcdcd37215a)
- [Route 53 hosted zone (DNS)](https://us-east-1.console.aws.amazon.com/route53/v2/hostedzones?region=us-east-1#ListRecordSets/ZIY5NA61UOXR9)

## Adding tracking to a site

<!-- how to add sites to Umami quick summary. -->

## Custom event tracking

<!-- How to use events vs pageviews. -->

## Docs

- [Privacy notice (Umami analytics)](docs/privacy-policy.md) — Wording for site privacy pages
- [Bastion env template](.env.bastion.example)
- [Bastion compose file](docker-compose.bastion.yml)
