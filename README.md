# nutflix.xyz

Landing page for **nutflix.xyz** — a single static `public/index.html` with no
build step, no JS and no dependencies.

The page is short on purpose, about 150 words in three blocks: what Nutflix is,
one card per repository with a link to its code on GitHub, and a dated status
list. Detail belongs in each repository's README, not here.

It is public-safe by design. The only addresses on it are public ones: the
GitHub repositories, the web player at `web.nutflix.xyz`, the two nsite
gateways that serve the published web player, and Sovereign Technology's own
site, `www.sovtech.pro`. It deliberately contains no IPs and no internal
infrastructure details.

## What the page lists

| Repository | Card |
|------------|------|
| `SovereignTechnology/nutflix` (was `nfx`) | The open protocol and the Rust node |
| `SovereignTechnology/nutflix-pear` | The desktop app |
| `SovereignTechnology/nutflix-runtime` | The app, installed from a `pear://` link (pre-alpha) |
| `SovereignTechnology/nutflix-nsite` | The web player, published on Nostr |

This repository is deliberately not listed, and neither is `nutflix-dist`
until its package repositories serve something.

When a repository is added, or one changes state (a first release, the nsite
going live), edit its card, its status pill and its row in the status list, and
set the date in the Status heading (the `<time>` element) to the day the facts
were checked. The page names no version numbers, so a release needs no edit: it
links to each Releases page instead. The protocol documents are not listed: the
Spec link on the `nutflix` card goes to them.

The `nutflix-nsite` card links the web player on two nsite gateways, at
`https://<npub>.<gateway>/` with the key in nutflix-nsite's `publisher.npub`.
List only gateways that nutflix-nsite's `gateways-status.md` marks as working.

## Remotes

| Remote   | URL | Role |
|----------|-----|------|
| `origin` | `ssh://git@sovit.xyz:2222/sovtech/nutflix.xyz.git` | GitLab (private, source of truth) |
| `github` | `git@github.com:SovereignTechnology/nutflix.xyz.git` | GitHub (public, feeds Workers Builds) |
| `nostr` | `nostr://npub1s0vtechh66tx7vrwdud8zfyheu9zca7swwfrzd4qu2a4f93mxs6qvn9adx/git.sovit.xyz/nutflix.xyz` | Nostr (NIP-34, public) |

## Deployment

Served by the Cloudflare Worker **`nutflix-xyz`** (static assets) on the
`Sovereign IT` account, custom domain `nutflix.xyz`. Only `public/` is
deployed — `.git`, `README.md`, `LICENSE` and `wrangler.jsonc` are never
uploaded. (An early deploy shipped the repo root and served `.git` at the site
root; fixed 2026-10-02.)

Manual deploy, from a checkout:

```sh
npx wrangler deploy
```

Autodeploy (once): Cloudflare dashboard → Workers & Pages → **`nutflix-xyz`** →
Settings → **Builds** → Connect → GitHub → `SovereignTechnology/nutflix.xyz`,
production branch `main`, **deploy command `npx wrangler deploy`**, build
command empty. Every push to `main` then deploys.

**Known issue (2026-11-20):** the `Workers Builds: nutflix-xyz` check fails on
pushes to other branches (seen on two pull-request commits), while the build
for `main` succeeds and deploys. The cause is not known: the log is only in the
Cloudflare dashboard (the `wrangler` login has no Workers Builds scope), and
`wrangler deploy --dry-run` passes locally. A red check on a pull request does
not mean the change would fail to deploy; check the `main` build after the
merge.

## Editing

Open `public/index.html` in a browser; that is the whole preview environment.
The favicon is an inline SVG data URI and all styling is a single `<style>`
block, so the site stays a one-file deployable. It loads nothing else: no
scripts, no web fonts and no images.

The colours are the Nutflix app's own (`--nf-color-*` in nutflix-pear's
`packages/ui`). The page is dark by default and follows the reader's
`prefers-color-scheme` to a light variant; check both after a change.

## License

AGPL-3.0 — see [LICENSE](LICENSE).

That is this repository: the page and its files. The footer's "Code: AGPL-3.0-or-later" is a
statement about the four repositories the page lists (nutflix, nutflix-pear, nutflix-runtime and
nutflix-nsite), each of which declares AGPL-3.0-or-later in its own tree. It grants nothing here.
