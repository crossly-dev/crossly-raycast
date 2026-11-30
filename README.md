# Crossly for Raycast (source)

[![CI](https://github.com/crossly-dev/crossly-raycast/actions/workflows/ci.yml/badge.svg)](https://github.com/crossly-dev/crossly-raycast/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Source repository of the [Crossly](https://crossly.net) extension for [Raycast](https://raycast.com). The extension
itself lives in [`extension/`](extension); that folder is exactly what ships to the Raycast Store
(`raycast/extensions` → `extensions/crossly/`), and [`extension/README.md`](extension/README.md) is its Store page.

```
extension/               the Raycast extension (published as extensions/crossly)
scripts/mock-server.mjs  dependency-free demo API for screenshots and offline testing (not published)
LICENSE                  MIT (the Store copy is covered by raycast/extensions' own license)
```

## Development

```bash
cd extension
npm install
npm run dev      # ray develop: loads the extension into Raycast with hot reload
npm run build    # ray build
npm run lint     # ray lint: ESLint, Prettier, manifest and icon checks
```

Requires Node 22.22 or newer and Raycast.

### Demo data (no Crossly account needed)

`scripts/mock-server.mjs` (plain Node, no dependencies) answers every endpoint the extension calls with made-up demo
data in the real response shapes. Use it for screenshots or to try the commands offline:

```bash
node scripts/mock-server.mjs     # http://localhost:4599
```

Then set the extension's **Crossly URL** preference to `http://localhost:4599` and the token to any value starting
with `crossly_pat_` (`crossly_pat_invalid` returns 401, to see the invalid-token screens). Writes (delist, crosspost,
offer replies) change the demo data in memory until the server restarts. Plain `http://` is accepted only for
loopback addresses (`localhost`, `127.0.0.1`, `::1`); any other Crossly URL must be `https://`.

## Publishing

From `extension/`: `npm run publish` (`ray publish`) opens or updates the Store pull request. Without a TTY (CI,
Windows shells) set `GITHUB_ACCESS_TOKEN` first.

## Links

- [Create a free Crossly account](https://crossly.net/register)
- [API quickstart](https://crossly.net/docs/api-quickstart)
- [All Crossly developer tools](https://github.com/crossly-dev)

## License

[MIT](LICENSE)
