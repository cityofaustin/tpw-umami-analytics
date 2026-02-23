# Umami Analytics (ATD)

Privacy-focused, self-hosted pageview and event analytics for City of Austin Transportation Department public-facing sites.

---

## Overview

This repo holds the deployment config (Docker Compose, Caddy) and documentation for ATD’s self-hosted [Umami](https://umami.is) instance for website analytics. The dashboard is available at **https://umami.austinmobility.io**. We use it to collect privacy-friendly pageview and event data from public-facing sites such as:

- [Data & Performance Hub](https://data.mobility.austin.gov) (including the Traffic Cameras page)
- more soon...

All data stays on our AWS infrastructure; no cookies or PII are collected.

## Getting started

**Use the live dashboard:** Open [https://umami.austinmobility.io](https://umami.austinmobility.io) and log in with the credentials in 1Password (**"Umami Analytics Login"**).

**Run Umami locally (optional):** With Docker and Docker Compose installed, clone this repo, add a `.env` from `.env.example` (set `POSTGRES_PASSWORD` and `APP_SECRET`), then run `docker compose up -d`. The app will be at http://localhost:3000 (no Caddy/HTTPS locally).

**Manage the server (SSH + Docker):** To work on the EC2 instance, SSH in with your key, then run Docker Compose from the project directory. Common commands:

| Command                                                 | Purpose                                                         |
| ------------------------------------------------------- | --------------------------------------------------------------- |
| `ssh -i ~/.ssh/<key>.pem ec2-user@<instance-public-ip>` | Connect to the instance                                         |
| `cd umami-analytics`                                    | Go to the app directory (or wherever the repo is cloned)        |
| `docker compose ps`                                     | List containers (umami, umami-db, caddy) and their status       |
| `docker compose logs -f umami`                          | Stream Umami app logs                                           |
| `docker compose logs -f umami-db`                       | Stream PostgreSQL logs                                          |
| `docker compose restart umami`                          | Restart the Umami app only                                      |
| `docker compose up -d`                                  | Start (or recreate) all services in the background              |
| `docker compose down`                                   | Stop all services (add `-v` to remove DB volume; use with care) |
| `docker compose pull && docker compose up -d`           | Pull latest images and restart (e.g. to update Umami)           |

## Deployment (AWS)

Umami runs on a single EC2 instance in **us-east-1**, with Docker Compose (Umami app, PostgreSQL, Caddy for HTTPS). DNS for **umami.austinmobility.io** is in Route 53.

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
