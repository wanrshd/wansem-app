# n8n dengan Docker

## Keperluan
- Docker + Docker Compose (Docker Desktop untuk Windows/Mac)

## Cara pasang
```bash
cd n8n
cp .env.example .env
# Edit .env — tukar N8N_ENCRYPTION_KEY (jana: openssl rand -hex 32)
docker compose up -d
```

Buka **http://localhost:5678** dan cipta akaun owner.

## Arahan berguna
| Tujuan | Arahan |
|---|---|
| Tengok log | `docker compose logs -f n8n` |
| Stop | `docker compose down` |
| Update versi | `docker compose pull && docker compose up -d` |
| Backup data | `docker run --rm -v n8n_n8n_data:/data -v "$PWD":/backup alpine tar czf /backup/n8n-backup.tgz -C /data .` |

Data (workflow, credentials) disimpan dalam volume Docker `n8n_data`, jadi tak hilang bila container restart/update.
Folder `./files` dipetakan ke `/files` dalam container untuk baca/tulis fail dari workflow.

## Guna dengan domain (server/VPS)
Dalam `.env`:
```
N8N_HOST=n8n.domainanda.com
N8N_PROTOCOL=https
WEBHOOK_URL=https://n8n.domainanda.com/
N8N_SECURE_COOKIE=true
```
Letak reverse proxy (Caddy/Nginx/Traefik) dengan SSL di depan port 5678.
