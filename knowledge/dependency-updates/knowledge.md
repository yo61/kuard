# Dependency updates — knowledge (facts & patterns)

Scope: reviewing and merging the bot PRs that keep kuard's pins current.

## Who opens what

`renovate.json5` is the source of truth for the split; read it rather than a copy here. In
short, Dependabot owns npm and action SHAs, and Renovate owns everything else. That shapes the
conflicts: npm PRs can only collide on `client/package-lock.json`, and Renovate PRs collide on
`go.mod`/`go.sum` and `Dockerfile.ci`.

Renovate runs only on the cron in `yo61/infrastructure`'s workflow, not on this repo's events.
A Renovate PR left conflicting by a merge stays conflicting until that cron next fires. See
`../../decisions/2026-10-12-combine-conflicting-renovate-prs.md` for what to do instead of
waiting.

## Security PRs overlap

`vulnerabilityAlerts` makes Renovate open one PR **per vulnerable module**. Each also pulls
whatever its target version requires, so the PRs overlap. On 2026-10-12:

| PR | Named module | Also moved |
|---|---|---|
| #43 | x/crypto 0.56 | text 0.41, go 1.26 |
| #44 | x/mod 0.40 | crypto 0.55, net 0.58, text 0.41, tools 0.49 |
| #45 | x/net 0.60 | crypto 0.57, mod 0.41, sync 0.23, sys 0.48, text 0.42, tools 0.49, go 1.26 |
| #46 | x/text 0.41 | — |

#45 was a superset of the others. Merging it first left nothing for #43, #44 or #46 to do, so
they were closed. Before closing a PR as superseded, check main's `go.mod` meets every
version in that PR's diff, not just the module named in its title.

## Closing bot PRs in a squash-only repo

The repo allows squash merges only. A bot PR's commits never reach main, so GitHub never marks
it merged when its change lands some other way. Close superseded PRs explicitly with a comment
naming what superseded them. A PR that redoes bot PRs puts `Closes #N` in its body so they
close on merge.

## `gh` targets upstream unless told otherwise

This clone has both `origin` (yo61/kuard) and `upstream` (kubernetes-up-and-running/kuard).
`gh` resolved its default to upstream, so `gh pr list` silently listed upstream's PRs. This is
set per clone with `gh repo set-default yo61/kuard` (stored in `.git/config`), so a fresh clone
needs it again. Until then, pass `-R yo61/kuard`.

## Verifying a Go bump

- `pkg/sitedata/bindata.go` is generated and gitignored, so run `go generate ./cmd/...
  ./pkg/...` (after `go install` of the go-bindata version pinned in `ci.yaml`) before
  `go vet` or `go test` compiles.
- `pkg/dnsapi` is the only consumer of `github.com/miekg/dns`, and it has **no tests**, so a
  green `go test ./...` says nothing about a dns bump. Run the binary instead:

  ```bash
  go build -o "$TMPDIR/kuard" ./cmd/kuard
  "$TMPDIR/kuard" --address=127.0.0.1:18080 &
  curl -s -X POST -H 'Content-Type: application/json' \
    -d '{"type":"A","name":"example.com"}' http://127.0.0.1:18080/dns/api
  ```

  A good response has `status: NOERROR` and an ANSWER section.
- CI's `go tests` job reads the Go version from `go.mod` (`go-version-file`), so the `go`
  directive and `Dockerfile.ci`'s `golang:` tag must move together. Renovate's `go` group
  does not keep them together: #78 (2026-10-26) moved the directive to 1.27.3 alone, and #97
  (2026-11-11) moved the image to 1.27.4 alone, so main built on 1.27.4 and tested on 1.27.3
  until #108. `.pins-agree.toml`'s `go` group now fails a PR that leaves them apart.

## Digest-only updates skip the release-age gate

A Docker digest update evidently carries no release timestamp, and `minimumReleaseAgeBehaviour:
"timestamp-optional"` lets it through. On a floating tag like `node:24-alpine` that let #57 ship
Node 24.22.0 one day after release, unpaired with CI's `NODE_VERSION`. Base images that have a
matching pin elsewhere use exact tags (`node:24.21.0-alpine@…`, `golang:1.27.2-alpine@…`) so a
new release is a version update. See `../../decisions/2026-10-15-exact-base-image-tags.md`.
To see which version a floating tag resolves to:

```bash
docker buildx imagetools inspect node:24-alpine \
  --format '{{json (index .Image "linux/amd64").Config.Env}}'
```

## The `node` group does not keep a major together

Exact tags did not stop the drift on a major. #85 (2026-10-28) moved `Dockerfile.ci` from
`node:24.22.1-alpine` to `node:26.12.1-alpine` on its own. 26.12.1 was then 7 days old, short
of the 14-day major gate, and 26 was not yet LTS. CI's `NODE_VERSION` (`node-version`
datasource) got no 26 PR until #99 (2026-11-11), 14 days after 26.13.0, the first LTS release.
In between, #91 moved CI within 24 to 24.22.2, so main built the image on 26 and tested on 24
for two weeks. Hypothesis, unconfirmed: the `node-version` datasource offers only LTS majors
and the docker datasource offers any major. Confirmed on #114 (2026-12-01), which moved the
image to 26.14.0 a day after release while `NODE_VERSION` was held by the 7-day gate: the
docker update had no release date. Docker Hub's tags API refuses anonymous requests past page
10, Renovate then falls back to the registry tag list, which has no dates, and an undated
release passes under `timestamp-optional`. yo61/infrastructure#120 caps the paging so the date
survives. The two dates still differ (nodejs.org's release day, Hub's `tag_last_pushed`), so
the pins can clear the gate on different days and a split PR stays possible.
The `pins-agree` prek hook (yo61/precommit-hooks, groups in `.pins-agree.toml`) now fails a PR
that leaves the two pins apart, in CI's `prek hooks` job, so a split update has to be paired by
hand before merge.

## Workflows are linted by arbitre, not actionlint

kuard uses `jdx/arbitre`, pinned in `mise.toml` as `"github:jdx/arbitre"` (Renovate's mise
manager updates it from GitHub releases). It is jactionlint renamed: v3.0.0 renamed the binary,
its config file and its `JACTIONLINT_*` variables and kept the rules, so the decision
`../../decisions/2026-10-15-jactionlint.md` still applies, as does yo61/global's
`decisions/2026-10-15-jactionlint-org-wide.md` for the other repositories. Its config is
`.github/arbitre.yaml`; arbitre also reads `actionlint.yaml`, and one without a `profile` runs
the stricter `default` profile. `arbitre --init-config` writes `.github/arbitre.yaml`. kuard
runs the `default` profile; how to migrate another repository, and the fixes kuard's findings
needed, are in yo61/global's `docs/jactionlint-migration.md`.
