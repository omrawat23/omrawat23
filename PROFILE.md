# Profile README

`README.md` and everything in `profile/generated/` are built from [`profile.config.json`](./profile.config.json) by `scripts/build-profile.mjs`. Edit the config, not the README.

- `github.featuredRepos`: the two big project cards (banner images live in `profile/banners/`)
- `github.moreRepos`: the repository table
- `profile`: name, intro, "now" status, links

```bash
npm run check
npm run build
```

`.github/workflows/main.yml` rebuilds daily and on config changes, refreshing stars, dates and counts from the GitHub API.

Generator adapted from [ripgrim/ripgrim](https://github.com/ripgrim/ripgrim) (MIT, see `LICENSE-sodium-generator`). Commit Mono font under its MIT license in `fonts/`.
