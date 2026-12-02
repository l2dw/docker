# MinIO Client

MinIO Client (`mc`) sidecar (`sleep infinity`). Default network `minio-client-network`.

```sh
make minio-client-setup
make minio-client-compose-up
docker exec -it minio-client-minio-client-1 mc --help
```

## Image

`docker.io/minio/mc` is no longer available on Docker Hub (anonymous pull denied; upstream repository archived, last release `RELEASE.2025-08-13T08-35-41Z`). This stack uses `docker.io/chainguard/minio-client:latest-dev` **pinned by digest** (`MINIO_CLIENT_IMAGE`): the `-dev` variant is needed because the sidecar runs `sh -c "sleep infinity"` (the plain `latest` image is distroless without a shell). `mc --version` reports `DEVELOPMENT.GOGET` (built from source). The container runs as `nonroot` (uid 65532, `HOME=/home/nonroot`): the config volume is mounted on `/home/nonroot` (`MINIO_CLIENT_CONFIG_VOLUME_DIR`) so `mc` can write `~/.mc` (a volume mounted directly on `/home/nonroot/.mc` would be root-owned and unwritable). Bump the digest deliberately (`docker buildx imagetools inspect docker.io/chainguard/minio-client:latest-dev`), the `latest-dev` tag moves.

Homepage labels present; `MINIO_CLIENT_HOMEPAGE_URL=` empty by default.
