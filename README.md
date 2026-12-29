# Comics Stack

Self-hosted manga and comics Docker Swarm stack pinned to the `muspelheim` node.

## Services

| Service | Port | Hostname | Image | Purpose |
|---|---|---|---|---|
| `komga` | 25600 | `https://komga.${DOMAIN_NAME}` | `gotson/komga:latest` | Comics/manga reader and OPDS server (Authentik OIDC) |
| `suwayomi` | 4567 | `https://manga.${DOMAIN_NAME}` | `ghcr.io/suwayomi/suwayomi-server:stable` | Manga downloader saving CBZ chapters (HTTP Basic Auth) |
| `komf` | 8085 | `https://komf.${DOMAIN_NAME}` | `sndxr/komf:latest` | Metadata and cover fetcher via Komga SSE (Authentik forward-auth) |

Pipeline:

```text
Suwayomi (DOWNLOAD_AS_CBZ=true) -> /mnt/storage/comics/library -> Komga <- SSE/API - Komf
```

## Prerequisites

- External `aether-net` Swarm overlay network and `muspelheim` worker node provisioned via `yggdrasil-os`.
- Authentik (`id.${DOMAIN_NAME}`) for Komga native OIDC and Komf `authentik@docker` forward-auth.
- Poseidon fleet (`http://poseidon_flaresolverr:8191` over `aether-net`) for Cloudflare challenge solving.

## Deploy

Pushes to `main` deploy automatically via `.github/workflows/deploy.yml` on the Gaia self-hosted runner. Manual deploy from the manager node:

```bash
curl -fsSL https://raw.githubusercontent.com/yggdrasil-lab/yggdrasil-os/main/deploy/deploy.sh -o /tmp/deploy.sh
chmod +x /tmp/deploy.sh
/tmp/deploy.sh "comics" docker-compose.yml
```

## Documentation

- Vault doc: `Areas/90-Infrastructure/Comics/Comics Stack.md`
- Effort: `Efforts/Manga Acquisition Pipeline/_Manga Acquisition Pipeline.md`
