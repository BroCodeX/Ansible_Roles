# n8n

Deploys n8n, PostgreSQL and external Code-node task runners with Docker Compose. The application listens on host loopback only; select the host reverse proxy with `n8n_proxy: nginx` (default) or `caddy`. Use a dedicated hostname: n8n warns that subpaths behind a reverse proxy can cause navigation problems.

Install Docker Engine, the Compose plugin and the `community.docker` collection on the target/controller as appropriate. The proxy roles install their own packages. Point the hostname at the target and allow ports 80 and 443 for public certificate issuance. The default nginx configuration manages its complete vhost file; set `n8n_nginx_vhosts` or `n8n_caddy_sites` to include any other sites that the corresponding role must manage.

Example inventory variables (store secrets in Ansible Vault):

```yaml
n8n_domain: automation.example.com
n8n_proxy: caddy
n8n_postgres_password: "{{ vault_n8n_postgres_password }}"
n8n_encryption_key: "{{ vault_n8n_encryption_key }}"
n8n_runner_auth_token: "{{ vault_n8n_runner_auth_token }}"
```

Set distinct, randomly generated single-line secrets: at least 16 characters for PostgreSQL and 32 each for the encryption key and runner token. Keep the encryption key stable and back it up securely; without it encrypted credentials cannot be recovered. Back up PostgreSQL consistently and the `n8n-data` volume. Changing `n8n_postgres_password` after database initialization does not rotate the PostgreSQL account password; rotate it in PostgreSQL first using a coordinated procedure. The role writes credentials to `{{ n8n_project_dir }}/.env`, owned by root with mode `0600`; Docker Compose substitutes only the required credentials into each service. Container environment variables remain visible to Docker administrators. Avoid setting the same credential names in the environment running Compose: those values take precedence over `.env`.

After reviewing your inventory and proxy settings, set `INVENTORY` to its path and `TARGET` to the host name, then run:

```bash
ansible-playbook -i "$INVENTORY" playbooks/n8n.yml --limit "$TARGET"
```

The playbook starts or updates containers and may change proxy configuration and certificates. A first successful deployment requires reachable image registries. Restore the database and volume backups and reapply the previous configuration to roll back; do not remove volumes during an upgrade.

Role defaults expose image versions, resource limits, paths, database settings, URLs, and proxy site lists. n8n and its task runner default to `3.7.6`; PostgreSQL defaults to `17.7`. The Assistant sandbox version is pinned as `n8n_sandbox_version: "1.18.1"` for an independently deployed sandbox. The role does not deploy that sandbox: the official Compose Docker-in-Docker sandbox is for testing, not production. Assistant is disabled by default. To use it, deploy an appropriately isolated production sandbox separately and set `n8n_sandbox_enabled: true`, `n8n_sandbox_service_url` and Vault-backed `n8n_sandbox_service_api_key`. `n8n_sandbox_version` does not control that external deployment.

See [n8n reverse proxy configuration](https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/configuration-examples/configure-webhook-urls-with-reverse-proxy), [task runners](https://docs.n8n.io/deploy/host-n8n/configure-n8n/set-up-task-runners), and [Assistant sandbox setup](https://docs.n8n.io/deploy/host-n8n/configure-n8n/set-up-n8n-assistant).
