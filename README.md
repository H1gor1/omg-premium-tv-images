# omg-premium-tv-images

Imagens ARM64 não oficiais do [OMG Premium TV](https://github.com/mccoy88f/OMG-Premium-TV) (MIT, de mccoy88f), compiladas sem alterações a partir do commit em `UPSTREAM_COMMIT`:

- `ghcr.io/h1gor1/omg-premium-tv:<commit>`
- `ghcr.io/h1gor1/omg-warp:<commit>`

`quadlet/` traz as unidades para Podman rootless (`~/.config/containers/systemd/`).
Elas esperam os segredos `omg-db-password`, `omg-database-url` e `omg-admin-password` (`podman secret create`).

## Atualizar

1. Troque o hash em `UPSTREAM_COMMIT` e faça push; o Actions publica as imagens.
2. Troque a tag em `omg-addon.container` e `omg-warp.container`, no servidor e aqui.
3. `systemctl --user daemon-reload && systemctl --user restart omg-warp omg-addon`

Para voltar atrás, use a tag anterior. Faça antes um backup do banco, pois uma versão nova pode migrá-lo.
