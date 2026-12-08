# OrangeJuice99: agent notes

Static archive of the ASP version of Orange Juice online from about September 1999 to
November 2000 (renamed from OrangeJuice2k: the edition started in 1999). Follow
`~/Code/OrangeJuice98` (README: statify, verify_build, exclude globs, hardening, deploy) rather
than redesigning. GitHub repo `ChanOJ/OrangeJuice99` (public). `site/` is ~300 MB.
Shared rules of generated-site repositories (committed `site/`, `publish.sh`, checks, raw originals
kept out, never deploy by hand): skill `old-sites-orchestrator`.

## Hard rules

- `private/` is git-ignored and must stay so: it holds the original sources with plaintext SQL and
  admin passwords (`global.asa`, `admin/global.bak`, `admin/index.asp`), the database and private
  photos.
- The project must not depend on the NAS (`/Volumes/archive`): everything needed is in `private/`.

## Where things are

- Build, checks, hosting, deploy: [README.md](README.md). What is rendered and how:
  [docs/data-model.md](docs/data-model.md). Research findings, decisions (cut-off date 2000-11-20,
  people sheets, what is never published): [docs/findings.md](docs/findings.md).
