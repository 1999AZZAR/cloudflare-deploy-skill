# Cloudflare Setup

Use this reference only when the current environment is not yet ready for Cloudflare work.

## Minimum requirements

- Terminal command execution is available.
- The user has access to the correct Cloudflare account.
- `npx` is available so `wrangler` can be run as `npx wrangler`.

## Verify Wrangler

```bash
npx wrangler --version
```

If this fails, install or restore the Node.js toolchain before continuing.

## Verify authentication

```bash
npx wrangler whoami
```

If interactive login is allowed:

```bash
npx wrangler login
npx wrangler whoami
```

For CI or headless environments:
- set `CLOUDFLARE_API_TOKEN`
- provide any required account or zone identifiers through the host environment or project config

## Common deploy commands

Workers:

```bash
npx wrangler deploy
```

Pages:

```bash
npx wrangler pages deploy <directory>
```

## Network restrictions

Some hosts block outbound network calls. If Wrangler fails with connectivity or DNS errors, rerun the command with that host's elevated or unrestricted network mode when available.
