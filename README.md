# Coder in a homelab

This repo is my personal configuration for running
[Coder](https://coder.com/docs) on my homelab with docker-compose.
Coder creates development workspaces from Terraform templates.
Here the workspaces are Proxmox VMs, and the templates live in the
`coder-templates` repo.

Coder and its Postgres database run on the Traefik VM. Coder is not internet-facing.

## Environment Variables

Copy `.env.template` to `.env` and fill it in.

| Variable | Purpose |
| --- | --- |
| `HOMELAB_DOMAIN` | Base domain. Coder is served at `coder.<domain>`, workspace apps at `*.coder.<domain>` |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD` | Postgres. Use a password without URL special characters, it is placed in a connection URL |
| `OIDC_ISSUER_URL`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET` | Authentik sign-in. Leave empty to use only the built-in login |

## Certificates

Traefik requests one certificate for `coder.<domain>` and `*.coder.<domain>`
through the Cloudflare DNS challenge (the `tls.domains` labels on the `coder`
service), so no extra Traefik configuration is needed.

## Sign-in with Authentik

The Coder application is defined in `authentik/terraform` (`oauth2_providers.coder`).

1. In Authentik open the `Provider for Coder` provider and copy the client ID and
   client secret into `.env`. The issuer is
   `https://<authentik host>/application/o/coder/`.
2. Redeploy.

Coder's role and group sync from OIDC claims is a premium feature, so roles are set in Coder itself.
Keep the built-in login enabled until OIDC sign-in works. Create the first
admin at `https://coder.<domain>` (the setup page appears when the database is empty).

## Deployment

The Gitea Actions workflow in `.gitea/workflows/deploy.yml` calls the reusable workflow in the central
`ansible` repository, which updates the VM, pulls this repo, starts the Compose services,
checks health and sends an ntfy message if the run fails.
Configure the same Gitea variables and secrets as the other repos.

## Monitoring

`prom-docker/prometheus.yml` has a `coder` job that scrapes `coder:2112`.
