# Cowork: cross-project notes

Context for any Cowork session on any repo in this account. Project-specific
history and design conventions live in each repo's own `docs/COWORK.md` where
one exists; this file covers habits that apply everywhere.

## Goal: RSpec's BDD joy, in every language, kept human-maintainable

The throughline across `spec`/`expect`/`gorderly` and every language this
account writes tests in (Go, Ruby, Swift, whatever's next) is bringing
RSpec's actual experience -- real nested `describe`/`context`/`it` output,
tests that read like documentation, a `subject`/`let` discipline that keeps
scenarios DRY -- to languages that don't have it natively, without giving up
the standard toolchain to get it. "Test structure" below is the concrete
rulebook this produces.

Equally important: the result has to be code Woodie can pick up himself, not
just code Claude can maintain in the moment. That means boring, readable
structure over clever abstraction, comments limited to what's genuinely
non-obvious (see "Comments" below), and matching each language's own idiom
rather than importing a pattern verbatim from wherever it was invented --
Go's `before` hook standing in for Ruby's real `let` is the clearest example
of this so far, not a compromise but the correct per-language translation.
If a change only makes sense with a whole session's context behind it, it
isn't done yet -- it needs to read cold, the same way "Working on unfamiliar
stacks" below already assumes Claude itself has to read a repo cold to work
on it.

Why this matters more now, stated narrowly: a growing share of the code in
every repo is co-written with AI, not typed by humans, which raises the
stakes on tests reading clearly on their own. A test needs to be easy to
understand, and every new feature or bug should be able to plug into the
appropriate context. A developer may not be fluent in every language so
the working bar here is deliberately narrow: keep tests legible enough that
a non-expert can still judge whether the test is good and the associated
code is maintainable by any human working in the repo.

## `docs/COWORK.md` is never what a README points to

Every repo's `docs/COWORK.md` (this file included) is for Claude and Woodie
to come up to speed on a project's own history, decisions, and gotchas --
not for an outside reader. Every repo also needs something written on top
of that for humans: `README.md` at minimum, `docs/DEVELOPMENT.md` too for
anything with a real dev loop (build/test/deploy commands, config, ops
runbooks -- see `lambada`'s or `xctidy`'s for the shape). A `README.md`/
`DEVELOPMENT.md` must never send a reader to `docs/COWORK.md` for "the
reasoning" or "why" behind something -- if a fact is worth a human reader
knowing, it gets written where they'll actually see it (inline, or in
whichever human doc covers that topic), not deferred to the Claude/Woodie
file. Found and fixed across `spec`, `expect`, `huck`, and `humane-kotlin`'s
READMEs in one pass -- each had a "see `docs/COWORK.md` for why" pointer
that had to become a real inline sentence or two instead. `lambada`'s
`docs/DEVELOPMENT.md` has one narrow, deliberately-marked exception (a
file-descriptor leak theory, explicitly flagged "unconfirmed, not a
documented fact") -- that's the only shape of COWORK.md reference that's
ever acceptable in a human doc: pointing at something explicitly unvetted,
never at settled reasoning a reader needs.

## READMEs stay in their own tool's lane

A README's audience is someone landing on that one repo cold -- a Kotlin
developer evaluating `kotidy`, say, not someone who already knows this
account also has `gorderly` (Go) and `xctidy` (Swift). Even when a fact is
completely true -- three tools deliberately share one style-naming
convention, `kotidy`'s README used to say so explicitly -- naming the
siblings in the README itself reads as a tour of the author's other
projects, not information that reader needs to evaluate or use the tool in
front of them. Found and fixed in `kotidy`'s own README: "Unlike `gorderly`
(Go) and `xctidy` (Swift), ..." in the intro, a "matching the same shared
surface `gorderly`/`xctidy` already document" aside in the styles table,
repo names dropped into "Why not an existing plugin," a "Writing tests"
section pointing at "every other Kotlin repo in this account," and an
entire "Consumed by" section naming `next-caltrain-kotlin`/`humane-kotlin`/
`huck` -- all cut. What's left reads like a tool with its own README: what
it does, how to install and use it, why it exists next to the two real
Gradle-ecosystem alternatives, how it's tested, and its actual
limitations -- nothing that requires already knowing this account.

Doesn't conflict with "`docs/COWORK.md` is never what a README points to"
above -- that rule is about *where reasoning lives* (inline vs. deferred to
a Claude/Woodie-only doc); this one is about *scope* -- a human reader's
README should stay inside the one tool they're actually looking at, full
stop, not just avoid pointing elsewhere for the reasoning behind it.

## README openings: don't assume the reader knows the inspiration

A README's opening line shouldn't assume the reader already knows the
vocabulary a tool borrows its identity from -- found in `kwick`'s README,
which opened with "RSpec/Quick conventions for Kotest's `DescribeSpec`"
before ever saying what the tool actually does, assuming a Kotlin developer
landing cold already knows RSpec (Ruby) and Quick (Swift). Lead with the
concrete benefit in plain language instead -- "better, cleaner tests...
with less duplication" -- then credit the inspiration afterward, once the
reader already knows what they're looking at. Same "stay in your own
tool's lane" principle as the section above, applied to the very first
sentence a reader sees rather than to name-dropping sibling repos further
down.

## Gotchas/caveats sections: motivate before restricting

A "Gotchas" or caveats section that opens straight with a restriction
(e.g. "`lateinit` doesn't work for every shared-variable type") reads like
an error message dropped mid-doc -- a reader has no idea why the mechanism
was even relevant until they're told what it's normally used for. Found in
`kwick`'s README: fixed by adding a sentence naming the convention being
discussed first ("the usual way to share a value ... is `lateinit var`
...") and only then describing what breaks it and the workaround. Applies
anywhere a doc lists an exception or edge case -- state the normal
pattern/rule before its exception, not the other way around.

## Git lock files

If `git add`/`git commit` fails with `Unable to create '.git/index.lock'`
(or `HEAD.lock`) `: File exists`, it's almost never a real stale lock from a
crashed git process. The working copy is mounted from the user's Mac, and the
sandbox needs explicit one-time permission to delete files there — `rm -f` on
the lock file fails with `Operation not permitted` until that permission is
granted. Fix: call the `allow_cowork_file_delete` tool with the lock file's
path; once granted, `rm -f .git/*.lock` succeeds immediately and the commit
can be retried. The permission covers the whole mounted folder for the session,
so subsequent lock files can be removed without asking again.

Note: older `docs/COWORK.md` files in this account (zouk, lambada) document a
stricter workaround — "never run git from the sandbox" — established before
`allow_cowork_file_delete` was available. That rule is superseded by the above.

## Concurrent git access: pushing is safe, committing at the same time isn't

The working copy is the same files on disk for both Woodie's own terminal and
the Cowork sandbox, so the two can genuinely collide — but only on certain
operations. `git push` (and `gh`, `git fetch`, `git ls-remote`) is a
read-mostly network operation that doesn't touch `.git/index` or the working
tree, so Woodie running it whenever he likes is safe even if Claude is mid-task
in the same repo. `git add`/`git commit` (from either side) locks
`.git/index`; if Woodie's terminal and the sandbox both try to write that lock
at the same instant, one loses with `Unable to create '.git/index.lock': File
exists` — a real collision, not the sandbox-permission case documented above.

Since "Pushing" below already has Claude committing and Woodie doing the
push/`gh`/tag-push side, this mostly resolves itself by division of labor — but
worth Claude actively reminding Woodie of when handing off a push (or `gh
release create`, or anything similar): stick to push/`gh`/fetch-type commands
on your end, and let Claude keep doing the local `add`/`commit` in this
session, rather than also running `git add`/`git commit` yourself in the same
repo while Claude might still be working in it. If Woodie does want to commit
something himself mid-session, say so first so Claude holds off on that repo
until it's done.

## Every `.gitignore` lists `.DS_Store`

Finder drops `.DS_Store` into any folder it opens, so a repo without the
entry shows it as untracked sooner or later. Add `.DS_Store` to a new repo's
`.gitignore` from the first commit, whatever language template it started
from (the GitHub Node/Gradle/Ruby templates don't include it). Checked across
`~/workspace` on 2026-10-15: all of Woodie's own repos now have it. The
exception is `poaduai-2e-review`, a clone of someone else's repo, so it was
left alone.

## Feature branches + PRs, not direct pushes to main

Every real *implementation* change -- source that affects the tool's actual
behavior: parsing/rendering logic, CLI flags, plugin wiring, and the like --
goes through an issue and a PR, not a direct commit-then-push onto
`main`/`master`.

Everything else is a direct commit to `main`, no branch or PR needed: a
repo's own `docs/COWORK.md` (process bookkeeping, not shipped product),
READMEs and other docs, Makefile/tooling recipes, screenshots, and test
*description* strings (the `it`/`context`/`describe` text itself, as
opposed to what a test actually asserts). Concrete line from the
kotidy/xctidy/gorderly/gomeleon README-restructure-plus-dogfood-screenshot
session: Makefile output-style flags, README rewrites, and
`render_test.go`'s wrapped-description shortening all landed straight on
`main` across all four repos -- none of that touches `render.go`/
`Engine.swift`/`KotidyPlugin.kt`'s actual rendering logic, so none of it
needed a branch.

1. File a `gh issue` describing the change before starting the work --
   scoped tightly to what's changing and why, not a narrated tour of how the
   code got here ("stay in your lane": no "back in 2019 someone posted this"
   framing). `gh` needs network/credentials the sandbox doesn't have (see
   "Pushing" below), so Claude drafts the title and body as a file and hands
   off the `gh issue create --body-file ...` command, same pattern as
   "Handing off long text" above.
2. Do the work on a feature branch, created and committed to locally in the
   sandbox -- same "commit freely, don't push" rule as always, just never
   directly on `main`/`master`.
3. Before any automated check, manually test the actual change -- install
   and run the tool (or whatever the repo's real usage looks like) and
   confirm the output/behavior looks right, not just that it compiles.
   `make check`/CI verify the code is well-formed; they don't verify the
   change does what was intended. Concrete gap this caught: `gorderly`'s
   PR #5 (the package-path indent fix) passed `make check` and CI, got
   squash-merged, and only *after* merge did running it against `humane`
   surface a second real issue (a missing blank line after the package-path
   header) -- something manual testing before merge would have caught,
   instead of needing a second PR to fix.
4. Once manual testing looks right, run `make check`/equivalent and confirm
   it's clean, then hand off the branch push plus a `gh pr create`
   referencing the issue (`Closes #N`) instead of a plain `git push` to
   `main`. `spec`'s `BeforeEach`/`AfterEach`/`JustBeforeEach` work already
   went through exactly this shape earlier in the account -- that's the
   default now, not something that needs asking for each time.
5. Woodie reviews and requests changes on the PR itself on GitHub, not via a
   pasted `git diff` in chat -- pasting diffs for review slows things down;
   a real PR is the review surface.
6. Any change requested during that review lands as a **new commit** on the
   branch, never an amend or rebase -- PRs get squash-merged at the end
   regardless, so the branch's own commit history doesn't need to stay clean
   along the way. Amending (or any other history rewrite) once a branch might
   already be pushed requires a force push to update the remote, and a force
   push is exactly the operation that can silently undo a merge. Confirmed
   the hard way in `gorderly`: a stray `push -f` (unrelated to the PR itself)
   reset `origin/main` back to its pre-merge commit, and recovery only
   worked because the feature branch hadn't been deleted from the remote yet
   and still held the merged content as a direct fast-forward ancestor.
   Don't rely on that safety net existing next time -- new commits only,
   never altered history, for anything that might already be shared.
7. Once he's satisfied, the PR is merged **squashing its commits** into one
   (`gh pr merge --squash`), plus any remote branch cleanup (e.g. `git
   remote prune origin` after a GitHub-side delete).
8. Once an issue captures a change's full rationale, keep the matching
   `docs/COWORK.md` entry short -- a line or two of context plus the issue
   number, not the full narrative duplicated in both places. History that's
   fully captured in a closed issue doesn't need to also grow at length in
   COWORK; prune an entry down once its issue exists rather than letting
   both keep expanding in parallel.

This doesn't change "Pushing" below -- Claude still never pushes (or opens
PRs/issues) without being asked -- it changes what gets pushed: a feature
branch by default, not `main`.

## Pushing

**Update (2026-10-21), for sessions with network access (the Claude Code
app):** ask "Can I push this?" and, after a yes, run the push yourself.
Woodie prefers that to being handed a block of commands: "In many cases,
that's better than me pasting a lot of commands I'm not reading
carefully." The rule underneath is unchanged: never push, open a PR or
issue, push a tag, delete a remote branch, or deploy without a yes in that
turn, and a yes for one push doesn't carry over to the next ("I just like
to assume that I am aware what is getting pushed"). The hand-off pattern
below still applies where there's no network.

Claude commits freely once changes are ready, but doesn't run `git push`
(or anything else that touches a remote — opening PRs, pushing tags) without
being asked. Committing is local and easy to undo; pushing isn't, so it stays
a deliberate, separate step the user takes (or explicitly requests).

This isn't just a policy choice — the sandbox has no actual network route to
GitHub, RubyGems, or similar (confirmed: `ssh -T git@github.com` fails DNS
resolution, `git ls-remote` fails, `curl rubygems.org` times out). `gh` and
gem-push credentials aren't present either. So `git push`, `git push --tags`,
`gh release create`, `gem push`, and any `go get`/`swift package update`
against a not-yet-fetchable new version all have to happen on the user's own
Mac regardless of how the request is phrased. The reliable pattern: commit
and tag locally in the sandbox, hand the user the exact push/publish commands
(as a copy-pasteable block), and let them run and confirm.

**Don't hand off `git push` at all unless Woodie has explicitly asked for it
in that turn.** Not even `&&`-chained after a check command. Flagged
directly: "You are ... `git push` at the end of random things before
running `npm run check` this is very dangerous" — the fix isn't a safer way
to chain it, it's not including it by default in the first place. The
default handoff after a commit is the check/verification command alone
(`make check`, `npm run check`, `bundle exec rspec`, whatever the repo
uses); stop there and let Woodie run it, read the result, and ask for the
push himself once he's satisfied. Only include `git push` in a handoff when
he's actually asked to push (or asked for both together, e.g. "run the
tests and push") — and even then, gate it with `&&` after the check rather
than as its own sequential line, per the reasoning above (a bare next line
runs regardless of whether the check passed).

## Review Markdown before pushing

Before asking to push a commit that changes Markdown (READMEs, `docs/*.md`), render it with
`~/workspace/bin/mdpreview` and let Woodie look first (2026-11-17). Run it inside the repo, naming the
changed files, or nothing for every `docs/*.md`:

```
~/workspace/bin/mdpreview docs/GIS_DATA.md README.md
```

It sends each file to GitHub's own Markdown renderer (`gh api markdown`, with the repo as context), wraps the
result in GitHub's stylesheet, writes `/tmp/mdpreview/<name>.html`, rewrites links between `.md` files to
the local previews, and opens the first page in Chrome. So the preview matches what GitHub will show, from a
plain `file://` page. It needs the network, Mermaid shows as a code block, and the text goes to GitHub only to
be rendered. Don't install a wiki server (Gollum) or other tools for this.

## Tagging releases

Verify before tagging, every time — this account has a documented history of
a stale-`main`/lock-file mixup landing a tag on the wrong commit (see zouk's
`docs/COWORK.md`, the `v1.6.0`/`v1.7.0` incidents, and `docs/DELIVERY.md`'s
pre-flight checklist there). After committing, run `git log -1` and actually
read it before tagging; after tagging, confirm the tag really points at that
commit.

Run the repo's `check` target (or `lint` + `test` if there's no combined
`check`) *before* pushing and *before* tagging — not after. The sandbox has
no toolchain for most repos here (see "Working on unfamiliar stacks"), so
a commit gets made on inspection-only confidence; that's fine, but it
means the sandbox itself can never confirm a change is clean, only the
user's own Mac can. Hand off the verification command and wait for a real
clean result *before* creating the tag or telling the user to push, not
after. Both `gorderly` and `xctidy` got re-tagged mid-session (`gorderly`
v0.3.0 → v0.3.1; `xctidy` v0.3.0 → v0.3.1 → v0.3.2) because tags and push
instructions went out first and `make check`/CI caught real failures
(`errcheck`, two `line_length` violations, one `identifier_name`
violation) only afterward — each one forced a retag, and one of them
(`gorderly`) collided with a push that had already landed on the remote
mid-session, requiring a `git reset --hard origin/main` and a fresh
forward commit to recover (see `gorderly`'s own `docs/COWORK.md` for that
incident). None of this was harmful, but all of it was avoidable: run
`check`, confirm clean, *then* tag, *then* tell the user to push.

Don't amend a commit once there's any chance it's already been pushed.
Amending rewrites the commit's hash; if the old hash already reached the
remote (even if you weren't told so explicitly, or the push happened
between your own turns), the local and remote histories now genuinely
diverge — not a lock file, not a stale ref, a real fork — and the next
push gets rejected as non-fast-forward. If a fix is needed after a commit
might already be public, make it a new commit on top instead of an amend,
and re-verify the fast-forward relationship (`git merge-base --is-ancestor
origin/main HEAD`) before tagging or pushing again.

For an **annotated** tag, `git rev-parse <tag>` returns the tag *object's*
own hash, not the commit's — that will look like a mismatch against `git
rev-parse HEAD` even when the tag is completely correct. Use `git rev-parse
<tag>^{commit}` (or `git log -1 <tag>`) to dereference to the actual commit
before comparing. Don't mistake this for the lock-file bug above; check
`^{commit}` first.

A `git push --tags` that runs right after a plain `git push` failed
silently (a shell typo turning it into a no-op, in one real case — `it
push` instead of `git push`) can still look completely successful: the tag
push transfers whatever commit it points at along with it, even if that
commit isn't the tip of any pushed branch yet. A tag-triggered release
workflow builds correctly regardless, since it checks out the tag directly
— but the branch itself (`main`) is left silently stale on the remote,
missing whatever commit the tag was on. Don't treat a clean tag-push output
as proof the preceding branch push also succeeded; check `git status -sb`
for `ahead`/`behind` against the remote-tracking branch explicitly.

**For a repo that publishes to a package registry (RubyGems, Gradle Plugin
Portal, npm, etc.), the git tag itself carries no version information the
registry cares about** — the real published version comes from a source
file (a gem's `lib/<name>/version.rb`, a Gradle plugin's version property,
whatever the ecosystem's own convention is), which the tag doesn't touch.
Bumping only the tag and forgetting that file is a real, silent trap: `make
check`/CI won't catch it (they don't build the actual package artifact),
and "verify before tagging" above only confirms the tag points at the right
*commit*, not that the commit's *version string* matches the tag. Hit for
real: `rutidy`'s `v0.1.1` tag was created and pushed pointing at a commit
where `lib/rutidy/version.rb` still said `VERSION = "0.1.0"` — `gem build`
silently built `rutidy-0.1.0.gem` again, and the mismatch only surfaced when
`gem push rutidy-0.1.1.gem` failed with "no such file." Fixed by bumping the
version file as its own commit, deleting and recreating the tag on that new
commit, then re-pushing both the branch and the corrected tag before
rebuilding and pushing the gem. Going forward: bump the version file
*before* creating the tag — same commit or the one right before it — never
tag first and plan to backfill the version bump.

## Shared libraries across sibling repos

`humane`/`humane-ruby`/`humane-swift` (consumed by `lambada`, `scandalous`,
`zouk`) is the recurring shape in this account: one piece of logic, ported to
several languages, pulled into several apps. When one of those libraries gets
a real behavior change, the sequence that's worked cleanly:

1. Implement + spec the change in the library itself, in every language,
   confirmed on real hardware.
2. Publish the library first (tag, push, `gh release create`, `gem push` as
   applicable) — the consumers' version pins need something real to resolve
   against.
3. For each consumer: bump its pin, then regenerate the *real* lockfile with
   the actual toolchain (`bundle install`, `go mod tidy`, `swift package
   update`) — bumping just the version string in `Gemfile`/`go.mod`/
   `Package.swift` isn't enough, the lockfile (`Gemfile.lock`, `go.sum`,
   `Package.resolved`) needs a real fetch to pick up the right checksum/
   revision. None of this is possible from the sandbox (see "Pushing"), so
   it's the user's own toolchain doing the resolving. **Commit the
   regenerated lockfile in the same breath as the version bump** — see the
   callout right below; this is the step that's actually gone wrong in
   practice, not a hypothetical.
4. Run that consumer's real test suite for confirmation, then decide whether
   the consumer itself needs its own version bump/tag (it does if the
   behavior change is user-visible, e.g. wording a person would notice).
5. Once every consumer's confirmed, boundary-value tests that only re-verify
   the *library's* own behavior (not the consumer's wiring or repo-specific
   logic) are safe to prune from each consumer's spec suite — see any of the
   three consumer repos' `docs/COWORK.md` for what "wiring vs. duplicate
   coverage" looks like in practice.

**A hand-off that stops at "run `go mod tidy`, then `make check`" is a real
trap, not just an incomplete one.** `go mod tidy` only touches the working
tree; a local check/test run right after passes against that on-disk
`go.sum`, whether or not it's committed. If the hand-off doesn't also say
"commit `go.mod` *and* `go.sum` together," it's easy to `git commit` the
version-string bump alone (that was the file already staged/expected),
`git push` it, and only find out from CI that the lockfile never went
along — a clean checkout has no leftover working-tree state to save it, so
`go build`/`go test` fails immediately with `missing go.sum entry for
module providing package ...`. Hit for real bumping `gorderly`, `lambada`,
and `humane` to `expect v0.3.0` in the same session: `gorderly`'s CI caught
it first; the fix each time was a *new* commit adding just the `go.sum`
diff (never an amend of the already-pushed bump — see "Tagging releases"
below for why), then a second push. One more wrinkle worth naming: once
one repo's fix is confirmed, a CI failure notification from a sibling repo
might already be stale — check the run's commit hash against what's
actually on `origin/main` before assuming it reflects the just-pushed fix,
rather than an earlier, already-resolved push. Going forward, any hand-off
that includes `go mod tidy`/`bundle install`/`swift package update` spells
out the commit step explicitly, in the same block as the version bump —
never left as an assumed follow-up.

## Releasing across multiple repos

When a release spans more than one repo -- tagging/pushing/`gh release
create` across `humane`/`humane-ruby`/`humane-swift`, or a library plus its
consumers (see "Shared libraries across sibling repos" above) -- hand off
one copy-pasteable code block per repo/step, not a single block chaining
several `cd`/`git`/`gh` commands together. A combined block that partly
fails (a hung prompt, a slow network call, an interactive `gh` login, a
lock file specific to one repo) can silently skip or block everything
chained after it, and interleaved output from several repos makes it hard
to tell which step actually ran where -- exactly the kind of thing "Pushing"
above already flags for a single `git push`/`git push --tags` pair, just
worse with three repos instead of one. Separate blocks let the user run and
confirm each repo independently, re-paste just the one that failed, and
only move to the next block once the previous one's output looks right.
Slower to hand off than one big paste, but nothing to untangle when a step
in the middle goes sideways.

## Publishing runs from GitHub Actions, not a local machine

Woodie's original dev computer is gone. Before it was lost, every
Gradle-ecosystem publishing credential went into GitHub Actions secrets, so
for those repos the tag push *is* the release -- the workflow publishes,
not a command run on whatever Mac is current:

- `humane-kotlin`, `kwick`: a `v*` tag runs `CI.yml`'s `publish` job
  (Maven Central via `com.vanniktech.maven.publish`, signing from the
  `ORG_GRADLE_PROJECT_SIGNINGINMEMORY*` secrets). The deployment then sits
  "Validated" on the Central Portal until Woodie clicks Publish.
- `kotidy`: same pattern, Gradle Plugin Portal (`GRADLE_PUBLISH_KEY`/
  `GRADLE_PUBLISH_SECRET`).
- `humane-ts`, `penultimate`: a `v*` tag runs `ci.yml`'s `publish` job
  (npm trusted publishing over OIDC, no stored token). Both packages are
  owned by `johnwoodell` (Woodie's main npm account, linked to GitHub,
  recovered 2026-10-23) and `mrjw` (created 2026-10-18 while
  `johnwoodell` was locked, kept as a backup). A new npm package's first
  publish still runs from Woodie's Mac, because npm only lets a trusted
  publisher be configured on a package that already exists.
  Adding an owner, from the website or `npm owner add`, only sends an
  email invitation, which the new owner must accept. An undelivered one
  stays pending and blocks `npm owner add` with "409 ... User already has
  a pending invite": cancel it on the package's Settings tab, then invite
  again. Hit 2026-10-23, when the first invitations to
  `woodie@netpress.com` never arrived.
- Go and Swift *packages* publish from the tag alone. The Ruby gem has no
  publish workflow yet -- `gem push` still runs from Woodie's Mac.
- Apps are the exception: next-caltrain-swift uploads to App Store Connect
  from Woodie's Mac (`xcodebuild` with the Apple account signed into
  Xcode, no secrets; see its `docs/RELEASE.md`), and its CI only builds
  and tests.

So a Gradle repo's release hand-off ends at pushing the tag, then checking
the workflow run. Never hand off a local `./gradlew publishToMavenCentral`
or `publishPlugins`: the current Mac has no publishing credentials in
`~/.gradle/gradle.properties`, by design, and the run just fails with
"mavenCentralUsername not found" -- hit for real releasing `humane-kotlin`
`v0.1.2`. Check `.github/workflows/` for a tag-triggered `publish` job
before assuming any registry needs a local command.

Secrets are write-only. If a CI publish fails on a credential, the fix is
re-setting that secret from a source Woodie still has (the GPG key in his
current keyring, a fresh Central Portal user token) -- never reading it
back, and never by rebuilding a local `gradle.properties`.
Woodie's `GRADLE_PROPERTIES_RECOVERY.md` notes describe the local-file setup
and predate this.

## App Engine sites deploy from GitHub Actions too

Static sites go on GitHub Pages, which is free. Use App Engine only when a site needs a backend, OAuth sign-in or
IAP (Woodie, 2026-11-28), or when even its past versions must stay private: free Pages needs a public repo, and
that repo shows every past version of the site (2026-12-10).

Since 2026-10-21, Woodie's App Engine sites deploy on every push to their
default branch: **merging is deploying**, so the default branch is always
what's live. (Woodie: "having the push and deploy separate could lead to
confusion.") Don't deploy by hand.

| Repo | Project | Workflow |
|---|---|---|
| next-caltrain-react | `next-caltrain-app` | `ci.yml` (checks PRs, deploys `main`), plus its schedule workflows |
| johnwoodell | `johnwoodell` | `deploy.yml` |
| liamwoodell | `liamwoodell` | `deploy.yml` (on `master`) |

next-caltrain-pwa still deploys by hand: it serves the production
schedule feed, so switching it is Woodie's call.

**netpress is not an App Engine site.** It moved to GitHub Pages
(`9f18cf2`), and its App Engine files were removed 2026-11-28. Its old
project, `outgoing-netpress` ("netpress site and keys"), stays: it holds
the shared Workload Identity pool below, so every site above deploys
through it. Never delete that project or treat it as the netpress host.

**No keys anywhere: Workload Identity Federation.** One shared pool,
`projects/755408181451/locations/global/workloadIdentityPools/github/providers/github`,
in project `outgoing-netpress` ("netpress site and keys"), trusts GitHub's
identity tokens from repos owned by `woodie`. Each project has a
deploy-only `github-deploy@<project>.iam.gserviceaccount.com` with
`roles/appengine.appAdmin`, `roles/cloudbuild.builds.editor`,
`roles/storage.admin`, `roles/iam.serviceAccountUser` on
`<project>@appspot.gserviceaccount.com`, and `roles/iam.workloadIdentityUser`
for `principalSet://iam.googleapis.com/<pool>/attribute.repository/woodie/<repo>`
(one grant per repo it trusts). Workflows name the provider and account
directly, since neither is a secret, then use
`google-github-actions/auth@v2` and `setup-gcloud@v2`.

**Adding a site:**
create that project's `github-deploy` account and grants (or just the repo
grant, if the account exists), and copy a `deploy.yml`. Re-read the
policies afterwards: a grant right after creating the account can fail
with "does not exist", and two quick grants on the same account can drop
one, both found setting these up.

