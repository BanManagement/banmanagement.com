# banmanagement.com — Agent Notes

Documentation/marketing site for BanManager. Next.js 14 (pages), MDX content,
Tailwind. Package `bm-docs`, deployed via Heroku postbuild.

## Package manager: npm

`package-lock.json` exists — use `npm ci`. Node engines `>=18`.

## Commands

```bash
npm ci
npm run build          # generates navigation (scripts/generate-navigation.mjs) then next build
npm run test           # lint + build
npm run lint           # eslint --fix  ⚠ rewrites files in place — always review the diff after running
```

⚠ `npm run lint` and `npm run test` can **modify source files** (`--fix`). Never
run them as a read-only check; check `git status` afterwards.

## Content layout

- Docs content: `content/docs/**/*.mdx` (e.g. WebUI deployment guide at
  `content/docs/webui/deployment.mdx`).
- Navigation is generated — after adding/moving MDX files, run
  `npm run generate-nav` (the build also does it) so the sidebar picks them up.
- OG images: `npm run generate-og` (satori + sharp).

There is no unit-test suite; validation = lint + a clean production build.

## Commits and PR titles

Conventional-commit style, lowercase after the colon, with scopes where
natural — e.g. `chore(deps): update dependency globals to v17.15.1`. PR
titles use the same style (not sentence case); a single-commit PR keeps
its commit's title. Commit messages reference the PR or issue number in
parentheses when one exists (`(#541)`).
