# opengym

Our images of [openGym](https://github.com/DuarteSantos8/openGym). Upstream lives in `src/`, a git
submodule pinned to a release tag and built unchanged.

| File | Role |
|---|---|
| `compose.yml` | Deploy: images only, no `build:`. Copy it with a `.env` to any host. |
| `build.yml` | Build override: how each image is built from `src/`. |
| `env.example` | The settings `compose.yml` uses. Copy to `.env`. |

## Build and publish

```bash
git -C src describe --tags        # must match the image tags in compose.yml
docker compose -f compose.yml -f build.yml build
docker compose -f compose.yml -f build.yml push
```

## Deploy

```bash
cp env.example .env               # then edit RP_ID / ORIGIN
docker compose up -d
```