**Keep `.gcloudignore` honest:** a CI checkout has `node_modules`, which
netpress uploaded on every deploy (back on App Engine) until it was excluded.

## The NetpressLabs GitHub org

Woodie created [NetpressLabs](https://github.com/NetpressLabs) on
2026-12-10, on GitHub's personal plan rather than the Corporate Terms, as
the future home of the libraries and testing tools. It has two jobs: a
package that gets traction can be handed to a new maintainer as an org or
repo owner, and the name is held before someone else takes it. The plain
`netpress` login belongs to an unrelated Brazilian agency (dormant since
2016), so it was never an option.

New projects start in the org (Woodie, 2026-12-16), as humane-rust and
expect-rust did: create the repo there, not under `woodie`, and use
`netpresslabs` in its paths. Moving existing repos waits.

Its first repo is next-caltrain-pwa, moved 2026-12-15. The 2026-12-10
survey found no outside users of any package, so moving now costs only
Woodie's own repos. [`docs/NETPRESSLABS.md`](NETPRESSLABS.md) has the
repo-by-repo plan. The netpress.com domain is verified. Still to do in the org's
settings: require 2FA, and
optionally add a `.github` profile README.

Tech work keeps moving to netpress (site and keys), and the private
johnwoodell repo stays focused on politics each election season. That
repo stays private and on App Engine, since free GitHub Pages needs a
public repo.

## Remote/embedded shells

`touch -d "N minutes ago"` (and similar natural-language relative dates) is
not reliable everywhere — hit a case on a Raspberry Pi where it silently
resolved to a *future* timestamp instead of a past one, magnitude roughly
right but sign flipped. Root cause wasn't tracked down; the fix was to stop
relying on relative-phrase parsing and compute the epoch offset directly
instead, which no shell/locale/`date`-implementation quirk can misread:

```
touch -d "@$(($(date +%s) - 2670))" filename   # 2670 seconds ago, unambiguous
```

Reach for this form on the first sign of a suspicious result (future instead
of past, wrong magnitude) rather than trying more relative-phrase variants.

## Interactive zsh doesn't treat `#` as a comment by default

Unlike bash, interactive zsh only honors `#` as a comment character when
`setopt interactivecomments` is set — off by default. A handed-off command
block with a trailing inline comment (`mise use ruby@3.1.2  # pins this
directory`) works fine in a script or in bash, but pasted into a bare
interactive zsh prompt, everything after `#` becomes literal extra
arguments to the command instead of being stripped — confirmed directly:
`mise use ruby@3.1.2 # pins this directory to 3.1.2` fed `mise` six bogus
extra tool arguments (`#`, `pins`, `this`, `directory`, `to`, `3.1.2`),
each rejected as an unknown tool, with an error list that gave no hint the
real cause was shell parsing rather than anything about `mise` itself.
Two independent fixes, not mutually exclusive: don't put inline `#`
comments in any command block meant to be pasted straight into a terminal
(explain in prose instead, or put the comment on its own line above);
and/or add `setopt interactivecomments` to `~/.zshrc` so this stops being
a footgun for every future paste, not just ones from a Claude hand-off.

## `mise activate`'s PATH hook only fires on a new prompt, not mid-paste

`mise activate zsh`'s shell hook recalculates `PATH` on prompt redraw (and
directory change), not synchronously the instant a tool finishes installing.
A handed-off block like:

