# Changelog

All notable changes to EDData Docker will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security
- Hardened `dokploy-template/blueprints/eddata/docker-compose.yml`: switched all services from `ports:` to `expose:`, added container memory limits, wired inter-service env vars (`EDDATA_DOMAIN`, `EDDATA_ALLOWED_ORIGINS`, `EDDATA_ADMIN_TOKEN`, `EDDATA_COLLECTOR_HOST`), and standardized healthchecks to `127.0.0.1` + `/api/health` / `/health` with error/timeout guards and `start_period: 60s`.
- Added `SECURITY.md` and `.github/dependabot.yml` (docker-compose, github-actions).
- Switched `eddata-collector`, `eddata-api`, `eddata-auth`, and `eddata-www` in `docker-compose.yml` from `ports:` (host-published ephemeral ports) to `expose:` so all services are reachable exclusively through Traefik on the internal Docker network.

### Added
- Passed optional `EDDATA_API_KEYS` and `EDDATA_API_PARTNER_RATE_LIMIT` environment variables in `docker-compose.yml` for partner `X-EDData-Key` authentication.
- Added optional Cloudflare R2 environment variables (`R2_ACCOUNT_ID`, `R2_ENDPOINT`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_DOWNLOADS_BUCKET`, `R2_BACKUPS_BUCKET`, `R2_DAILY_BACKUP`) to `eddata-collector` in `docker-compose.yml`.
- Added `eddata-discord` service (`ghcr.io/eddataapi/eddata-discord:latest`, 256 MB memory limit, `expose: ["3004"]`) with persistent `eddata-discord-data` volume.

---

## Release Notes

Releases are automatically generated from commit messages using [Conventional Commits](https://www.conventionalcommits.org/).

### Commit Format

Use the following format for your commits to automatically categorize changes:

```
feat(scope): description        → Added feature
fix(scope): description         → Bug fix
docs(scope): description        → Documentation
style(scope): description       → Code style changes
refactor(scope): description    → Code refactoring
perf(scope): description        → Performance improvement
chore(scope): description       → Maintenance tasks
ci(scope): description          → CI/CD changes
```

### Examples

```
feat(docker): add health checks for all services
fix(compose): correct volume mount paths
docs(readme): update deployment instructions
chore(deps): update base image versions
```

Breaking changes must be indicated with `BREAKING CHANGE:` in the commit body.
