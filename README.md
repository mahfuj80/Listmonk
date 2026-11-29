# Branded Self-Hosted Newsletter Platform (Listmonk)

A production-style, self-hosted deployment of [Listmonk](https://listmonk.app) v7, the open-source newsletter and mailing-list manager, running on **Docker Compose + PostgreSQL** with a **fully custom brand**. All branding sits in a separate template layer, so Listmonk's source code is never modified and upgrades stay manageable.

![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_17-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Listmonk](https://img.shields.io/badge/Listmonk-v7-0055d4?style=flat-square)

---

## What this project does

- **Containerised deployment:** Listmonk and PostgreSQL 17 in Docker Compose, with health checks, persistent volumes and automatic install / upgrade on start
- **Three-layer branding without forking:**
  1. **Settings:** brand name, logo, favicon and sender name in the admin UI
  2. **Custom CSS / JS:** admin sidebar logo, brand colors (light and dark theme), tab title
  3. **Template overrides:** public pages and system emails served from `./static` through Listmonk's `--static-dir`
- **White-labelled templates:** "Powered by" footers removed from public pages and emails; the logo, favicon and brand color are swappable in one place
- **Upgrade-safe:** the image tag is pinned to the version the templates were copied from, with a documented upgrade path

## Tech stack

Docker · Docker Compose · PostgreSQL 17 · Listmonk v7 (Go) · HTML / CSS email and page templates

---

## Quick start

```bash
git clone https://github.com/mahfuj80/Listmonk.git
cd Listmonk
docker compose up -d
```

Then open `http://localhost:9000` and create the admin account.

Follow **[BRANDING.md](BRANDING.md)** to apply your own logo, colors and sender details (template files first, then Settings, then Appearance).

## Project structure

```
docker-compose.yml          Listmonk + PostgreSQL services, pinned image versions
BRANDING.md                 Step-by-step branding and upgrade guide
static/
  public/templates/         Public pages: subscription form, manage subscription, archive, login
  public/static/            Public CSS, logo, favicon
  email-templates/          System emails and the default campaign template
uploads/                    Media uploads (mounted volume)
```

---

## Production checklist

- Change the default database password in `docker-compose.yml` (or use the `*_FILE` Docker-secrets variables)
- Set `LISTMONK_ADMIN_USER` / `LISTMONK_ADMIN_PASSWORD` from environment variables, not in the file
- Put Listmonk behind a reverse proxy with TLS (e.g. Caddy or Nginx) and set the **Root URL** to your HTTPS domain
- PostgreSQL is only bound to `127.0.0.1`; keep it that way
- Back up the database before any upgrade (see BRANDING.md)

## License

Listmonk is licensed under [AGPL-3.0](https://github.com/knadh/listmonk/blob/master/LICENSE). The files in `./static` are modified copies of Listmonk's templates and fall under the same license.

## Author

**Mahfujur Rahman**, Senior Full Stack Developer & Software Architect
[LinkedIn](https://www.linkedin.com/in/mahfuj80/) · [GitHub](https://github.com/mahfuj80)
