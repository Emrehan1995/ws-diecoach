# Auto-deploy on push (paulomat.com)

Every push to `main` runs `.github/workflows/deploy.yml`: GitHub builds the Tailwind CSS,
collects the site files (no `node_modules`, docs or backups) and rsyncs them to
`/var/www/paulomat.com/public`, the folder the `paulomat-web` nginx container serves. Files removed from the repo are removed from the server too. No container restart
is needed; Caddy serves the new files immediately.

## One-time setup

### On the server (as root)

Uses the same `deploy` user as louisefirtin.com (create it with `adduser --disabled-password deploy`
if it doesn't exist yet). Replace `SITE_DIR` with the folder Caddy serves for paulomat.com.

```bash
SITE_DIR=/var/www/paulomat.com/public   # served by the paulomat-web nginx container
chown -R deploy:deploy "$SITE_DIR"

ssh-keygen -t ed25519 -N "" -C "github-actions-ws-diecoach" -f /root/diecoach-deploy-key
install -d -m 700 -o deploy -g deploy /home/deploy/.ssh
# rrsync ships with rsync (Ubuntu: /usr/bin/rrsync); it locks the key to rsync into SITE_DIR only.
echo "command=\"/usr/bin/rrsync -wo $SITE_DIR\",restrict $(cat /root/diecoach-deploy-key.pub)" \
  >> /home/deploy/.ssh/authorized_keys
chown deploy:deploy /home/deploy/.ssh/authorized_keys && chmod 600 /home/deploy/.ssh/authorized_keys

ssh-keyscan -t ed25519 <server-ip>
```

On the Helsinki server Caddy proxies paulomat.com to the `paulomat-web` nginx container, which
serves `/var/www/paulomat.com/public` from the host, so new files are live as soon as they land.

### In GitHub (repo Settings > Secrets and variables > Actions)

| Secret | Value |
| --- | --- |
| `DEPLOY_HOST` | server IP |
| `DEPLOY_SSH_KEY` | contents of `/root/diecoach-deploy-key` (then delete that file from the server) |
| `DEPLOY_KNOWN_HOSTS` | output of the `ssh-keyscan` line above |

## Adding another static site later (e.g. firnit.com)

Copy `.github/workflows/deploy.yml` and this README into the new repo, make a new key locked
with `rrsync` to the new site's folder, and point the domain at that folder in the Caddyfile (`file_server`) or a small nginx container.
