# x

Landing pages for the CLI tools of dean0x.
The sites are live at https://dean0x.github.io/x/.

| Site | Folder |
|------|--------|
| Mars | `sites/mars` |
| Skim | `sites/skim` |
| Mino | `sites/mino` |
| Silo | `sites/silo` |
| Devflow | `sites/devflow` |
| Autobeat | `sites/autobeat` |

Each site is one static page, built with Vite, React and TypeScript.
The sites share the components and the styles in `packages/shared`.
The content of each site is in its `src/data.ts`.

`sites/illustration-review` is also in the workspace. `pnpm build` builds it, but the deploy workflow does not publish it.

## Usage

This repository uses [pnpm](https://pnpm.io/) workspaces.

```bash
pnpm install          # Install all dependencies
pnpm dev:skim         # Run one site on your machine (also dev:mars, dev:mino, dev:silo, dev:devflow, dev:autobeat)
pnpm build            # Build all sites into sites/<name>/dist
pnpm preview          # Preview the built sites
```

A push to `main` builds all sites and deploys them to GitHub Pages.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
