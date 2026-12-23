# nginx role

Installs nginx from nginx.org's stable Debian or Ubuntu repository and manages any number of virtual hosts. Set `nginx_version` to a package version prefix or leave it as `latest`. `nginx_vhosts: []` installs the package without managing sites or starting the service.

Each vhost has a unique `name` (used in configuration, certificate and log filenames), a `domain` and optional `listen`, `root`, `index_src`, `locations` and `tls`. A location can proxy, return a response, serve files with `try_files`, or add explicit nginx directives. Inputs such as `server_directives` and `directives` are trusted nginx configuration; do not populate them from untrusted sources. Authentication passwords should be stored in Ansible Vault.

```yaml
nginx_vhosts:
  - name: travel
    domain: travel.example.com
    root: /var/www/travel
    index_src: /controller/files/travel.html
    tls:
      mode: certbot
  - name: application
    domain: app.example.com
    tls:
      mode: existing
      certificate: /etc/ssl/app/fullchain.pem
      key: /etc/ssl/app/key.pem
    locations:
      - path: /
        proxy_pass: http://127.0.0.1:8080
        external_port: 443
        basic_auth:
          user: operator
          password: "{{ vault_application_password }}"
  - name: internal
    domain: internal.example.com
    listen: 127.0.0.1:8081
    root: /var/www/internal
    locations:
      - path: /health
        modifier: "="
        return: "200 healthy"
```

TLS mode defaults to `none`. `certbot` installs Certbot in `/opt/certbot`, serves HTTP-01 challenges using `nginx_acme_webroot`, obtains one certificate for the vhost's `domain`, and schedules renewal with an nginx reload. DNS and publicly reachable port 80 are required. Set `nginx_certbot_email` for expiry notices. `existing` uses the supplied host paths; the external manager must renew the certificate and reload nginx. The role removes its renewal cron entry when no vhosts use Certbot; ensure any replacement renewal process is active first.

TLS `listen` defaults to `443`; plain HTTP defaults to `80`. Certbot vhosts also have an HTTP listener (`http_listen`, default `80`) that redirects to HTTPS by default; set `http_redirect: false` to return 404 outside the challenge path. Existing-certificate vhosts get an HTTP listener only when `http_listen` is specified. Listener conflicts must be resolved by the operator.

A location supports `path`, optional nginx `modifier` (for example `=` or `^~`), `proxy_pass`, `return`, `try_files`, `directives`, `log_name`, and `basic_auth` (`user`, `password`, optional `realm` and `name`). Authentication filenames use the vhost name and a readable location name derived from the path; set `basic_auth.name` to override it when names collide. For proxy locations, `external_port` defaults to 80 for HTTP and 443 for TLS and `proxy_read_timeout` to `300s`. Proxy paths are preserved when `proxy_pass` has no trailing URI. Add a location for redirects when a trailing slash is required.

The role writes `managed-vhosts.conf`, removes the package's `default.conf`, and runs `nginx -t` before reload or package-triggered restart; it restores the prior managed and default files if validation fails. Other existing nginx configuration is not removed. Access logs use JSON, while nginx error logs use their native format. Review the rendered configuration and existing listeners before deployment.