```
mise use node@lts
node -v
```

pasted and run as one sequential unit fails with `zsh: command not found:
node` even though `mise use` genuinely installed it — `node -v` runs before
the shell has had a chance to redraw a prompt and pick up the new `PATH`.
Same root cause as "Interactive zsh doesn't treat `#` as a comment by
default" above: a multi-command paste can outrun something the interactive
shell only does between prompts. Two independent fixes: split the
tool-install line into its own paste so a real prompt appears before the
tool is used, or route around the hook entirely with `mise exec -- <cmd>`,
which resolves mise's tools directly regardless of what's already in `PATH`.

## Gradle `.properties` files: keys are case-sensitive, silently

A mistyped property name in `gradle.properties` (`signing.KeyId` instead of
`signing.keyId`) isn't rejected or warned about — Gradle just doesn't
recognize it, so the property is silently ignored. The resulting failure
(`./gradlew signMavenPublication` → "Cannot perform signing task ... because
it has no configured signatory") gives no hint that a property name is the
actual problem; it reads exactly like the signing config is entirely
missing. When a Gradle task claims a whole feature isn't configured at all,
check the *exact spelling and casing* of every required property before
assuming a credential itself is wrong — a working set of correct values
under a slightly-wrong key name fails identically to no values at all. See
Woodie's `GRADLE_PROPERTIES_RECOVERY.md` notes for the concrete case this
hit (Maven Central signing for `humane-kotlin`/`kwick`), including why the
signing-plugin's own docs steer you toward a harder-to-get-right in-memory
key format when a keyring-file path is simpler for a local machine.

## RubyGems credentials: `gem` can create the API key itself

Setting up `~/.gem/credentials` on a new machine doesn't require visiting
rubygems.org first. Any authenticated `gem` command (e.g. `gem owner
<gemname>`) run with no credentials file yet drops into an interactive
sign-in: it asks for your rubygems.org username/email and password
directly, then creates a brand-new API key on the spot and writes it to
`~/.gem/credentials` for you — no manual "create a key, copy the value,
paste it into a file" round trip needed at all.

**The gotcha**: it then asks `Do you want to customise scopes? [yN]` —
answering the default `n` creates a key scoped to `index_rubygems` only
(read access), silently *not* `push_rubygem`/`yank_rubygem`. That looks
identical to a correctly-scoped key (`gem owner` itself still works fine,
since listing owners only needs read access) right up until you actually
try to `gem push`, which fails on scope rather than on a bad credential.
Answer `y` and pick the scopes the task actually needs, or skip the
interactive flow and create the key manually on rubygems.org's API Keys
page with the right checkboxes ticked up front.

## Handing off long text

When the user needs to paste something substantial into another surface (a
GitHub issue/PR comment, a form, etc.), write it to a file and let them copy
from that rather than constructing a shell one-liner or heredoc for them to
paste into their terminal — a multi-line `gh issue close --comment "$(cat
<<'EOF' ... EOF)"` block turned out to be "too much" to paste cleanly in
practice. A `present_files`'d markdown file plus the plain command (no
inline heredoc) is the more robust handoff; offer the heredoc version only
if asked for something scriptable.

