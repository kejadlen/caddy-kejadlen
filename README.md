# caddy-kejadlen

A [Caddy](https://caddyserver.com) image with the
[caddy-tailscale](https://github.com/tailscale/caddy-tailscale),
[caddy-ratelimit](https://github.com/mholt/caddy-ratelimit), and
[dnsimple](https://github.com/caddy-dns/dnsimple) plugins, published to
`ghcr.io/kejadlen/caddy-kejadlen`.

## Tags

- `<caddy>-<yyyy.mm.dd>`, like `2.11.4-2026.09.14`, is a specific build.
- `<caddy>`, like `2.11.4`, is the newest build for that Caddy version.
- `latest` is the newest build of the latest Caddy release.

## Release

The release workflow runs daily at 13:37 UTC with the latest versions. A
scheduled run releases only when one of those versions differs from the newest
release of the same Caddy version.

To release by hand, even when nothing changed, run the release workflow from
the Actions tab, or from the terminal:

```sh
just release [caddy] [tailscale] [ratelimit] [dnsimple]
```

Blank versions default to the latest. A plugin version can be a tag, a commit
hash, or a branch. The run summary and image labels record the plugin versions
that went into the build.

A successful run also cuts a GitHub release tagged `v<caddy>-<yyyy.mm.dd>`,
like `v2.11.4-2026.09.14`, with the same versions and the image tags it
pushed.
