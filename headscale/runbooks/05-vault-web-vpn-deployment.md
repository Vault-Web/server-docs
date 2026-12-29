# Step 5 - Vault Web deployment over the VPN

Use this checklist after [enrolling a client](03-device-onboarding.md).
The [deployment repository](https://github.com/Vault-Web/deploy/blob/main/README.md)
contains the Compose configuration, scripts and recovery procedures. For an existing
installation, use the guides in the same checkout as the deployed stack.
The links below point to the current version.

## Check the network plan

Replace the example domains and tailnet address with your own values.

| Host | Who needs access | Expected destination |
| --- | --- | --- |
| `vpn.example.com` | Clients joining the tailnet | Public Caddy endpoint for Headscale |
| `vault.example.com` | Enrolled clients | Vault Web frontend through Caddy at `100.64.0.10` |
| `passwords.example.com` | Enrolled clients | Vaultwarden through Caddy at `100.64.0.10` |

Keep both application names out of public DNS. Check access from outside the
tailnet as well. A missing DNS record alone does not restrict traffic.

## Start the stack

1. Check the [prerequisites](https://github.com/Vault-Web/deploy/blob/main/README.md#prerequisites).
   Review existing firewall and Docker rules before starting services. Preserve
   remote administration access and any rules for other applications.
2. Follow [Deploy Stack](https://github.com/Vault-Web/deploy/blob/main/README.md#1-deploy-stack)
   through configuration of `/opt/deploy/.env`. For an existing installation,
   check the [port migration guide](https://github.com/Vault-Web/deploy/blob/main/docs/admin-port-migration.md)
   and the database migration notes before upgrading.
3. At the start step, use the wrapper below. It checks port bindings before
   starting Compose. If the check fails, correct the configuration and retry.

```bash
cd /opt/deploy && bash scripts/deploy-up.sh && docker compose -f docker-compose.deploy.yml ps
```

Wait for the services in the [verification checklist](https://github.com/Vault-Web/deploy/blob/main/README.md#5-verification-checklist)
to become healthy before pointing Caddy at them.

## Connect the two stacks

1. Configure [Caddy routing](https://github.com/Vault-Web/deploy/blob/main/README.md#2-headscale-caddy-routing)
   for both applications. After recreating Caddy, check that `headscale-caddy`
   has rejoined `deploy_default`. A missing network attachment can cause
   `no such host` errors even when the frontend is healthy.
2. Configure [split DNS](https://github.com/Vault-Web/deploy/blob/main/README.md#3-split-dns-central-production-path).
   Check that the enrolled client accepts the Headscale DNS settings.
3. Check the [firewall requirements](https://github.com/Vault-Web/deploy/blob/main/README.md#4-firewall-hardening)
   against the host's existing policy. Avoid resetting a live firewall or
   flushing shared chains.

## Verify from both sides

On an enrolled client, check the resolver and the HTTPS endpoints. Both
application names should resolve to the server's tailnet address. Expect
HTTP 200 and a valid certificate for each name.

```bash
tailscale status
dig +short vault.example.com
dig +short passwords.example.com
curl --fail --silent --show-error --output /dev/null --write-out '%{http_code}\n' https://vault.example.com/
curl --fail --silent --show-error --output /dev/null --write-out '%{http_code}\n' https://passwords.example.com/alive
```

In the portal's browser console, check that `window.isSecureContext` and
`!!globalThis.crypto?.subtle` both return `true`.

From outside the VPN, confirm that neither application is reachable, including
through the public proxy address with its application hostname. Check that
neither name has a public A or AAAA record. Verify the database and optional
admin ports are unreachable from other machines. If a check fails, resolve
the routing or access policy before onboarding users.

## Assign Cloud storage

Use [Cloud Page user root mapping](https://github.com/Vault-Web/deploy/blob/main/README.md#8-cloud-page-user-root-folder-mapping)
for each new account. With `CLOUD_HOST_ROOT=/data/vault-users`, the host path
`/data/vault-users/alice` appears as `/host-cloud/alice` inside Cloud Page.
The Cloud database stores the container path. Stop if a mapping already
exists or the assignment affects anything other than one intended row.

## Back up and recover data

Follow the [backup and recovery guide](https://github.com/Vault-Web/deploy/blob/main/docs/backups.md)
for filesystem requirements, rollout, verification and PostgreSQL restore
rehearsals. Check [Vaultwarden backups](https://github.com/Vault-Web/deploy/blob/main/README.md#vaultwarden-backups)
separately. Inventory other volumes, including uploads and Habits.

Before a [manual file restore](https://github.com/Vault-Web/deploy/blob/main/README.md#restore-procedure-manual),
stop writers, preserve the current files and verify the selected snapshot in
a separate directory. Current snapshots keep user files under `data/`.
Legacy snapshots can have a flat layout. Confirm the layout before selecting
the source directory.

## Update an existing installation

Read the [rollout and rollback notes](https://github.com/Vault-Web/deploy/blob/main/README.md#9-daily-operations)
first. Once the installation is ready for a routine update, use the revisions
pinned by the deployment repository.

```bash
cd /opt/deploy && bash scripts/deploy-pull.sh
```

Repeat the client and off-VPN checks after the update. For optional file
synchronization, continue with [Syncthing Step S1](../../syncthing/runbooks/01-vault-users-syncthing.md).