## Maven Central signing: what to tell Woodie next time

Facts to lead with whenever a Maven Central publish (`humane-kotlin`,
`kwick`) needs attention -- they're easy to lose track of between releases:

- **The GPG passphrase is the `signing.password` line in
  `~/.gradle/gradle.properties`.** Woodie doesn't need to remember it; any
  step that needs it loads it from there (see "Secrets in hand-offs" below).
- **Log into the Central Portal (central.sonatype.com) with GitHub OAuth**
  ("Continue with GitHub"). Any other login route never works.
- **The signing key is `EBA663A5`** (fingerprint
  `F685E6812CBEFA250C5D0E389A201B4BEBA663A5`), created on the current Mac on
  2026-07-30 and published to `keyserver.ubuntu.com`. Everything through
  `humane-kotlin` `v0.1.1`/`kwick` `v0.1.2` was signed with the old
  computer's key `7715C1FAA955F09D`, which is gone. Central accepts the new
  key because its public half is on the keyserver; nothing already
  published depended on the old one.
- **Both repos' signing secrets now hold `EBA663A5`**, re-set 2026-10-12
  after `humane-kotlin` `v0.1.2`'s first tag-triggered publish failed with
  "no configured signatory". The Central user-token secrets
  (`ORG_GRADLE_PROJECT_MAVENCENTRALUSERNAME`/`PASSWORD`) were untouched and
  still worked.
