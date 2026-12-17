# Moving the libraries to NetpressLabs

This is the plan for moving the libraries and testing tools from
`github.com/woodie` to the [NetpressLabs](https://github.com/NetpressLabs)
organization. The goal is that any package can later be handed to a new
maintainer without leaving a personal account in the way.

A survey on 2026-12-10 found no outside users of any of these packages:
no dependents on npm or RubyGems, no importers on pkg.go.dev, and no
references in public code on GitHub. Breaking changes, like a new Go module
path, only affect Woodie's own repos, so now is the cheapest time to move.

New projects start in the org rather than moving later, since 2026-12-16.
Moving the existing repos below can wait.

## How a move works

GitHub's **Transfer ownership** (repo Settings → Danger Zone) keeps the
issues, PRs, stars and releases, and redirects the old URLs, including
`git clone` and `git push`. So most things keep working the day after a
move. What doesn't follow the redirect:

- **Go module paths.** The path in `go.mod` must match the import path
  exactly, so each Go module gets a new path and a new release. Versions
  already published under `github.com/woodie/...` stay on the Go module
  proxy, which is harmless.
- **Npm trusted publishing.** Each package's trusted publisher names the
  repo's owner and name on npmjs.com, so it needs updating before the next
  tag, or the publish job fails.
- **Repo-level secrets.** These move with the repo, but they can become
  organization secrets instead, so that one copy serves every repo. On the
  free plan, organization secrets reach public repos only, which all of
  these are.
- **Links in metadata.** POM URLs, the Gradle plugin's `website`/`vcsUrl`,
  and README links still redirect, but they should name the new home.

Use the lowercase name, `netpresslabs`, in every path you write
(`github.com/netpresslabs/spec`). GitHub ignores case, but Go module paths
and some tools don't, and lowercase is the convention.

## Before the first move

1. Verify netpress.com in the org's settings, and require 2FA.
2. Create the organization secrets, copied from the repos' current ones.
   The values are write-only, so set them again from their sources (see
   "Maven Central signing" in `docs/COWORK.md`):
   - `ORG_GRADLE_PROJECT_MAVENCENTRALUSERNAME`
   - `ORG_GRADLE_PROJECT_MAVENCENTRALPASSWORD`
   - `ORG_GRADLE_PROJECT_SIGNINGINMEMORYKEY`
   - `ORG_GRADLE_PROJECT_SIGNINGINMEMORYKEYID`
   - `ORG_GRADLE_PROJECT_SIGNINGINMEMORYKEYPASSWORD`
   - `GRADLE_PUBLISH_KEY`
   - `GRADLE_PUBLISH_SECRET`
3. Delete each repo's own copy only after its first publish from the org
   works, since a repo secret wins over an organization secret of the same
   name.

## Repo by repo

Move the Go modules in dependency order: spec first, since everything else
imports it. The rest can move in any order.

| Repo | Publishes to | What changes besides the transfer | Used by |
|---|---|---|---|
| `spec` | Go (tag) | New module path; tag a new minor version | expect, gorderly, humane, lambada |
| `expect` | Go (tag) | New module path; require the new spec path; tag | gorderly, humane, lambada |
| `humane` | Go (tag) | New module path; require the new spec and expect paths; tag | Nothing yet |
| `gorderly` | Go (tag) | New module path; require the new paths; tag; README's `go install` line | Makefiles in humane, expect, spec |
| `humane-swift` | Swift (tag) | README links | zouk (`Package.swift`) |
| `xctidy` | Swift (built from source) | README links | CI clones in zouk and next-caltrain-swift |
| `humane-kotlin` | Maven Central (`v*` tag) | POM URLs and `scm` block in `build.gradle.kts`; organization secrets | huck, next-caltrain-kotlin |
| `kwick` | Maven Central (`v*` tag) | POM URLs and `scm` block in `build.gradle.kts`; organization secrets | huck, next-caltrain-kotlin, humane-kotlin |
| `kotidy` | Gradle Plugin Portal (`v*` tag) | `website` and `vcsUrl` in `build.gradle.kts`; organization secrets | huck, next-caltrain-kotlin, humane-kotlin, kwick |
| `humane-ts` | npm (`v*` tag) | Trusted publisher on npmjs.com; `repository` in `package.json` | lambada |
| `penultimate` | npm (`v*` tag) | Trusted publisher on npmjs.com; `repository` in `package.json` | lambada, next-caltrain-react, precinct-lookup |
| `humane-ruby` | RubyGems (`gem push` from the Mac) | Gemspec homepage and source links | scandalous |
| `rutidy` | RubyGems (`gem push` from the Mac) | Gemspec homepage and source links | humane-ruby, scandalous |
| `humane-rust` | crates.io (`v*` tag, trusted publishing) | Nothing: created in the org on 2026-12-16. Published as `humane-rust` since `humane` is taken; since 0.2.0 the library is named `humane` (`use humane::...`) | cujo |
| `expect-rust` | crates.io (`v*` tag, trusted publishing) | Nothing: created in the org on 2026-12-16. Published as `expect-rust` since `expect` is taken; since 0.2.0 the library is named `expect` (`use expect::*`) | humane-rust and cujo (dev-dependency) |

Coordinates that don't mention GitHub stay the same: the Maven group
`com.netpress`, the Gradle plugin id `com.netpress.kotidy`, the gem names
`humane` and `rutidy`, and the npm package names.

## After each move

- **Update consumers.** Bump each repo in the "Used by" column to the new
  path or release. For Go and Swift, commit the regenerated `go.sum` or
  `Package.resolved` together with the bump.
- **Update the netpress site.** Its cards take an `owner/repo` path, so the
  card's `repo` becomes `netpresslabs/<name>`.
- **Check the next tag's publish job.** It's the first real test of the
  organization secrets or the new trusted publisher.

## The Caltrain apps

The Caltrain apps have riders outside the family (the KaiOS app is listed
in OStore), so they move too, one at a time.

| Repo | Status | What changes besides the transfer |
|---|---|---|
| `next-caltrain-pwa` | Moved 2026-12-15 | `package.json` links |
| `next-caltrain-react` | Not yet | Its deploy uses the Workload Identity pool, which trusts only repos owned by `woodie`: widen the pool's condition to `netpresslabs` and grant `netpresslabs/next-caltrain-react` before moving, or deploys fail |
| `next-caltrain-swift` | Not yet | Links in the store listing and its docs |
| `next-caltrain-kotlin` | Not yet | Links in the store listing and its docs |

## What stays under woodie

The scan-server family stays put: lambada, scandalous, Zouk, Huck and
`homebrew-zouk`. They're built for Woodie's own family, not for handing
off, and staying also keeps the tap name (`brew tap woodie/zouk`) the
family already uses. They still get the consumer updates above whenever a
library they use moves.

## Still to decide

- **The netpress site** says humane (Go) is used by lambada. Lambada's
  `go.mod` doesn't require it (its scan page uses humane-ts instead), so
  that card's text may need fixing.
