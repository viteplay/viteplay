## Development Setup

You will need pnpm.

After cloning the repo, run:

```
pnpm i
```

To run a playground in the `playground` directory:

```bash
# This will prompt you to select a playground package
pnpm dev
```

To build all public packages:

```bash
pnpm build
```

## Documentation hosting

The VitePress docs are hosted as Cloudflare Workers static assets. To build and package the site locally:

```bash
pnpm docs:build
pnpm docs:prepare-cloudflare
pnpm docs:deploy --dry-run
```

Pull requests build a downloadable website artifact without Cloudflare credentials. Deployments run from `main` using the GitHub `Production` environment, which must be restricted to `main` and contain the `CLOUDFLARE_API_TOKEN` environment secret.

The production custom domain, `viteplay.cycraft.co`, is managed in the Cloudflare dashboard. Keep the deployment token scoped to Individual Workers Editor for `viteplay-docs`; it does not need DNS or zone permissions.

## License

MIT