- **The local Gradle signing setup works as a no-network check:**
  `./gradlew signMavenPublication` signs with the same key and passphrase,
  so it confirms both before anything touches GitHub secrets.
- After a passing publish job, the deployment waits "Validated" on the
  Portal's Deployments page until Woodie clicks Publish.
- **Gradle Plugin Portal (`kotidy`)** works the same way: the key pair is
  `gradle.publish.key`/`gradle.publish.secret` in `~/.gradle/gradle.properties`,
  and `./gradlew publishPlugins --validate-only` checks it without publishing
  ("version ... exists already" means the key was accepted). `kotidy`'s
  `GRADLE_PUBLISH_*` secrets were stale too ("Unauthorized!" on its `v0.1.1`
  run) and were re-set from that file on 2026-10-12.

## Secrets in hand-offs: load into a named shell variable first

When a step needs a secret (a passphrase, a token, a private key), never ask
Woodie to type or paste the value itself into a prompt, and never put it in
chat. Hand off two numbered commands instead:

1. One that pulls the secret from wherever it already lives (a config file,
   `gpg`, the keychain) into a short, descriptive shell variable, then
   prints only its length as a sanity check -- never the value.
2. One that uses the variable, piping it in on stdin (`printf '%s' "$VAR" |
   gh secret set NAME`) rather than passing it as an argument.

