# Umami Analytics (ATD)

Privacy-focused, self-hosted pageview and event analytics for City of Austin Transportation Department public-facing sites.

---

## Overview

This repo holds deployment config and documentation for TPW's self-hosted [Umami](https://umami.is) instance for website analytics. The dashboard is available at **https://umami.austinmobility.io**. We use it to collect privacy-friendly pageview and event data from public-facing sites such as:

- [Moped Editor](https://mobility.austin.gov/moped/)
- [Vision Zero Viewer](https://visionzero.austin.gov/viewer/)
- [Data & Performance Hub](https://data.mobility.austin.gov)

All data stays on our AWS infrastructure; no cookies or PII are collected.

## Architecture

Umami runs as a Docker container on the [RDS bastion host](https://app.gitbook.com/o/-LzDQOVGhTudbKRDGpUA/s/-M4Ul-hSBiM-3KkOynqS/servers/rds-bastion-host-ec2-instance) (EC2 in **us-east-1**). **Analytics data lives in Amazon RDS for PostgreSQL**, not in a database container on the bastion. The bastion only runs the Umami app; it connects to RDS over TLS.

HTTPS/DNS for `umami.austinmobility.io` is handled by the shared HAProxy stack (`dts-services-haproxy`) and Route 53. The app listens on port **10000** on the host (mapped from container port 3000).

Compose file: [`docker-compose.yml`](docker-compose.yml) (Umami only). Env template: [`.env.bastion.example`](.env.bastion.example).

### RDS TLS certificate (`rds-global-bundle.pem`)

Umami connects to RDS with `sslmode=verify-full`, which requires Amazon's RDS certificate authority bundle so the client can verify the database server certificate.

- **What it is:** The [AWS RDS global CA certificate bundle](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html) (all commercial AWS Regions).
- **Where to get it:** Download from AWS and save it as `rds-global-bundle.pem` in the project root (same directory as `docker-compose.yml`). The file is gitignored — do not commit it.

```bash
curl -o rds-global-bundle.pem https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem
```

Compose mounts that file into the container at `/etc/ssl/certs/rds-global-bundle.pem`.

## Getting started

**Use the live dashboard:** Open [https://umami.austinmobility.io](https://umami.austinmobility.io) and log in with the credentials in 1Password (**"Umami Analytics Login"**).

**Run Umami on the bastion:** The app is meant to run on the bastion (which can reach RDS). Copy `.env.bastion.example` to `.env`, fill in RDS credentials and `APP_SECRET` from 1Password (**"Umami on bastion .env file"**), download `rds-global-bundle.pem` as above, then start with `docker compose up -d`. The app listens on http://localhost:10000 on the host (routed publicly via HAProxy).

**Manage the server (SSH + Docker):** Connect to the [RDS bastion host](https://app.gitbook.com/o/-LzDQOVGhTudbKRDGpUA/s/-M4Ul-hSBiM-3KkOynqS/servers/rds-bastion-host-ec2-instance), then run Docker Compose from the Umami project directory. Common commands:

| Command                                                                                                                              | Purpose                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------- |
| See [bastion host docs](https://app.gitbook.com/o/-LzDQOVGhTudbKRDGpUA/s/-M4Ul-hSBiM-3KkOynqS/servers/rds-bastion-host-ec2-instance) | Connect to the bastion host                                |
| `cd /srv/umami-analytics`                                                                                                            | Go to the Umami app directory on the bastion               |
| `docker compose ps`                                                                                                                  | List containers (umami) and their status                   |
| `docker compose logs -f umami`                                                                                                       | Stream Umami app logs                                      |
| `docker compose restart umami`                                                                                                       | Restart the Umami app                                      |
| `docker compose up -d`                                                                                                               | Start (or recreate) services in the background             |
| `docker compose down`                                                                                                                | Stop services (does not affect RDS data)                   |
| `docker compose pull && docker compose up -d`                                                                                        | Pull latest images and restart                             |

Database administration (backups, users, schema) is done against **RDS**, not via Docker volumes on the bastion.

## Deployment (AWS)

Umami runs on a single EC2 bastion instance in **us-east-1**. Persistent data is stored in **Amazon RDS for PostgreSQL**. The bastion runs only the Umami container (`docker-compose.yml`); HTTPS/DNS routing is handled by the shared HAProxy stack (`dts-services-haproxy`) and Route 53.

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
- [Compose file](docker-compose.yml)
