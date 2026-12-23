# nginx role

Installs nginx from the nginx.org stable repository and manages one TLS site. Set `nginx_version` to a package version prefix to pin it, or use the default `latest`. Supported hosts are Debian and Ubuntu.

Set `nginx_site_domain` and `nginx_site_landing` (a controller-side file path). With the panel enabled, set `nginx_site_panel_password` using Ansible Vault. Set `nginx_site_certbot_email` to receive certificate notices; an empty value registers without email.

By default Certbot is installed in `/opt/certbot` and uses HTTP-01 on port 80. The domain must resolve to the host and port 80 must be publicly reachable. Renewal runs twice daily and reloads nginx after successful renewal. The role removes `/etc/nginx/conf.d/default.conf`; inspect other configuration and listeners before running it.

For an externally managed certificate, set `nginx_site_certificate_mode: existing` and provide `nginx_site_certificate_file` and `nginx_site_certificate_key_file` on the host. The role verifies that both files exist; the external certificate manager must renew them and reload nginx. When switching to an existing certificate, the role removes its Certbot renewal cron entry; make sure the external renewal process is active first. Set `nginx_site_http_enabled: false` to omit the port 80 server when using an existing certificate.

Defaults expose the HTTP and TLS listeners, web and challenge roots, panel path, upstream, external port and credentials file, and the site template. Set `nginx_site_panel_enabled: false` to serve the landing without a panel. Access logs are JSON; nginx error logs use their native format.

The Xray inventory uses a loopback TLS listener. Xray must already own public port 443 and route ordinary TLS to that listener; this role does not configure Xray. Confirm Caddy or another service does not occupy port 80 before deployment.