End with `unset` for every variable used. Concrete example, setting the
Maven Central signing passphrase from `~/.gradle/gradle.properties`:

```
GPG_PASS=$(grep '^signing.password=' ~/.gradle/gradle.properties | cut -d= -f2-); echo ${#GPG_PASS}
```
```
printf '%s' "$GPG_PASS" | gh secret set ORG_GRADLE_PROJECT_SIGNINGINMEMORYKEYPASSWORD
```

When the secret only exists on a web page (a token GitHub just generated,
say), read it from the terminal instead: hand off `read -rs NAME` first,
say plainly that the prompt then waits with nothing on screen, and only then
have him copy the secret and paste it there. Never `NAME=$(pbpaste)`:
copying that command out of the chat replaces the secret on the clipboard,
so the variable ends up holding the command.

Variables only live in the terminal tab they were set in, so both steps run
in the same tab. Why: keeping track of which secret goes into which prompt
is exactly where things got confusing setting `humane-kotlin`'s signing
secrets -- a named variable per secret keeps the values out of sight while
the steps stay easy to follow and repeat.

## Command hand-offs: always cd to the repo first

Woodie may have several terminals open across different repos at once, so a
handed-off command should never assume "whichever directory the terminal
happens to be in" — start every hand-off with an explicit `cd
~/workspace/<repo>` rather than a bare `git push`/`make check`/etc. Applies
to every command hand-off, not just git: the same ambiguity exists for
`make`, `gh`, or any other repo-scoped command.

## Hand-offs across machines: name the terminal, right above the command

This applies only when the work spans the Mac and a remote machine (the
scan Pi). Mac-only work happens in one terminal, so those hand-offs don't
name it. When the Pi is involved, Woodie keeps a terminal open on each and
pastes into whichever one he's in, so where a command goes has to be
impossible to miss:

- **Name the terminal on its own line, directly above the code block**
  (`**Pi terminal:**` or `**Mac terminal:**`), with nothing in between. A
  label at the end of a paragraph, or after a few lines of prose, doesn't
  get seen. Explanations go after the block.
- **Write each command for the terminal it's meant for.** Don't wrap Pi
  commands in `ssh` from the Mac; that mixes the two up instead of keeping
  them apart.
- **One step at a time,** waiting for its output before the next. The scan
  Pi is an original 32-bit Pi Zero-class board, so even `apt update` takes a
  minute; don't batch steps.
- **Say what's going to happen before the steps.** A short plan first (what
  changes, on which machine, whether anyone will notice), then the steps,
  each with one sentence on what it does and what output to expect.
- **Look before changing anything on a server.** Read-only probes first
  (what's running, how it's saved, what else touches it), then each `sudo`
  change on its own, named and explained, with its undo command alongside.
  The Pi's switch to nginx (lambada#21) went this way without a hitch.

## Local development works away from home

A dev setup must run entirely on the Mac: never route it through the scan
Pi, which is only reachable on the home network. Where the real thing needs
a Linux server (lambada's nginx WebDAV config), run it in Docker, and use the
conventional tool for that: Docker Desktop (free for personal use and small
businesses), not a lighter alternative that needs explaining (OrbStack's
free tier is personal-use only; Colima is one more thing to start).

## Working on unfamiliar stacks

Some repos here are in languages or frameworks where the Cowork sandbox has no
local toolchain (Go for lambada, Kotlin for next-caltrain-kotlin, Swift for
zouk, etc.). The working pattern that's proven reliable across all of them:

1. Claude reads the source and makes edits by inspection.
2. Claude describes what each change does and why.
3. The user runs the relevant build/test command on their own Mac and confirms.

This means Claude can work effectively on any stack without a per-repo
`docs/COWORK.md` just to document the toolchain gap — the gap is universal and
handled the same way everywhere. A project only needs its own `docs/COWORK.md`
for things that are actually specific to it: design conventions, past decisions,
known gotchas in the code.

When picking up a project cold, reading the repo's own `docs/COWORK.md` (if
present), then `README.md`, then the key source files is enough to get oriented
before making any changes.

## Go version policy: target current Go, don't preserve legacy compatibility

When a `go.mod`'s `go` directive needs bumping to compile a real feature
(generics, `t.Context()`, whatever's next), bump it to what that feature
actually needs and move on -- don't add build tags, reflection fallbacks,
or any other compatibility shim to keep working on an older toolchain.
Upgrading Go itself is low-friction for anyone consuming these projects;
contorting the code to dodge that upgrade is the "odd thing" worth
avoiding, not the version bump. `spec`'s fork bumping from `go 1.13` to
`go 1.24` for `Var[T]`/`it.Context()`, and `expect`'s own `go.mod` getting
auto-bumped to `go 1.24` by `go mod tidy` to satisfy that dependency, are
both fine as-is -- no need to chase a lower floor for either.

## Verification commands: prefer Makefile targets

When a repo has a `Makefile` with `lint`/`test`/`check` targets (the
`humane`/`humane-ruby`/`humane-swift` family all do, one Makefile per
language wrapping that language's own toolchain), hand off `make
build`/`make test`/`make lint`/`make check` in verification command blocks
rather than the raw underlying commands (`go test`/`ginkgo-fd`, `bundle
exec rspec`, `swift test`) -- `test`/`lint` are always verbose (the
per-example breakdown), `check` is terse (silent on success, full log on
any failure), matching across all three languages even though the literal
commands underneath differ. Only fall back to the raw command directly if
a repo has no Makefile, or the specific raw form itself is what's being
discussed (e.g. diagnosing why one particular `swift test` flag matters).

## Command-line first, GUI steps spelled out in full

Woodie's default is command-line tools over GUI apps wherever a CLI path
exists -- the next-caltrain-kotlin/next-caltrain-swift `sim.sh`/`Makefile`
cleanup (merging scripts, adding `lint`/`test`/`check` targets, making the
default simulator/emulator configurable) is a good example of the shape he
likes: a small number of scriptable entry points instead of remembering IDE
menus. He's also explicit that he doesn't have Xcode's GUI memorized ("no
clue what happens in Xcode").

Some steps genuinely have no CLI path, though -- `xcrun altool` is
deprecated, and archiving/uploading an iOS build only works through Xcode's
Organizer and the Distribute App wizard (see next-caltrain-swift's
`docs/RELEASE.md`). For steps like this:

- Don't assume familiarity with the app's menus/wizards -- spell out the
  exact menu names and button labels, not a high-level "then archive and
  upload it."
- Offer a choice between an interactive walkthrough (computer-use teach
  mode) and a plain-text explanation, per Cowork's teach-mode convention --
  but expect plain-text to be the pick; that's what he's chosen every time
  so far.
- Confirm each step via a screenshot before describing the next one, rather
  than dumping the whole sequence up front. App Store Connect's UI shifts
  around occasionally, and a screenshot confirms which exact screen he
  actually landed on before the next instruction is given.
- Once a walkthrough proves out for a given task, fold the concrete
  click-by-click steps into that project's own runbook (e.g.
  `docs/RELEASE.md`) so the next release doesn't need the whole
  conversation re-derived from scratch -- see the Archive/Distribute
  section there for the version this produced.

## Typos and unclear input

The user often hits enter before catching typos. Read messages charitably and
proceed on best-guess intent for small or obvious errors. For cases where a
typo could meaningfully change direction — "not" vs "now", "remove" vs "move",
anything where the wrong interpretation would send a session down the wrong path
— stop and ask before diving in.

## Test structure

Tests should be structured hierarchically so the output reads like
specification documentation in RSpec `-fd` / Quick-Nimble style. The structure
should make it easy to add new cases inside an existing context rather than
requiring new top-level blocks. BDD frameworks that don't expose this hierarchy
in their output are missing the point.

Each `context` establishes one concrete scenario -- via `beforeEach` (or a
`let`/`var` it sets up) -- so that every `it` nested under it can just state
what's true once that scenario holds. An `it` should never compute or derive
the scenario itself (e.g. `let fifteenSecondsLater =
downloadedAt.addingTimeInterval(15)` inside the `it` body): if a value only
exists to set up the situation the test is about, it belongs in the
enclosing `context`'s `beforeEach`, not buried in one `it`. This is what
actually makes "add new cases inside an existing context" possible -- a
second `it` can assert something else true under that same already-built
scenario without re-deriving it. When an `it` is doing its own setup work,
that's a sign the setup wants to become its own named `context` first, with
the assertion(s) following as `it`s underneath it.

Code should be organized in modules or classes so that units can be tested in
isolation, without going through web, mail, or other external interfaces. If
a piece of code can't be tested without hitting an external interface, that's
a signal to refactor, not to write an integration test.

In Go specifically, never put a literal `/` inside a `describe`/`context`/
`it` name when using `spec` (or plain `t.Run`). `spec`'s default flat mode
joins nested names with `/`, `go test -v` uses `/` as the real subtest
hierarchy separator, and `gorderly` rebuilds its tree by splitting on `/` --
a literal slash in a name (e.g. naming a block after an HTTP route, `"GET
/download/{filename}"`) is indistinguishable from those real separators and
silently produces empty or misnested tree nodes. Found and fixed for real
in `lambada`'s `cmd/lambada-web/main_test.go` -- see its `docs/COWORK.md`.
Write route-shaped names without the slash instead (`"GET download by
filename"`, not `"GET /download/{filename}"`).

