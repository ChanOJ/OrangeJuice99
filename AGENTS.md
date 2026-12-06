# OrangeJuice99: agent notes

Static archive of the ASP version of Orange Juice online from about September 1999 to
November 2000 (renamed from OrangeJuice2k: the edition started in 1999). Follow
`~/Code/OrangeJuice98` (README: statify, verify_build, exclude globs, hardening, deploy) rather
than redesigning. GitHub repo `ChanOJ/OrangeJuice99` (public). `site/` (~300 MB) is
generated on the Mac and **committed**. Process: rebuild locally (`scripts/publish.sh`: build +
checks, no deploy), commit `site/` in the same PR as the script change, merge = CI deploys
(`.github/workflows/deploy.yml`). Never deploy by hand, never `git add -A`; a leak in git history
is permanent, so `verify_build.py` and `check_excludes.py` must pass before any commit of `site/`.

## Hard rules

- `private/` is git-ignored and must stay so: it holds the original sources with plaintext SQL and
  admin passwords (`global.asa`, `admin/global.bak`, `admin/index.asp`), the database (member
  e-mails, plaintext passwords, IPs, logins) and private photos. Never copy its content into the
  repo, a commit, a PR or a published page, except rendered public data.
- The project must not depend on the NAS (`/Volumes/archive`): everything needed is in `private/`.
- Never run the ASP. Everything published is static HTML.

## Where things are

- Build, checks, hosting, deploy: [README.md](README.md). What is rendered and how:
  [docs/data-model.md](docs/data-model.md). Research findings, decisions (cut-off date 2000-11-20,
  people sheets, what is never published): [docs/findings.md](docs/findings.md).
- Secrets from the original (SA and admin passwords, DSNs) are considered compromised: never
  reproduce them.
