# aibot-vps

```bash
cd dotfiles/aibot-vps

mkdir -p data/codex workspace secrets
touch ssh/known_hosts
ssh-keygen -t ed25519 -N "" -C claude-vps -f secrets/worker_server_ed25519
ssh-keygen -t ed25519 -N "" -C "claude-vps -> worker-pc" -f secrets/worker_pc_ed25519
ssh-copy-id -i secrets/worker_server_ed25519.pub -p <port> teadove@<home-endpoint>
 printf '%s' '<worker-server-sudo-password>' > secrets/worker_server_sudo_pass
 printf '%s' '<github-token>' > secrets/github_token
 printf '%s' '<openai-api-key>' > secrets/openai_api_key
 printf '%s' '<telegram-bot-token>' > secrets/telegram_bot_token
 printf '%s' '<yandex-disk-token>' > secrets/yandex_disk_token
 printf '%s' '<grafana-viewer-token>' > secrets/grafana_viewer_token
chmod 600 secrets/*

cp ssh/config.example ssh/config
ssh-keyscan -p <port> <home-endpoint> > ssh/known_hosts
ssh-keyscan -p <worker-port> <home-endpoint> >> ssh/known_hosts
chown -R 1000:1000 data workspace secrets ssh/known_hosts

docker compose run --rm agent codex login --device-auth # Login once
docker compose up -d
```

## Optional Torrentor reverse proxy

Use the existing VPS HTTPS listener and keep the `/torrentor/` path on both hosts.
Set `VPS_PROXY_HOST` to the listener hostname and `TORRENTOR_UPSTREAM_HOST` to the
worker's public Torrentor hostname. Supply bare DNS names. The VPS must be able to
reach the worker over HTTPS, and the worker certificate must cover its hostname.

On the VPS host, compare `nginx.conf` with `/etc/nginx/nginx.conf`. Apply the
Torrentor changes to the active file and keep any host-specific settings. Create
the upstream mapping outside the repository:

```bash
sudo install -d -m 755 /etc/nginx/torrentor-upstreams.d
printf '%s %s;\n' "$VPS_PROXY_HOST" "$TORRENTOR_UPSTREAM_HOST" |
  sudo tee /etc/nginx/torrentor-upstreams.d/torrentor.conf >/dev/null
sudo nginx -t && sudo systemctl reload nginx
```

Open `/torrentor/` on the existing VPS HTTPS listener and sign in. Use the same
route for Watch and Download. To disable the route, rename the mapping to
`torrentor.conf.disabled` and reload after a successful `nginx -t`.