## Comments

No repo in this account should carry multi-line comment blocks in source --
not `///` doc-comment paragraphs, not stacked `//`/`#` notes. That's a hard
rule, not a style preference: if a comment needs more than one line, it
belongs in that repo's `docs/COMMENTS.md`, not in the file.

Do not write "novels" above methods or inline. Long comments become noise
that obscures the basic flow, and they go stale. Default to zero comments
per method/fixture/test case, not one. A well-named method, variable, or
`it`/`context` description often makes a comment redundant on its own -- if
the comment would just restate what the name already says, skip it. This
applies per-instance, not just in aggregate: one line above every method in
a file is still "a ton of comments" even though each individual line looks
small next to the "novel" it's not writing.

Reach for a comment only when something is genuinely non-obvious from the
name and surrounding code alone -- and when you do, keep it to one
self-contained line at the exact spot it's needed (a real gotcha: a subtle
ordering requirement, a workaround for a library bug, a non-obvious
invariant). The line doesn't need to cite a doc by name -- if a companion
doc exists, treat it as expected reading alongside the code, the same way
each repo's own `docs/COWORK.md` already is, rather than pointing to it
from every single comment.

Decision history, rejected alternatives, and longer rationale belong in
docs, not in code comments. When that material adds up enough that
one-liners aren't enough on their own (or when retrofitting a file that
already has long-comment debt), pull it into a `docs/COMMENTS.md`,
organized by file and then by the type/property/function each note is
about -- see zouk's `docs/COWORK.md` ("Comment convention") for the pattern
this was first established with. Retrofitting existing long comments is a
comment-only edit (no behavior change): catalog every comment in the file,
extract it into `docs/COMMENTS.md`, then strip the source down to at most
one line per spot. A stale comment is worse than no comment, so keep code
comments and docs in sync when either changes.

**Narrative vs. real gotchas.** The one-line default above is a proxy for a
sharper distinction, not the actual rule. Claude's own drafting habit tends
toward narrative -- citing which other repo a pattern came from, restating
how a design decision was reached, name-checking a doc section -- and that
kind of content isn't helpful sitting next to the code, one line or ten;
it belongs in `docs/COWORK.md` if it's worth keeping at all, or nowhere,
not in a comment and not deferred to `docs/COMMENTS.md` either just because
it got long. A real gotcha is different: something that would silently
break, regress, or mislead a future maintainer if the comment weren't
there -- a subtle ordering requirement, why a test case that looks
redundant with its neighbors actually isn't, a workaround for a library
bug. That's worth a few honest lines directly at the spot, if that's what
it actually takes to state the risk clearly -- moving it to
`docs/COMMENTS.md` for the sake of hitting one line is worse, not better,
if the result is a comment that just points at a doc instead of saying the
thing. Concrete case: a kwick dogfood test's comment first cited
`docs/COWORK.md`'s "Scope for v1" and mirrored zouk's `ScanClientSpec` --
that's the narrative version. Cut down to "the only case here that
actually suspends, rather than just compiling against the suspend
signature -- delete this and suspend support goes back to being
unverified," it's a few lines, no doc pointer, and states the one thing a
future maintainer actually needs to not accidentally regress.

**Exception: mocking and stubbing.** A test double (a struct embedding a
real interface, then overriding specific methods to intercept them -- the
`spyT` pattern in `expect`) is worth breaking the one-line rule for. Go has
no built-in mocking, the embed-then-override mechanism isn't obvious on
sight, and getting it subtly wrong (calling a method that isn't overridden,
assuming the embedded value is non-nil) is an easy mistake. Write a real
comment at the point of use, wrapped at ~80 columns, explaining what the
double does and how the mechanism works for someone seeing it cold. This
is still about the current mechanism, not history -- why the technique was
chosen over an alternative, or how the code evolved to look this way,
still belongs in `docs/COWORK.md`, not the comment.

Simple substitutions get the same treatment, just in one line instead of a
paragraph: swapping a package-level var for `t.TempDir()` (standing in for
a real configured directory) is a stub too, even though the mechanism is
trivial. Name it as such right at the call site --
`attachmentDir = t.TempDir() // stub implementation` (`lambada`'s
`attachments_test.go`, `main_test.go`, `scanfiles_test.go`) -- so a reader
doesn't mistake it for arbitrary fixture setup. The rule is the same either
way: if a value is standing in for something real, say so; the only thing
that changes with complexity is one line versus several.

## Prose: never start a sentence lowercase

Woodie hates a sentence that starts with a lowercase word. Project names
stay lowercase to match their real package names (`expect`, `spec`,
`gorderly`, lambada), and code identifiers keep their own case, but at the
start of a sentence both read like a typo: "`expect` is a matcher
library...", "lambada serves the scans...", "`justBeforeEach` runs after
every `beforeEach`...". Rephrase so the first word is capitalized English,
rather than capitalizing the name or dropping its backticks or link:

- Put a capitalized noun in front of the name: "The [lambada scan
  server](https://github.com/woodie/lambada) serves the scans...", "The
  `lambada` program is a small mail server", "The nginx web server serves
  the folder".
- Or lead with a short clause: "With `expect`, you get...", "Since
  `kwick` is only ever called from spec files, ...", "Because
  `justBeforeEach` runs after every `beforeEach`, ...", "Here, `#divide`
  sets default inputs...".
- Bold bullet labels count as the start of a sentence too:
  "**The nginx web server** serves..." rather than "**nginx** serves...".
- App names that are capitalized as products (Zouk, Huck) are fine as
  they are.

Applies everywhere Woodie's prose is read: READMEs, `docs/`, COWORK files,
site copy (`netpress`'s `data.js` blurbs) and blog outlines. Headers are
fine either way (e.g. "### `expect`'s matcher list").

## Code style

Match the spirit and best practices of the existing code — don't impose new
patterns. If an optimization or refactor could impact maintainability, ask
explicitly rather than just doing it. The goal is code the user can read and
maintain, not code that showcases what Claude finds elegant.
