# **Goal**

Add a restricted link check to any Sphinx project: only URLs that are new or changed relative to the base branch are checked. The existing `make linkcheck` command is unchanged and checks all links.
The tool follows the Canonical Sphinx Stack model: a pip package with a Sphinx extension and a collection helper, and a Makefile target that ties them together.

# **User experience**

## **Commands**

| Command               | What it does                                                                                                                               |
| :-------------------- | :----------------------------------------------------------------------------------------------------------------------------------------- |
| `make linkcheck`      | Unchanged. Checks every external link.                                                                                                     |
| `make linkcheck-diff` | Checks only URLs that are new or changed relative to the base branch. Collects a baseline automatically on first use for a given base SHA. |

## **What make linkcheck-diff does**

The make target runs two phases in sequence:

1. **Ensure baseline.** The target calls the collection helper, which resolves the head SHA of the base branch and checks the cache. On a hit, the cached baseline is used. On a miss, the helper runs an isolated build of the base branch to collect its URLs and records the baseline.
2. **Run the linkcheck build.** A normal `sphinx-build -b linkcheck` run, plus `-D linkcheck_diff_baseline=<path>`. The extension adds every baseline URL to `linkcheck_ignore`, so only URLs outside the baseline are checked.

If there are no new URLs, the command makes no linkcheck HTTP requests. Sphinx still parses the docs and resolves intersphinx before the linkcheck phase runs.

## **What "new or changed" means**

A URL is checked if the current build discovers it and the baseline does not contain it. This catches:

- A brand-new link added to a doc or a Python docstring.
- An existing link whose URL was changed. The old URL is in the baseline, the new one is not.

The baseline build runs the base branch's own `conf.py` and source code in an isolated environment, so it discovers docstring URLs as they are on the base branch. Docstring URL changes are diffed the same as doc URL changes.

## **What is not checked**

- **Unchanged URLs** — those in the baseline. They exist on the base branch, so they are not new.
- **URLs un-ignored by a `linkcheck_ignore` change** — the baseline is a collection artifact, not a checking one: the collector overrides `linkcheck_ignore` so `output.json` records every URI the base branch references, including ignored ones. Removing an ignore entry therefore doesn't surface the URLs it used to cover — they're in the baseline. The removal takes effect for URLs introduced after the change lands: a new URL matching the removed entry is not in the baseline and no longer ignored, so it's checked. Adding an entry is immediate in both directions: matching URLs stop being checked, and the baseline is unaffected. The scheduled full `linkcheck` is the instrument for verifying URLs that a removal un-ignores; that's a rot question, not an introduction question.
- **Stale URLs** — a URL that has rotted since it was added is in the baseline, so it is not rechecked. Catching rot is a different problem from catching introduction, and it needs a different job, not a different gate. `make linkcheck` checks everything; schedule it if you want rot caught.
- **Intersphinx links** — these are resolved at build time from remote inventory files, and the resolved URLs are discovered like any other URL, so they appear in the baseline and are ignored in the diff. An unresolvable intersphinx reference is a Sphinx warning, not a linkcheck result.

## **Failure behavior**

If a step fails, `make linkcheck-diff` fails with a clear error. It never silently falls back to a full check.

- **The fetch fails** (for example, you are offline): the helper prints a warning and continues with the SHA from the last successful fetch. A baseline cached for that SHA is still used.
- **The base branch cannot be resolved** (no remote matches `github_url`, or the ref was never fetched): the helper errors out.
- **The baseline collection build fails** (broken `conf.py` on the base branch, dependencies that no longer install): the error propagates. There are no retries or workarounds.
- **The base branch contains broken links**: not a failure. The linkcheck build records every URI in `output.json` even when it exits nonzero, so the base branch's own broken links don't prevent collection.

# **Sphinx extension (baseline filter)**

```py
app.add_config_value("linkcheck_diff_baseline", "", "linkcheck", (str,))
```

The extension knows one thing: the baseline path. It never learns where the file came from, so you can feed it a baseline from anywhere.

The extension is dormant unless you run the linkcheck builder with the config value set: `make html` and `make linkcheck` are unaffected. In a linkcheck build with a baseline set, it loads the JSON, checks its shape, and appends each baseline URI to `linkcheck_ignore` as an anchored, escaped pattern. Invalid baseline data fails the build with an error naming the path.

Existing `linkcheck_ignore` entries in `conf.py` are preserved — the extension appends, never replaces.

# **Collection helper**

The helper is `sphinx_stack_baseline(sphinx_opts='')`, exported from the package root and defined in `sphinx_linkcheck_diff/sphinx_stack_baseline.py`. The Makefile runs it with `python -m sphinx_linkcheck_diff`, which reports a failure as a single `linkcheck-diff:` line instead of a traceback. It resolves the docs directory and cache location from its working directory, so no paths are needed in the standard setup. It prints the baseline path to stdout and returns it. The Makefile captures the printed path.

The `sphinx_opts` argument carries the project's `SPHINX_OPTS` value. The helper forwards it to `make linkcheck` inside the worktree, so the collect build runs under the same settings as the project's real build.

The helper reads `github_url` and `repo_branch` (or the older `repo_default_branch`) from `html_context` in the docs `conf.py`, finds the git remote matching `github_url`, fetches it, and resolves the base head SHA from the remote-tracking ref. Warnings go to stderr, leaving stdout to the baseline path.

## **Prerequisites**

The helper needs a git remote matching `github_url`. `github_url` names the repo the docs describe, which is your upstream when you work from a fork. Add the remote with `git remote add upstream https://github.com/<org>/<project>`.

If the remote is missing, `make linkcheck-diff` fails. The error lists the configured remotes and names both remedies: correct `github_url` in `conf.py`, or add a matching remote.

The helper fetches the remote on every run, so the base SHA is the newest commit the remote has. The fetch is best-effort: on a timeout or a network failure it warns on stderr and continues with the remote-tracking ref from the last successful fetch. The baseline is then keyed to a slightly older base, which is preferable to failing the check on a network blip. A first run with no successful fetch on record has no tracking ref to fall back to, so it fails; the failure is the raw `git rev-parse` error rather than the helper's own message. In CI the checkout step has already fetched, so the fallback always has a ref.

`github_url` is a customer-facing Stack setting, not one the collector owns: the theme renders it as the header's GitHub link and builds the edit-this-page and report-issue links from it. The collector reads it because the repo it names is the repo the baseline comes from, and the two meanings coincide in every real case. A project that wants the collector to target a different repo than the reader-facing link can vendor the policy module and swap the `setting` call. If that proves too limiting, the fallback is a custom-named setting with `github_url` as its fallback — a knob to add when someone asks for it, not before.

## **Isolated baseline collection**

On a cache miss, the helper builds the base branch's docs in a temporary git worktree, using the project's own `make install` and `make linkcheck` targets. Your working tree is not touched, and customized install recipes work unchanged.

The collection build overrides `linkcheck_ignore` so that every URI the base branch references is recorded in `output.json`, including the ones the project's ignore list would skip. The baseline is a collection artifact — the complete URI set of the commit — not a checking one, so it stays independent of checking policy.

The two make steps have no timeout. This is deliberate: CI can impose its own job-level timeout. Only the fetch is time-bounded.

The install dominates the collection time. The Sphinx build itself is a small fraction of it.

# **Baseline cache**

Baselines live at `docs/_dev/.linkcheck-diff/baselines/<sha>.json`, one file per base SHA. The `_dev` directory already holds regenerable build caches such as `.doctrees`, and this follows that convention.
The Sphinx Stack's `docs/.gitignore` doesn't ignore `_dev` wholesale; it lists its caches one by one. That leaves `.linkcheck-diff` uncovered, so add `_dev/.linkcheck-diff/` to `docs/.gitignore` (step 4 of the adopt steps).
Neither `make clean-doc` nor `make clean` removes the directory by default. To match how the Stack's other `_dev` caches are cleaned, add `rm -rf $(DEV_DIR)/.linkcheck-diff` to the `clean-doc` target. Deleting it by hand is always safe — the next diff recollects.

Each baseline records its own SHA and collection time:

```json
{
  "base_sha": "a1b2c3d...",
  "collected_at": "2026-09-22T14:03:11+08:00",
  "uris": ["https://example.com/docs", "..."]
}
```

The SHA makes every entry self-describing: the file name, the `base_sha` field, and the base branch state always agree. The URI list is deduplicated and sorted, so re-collecting the same SHA reproduces the same URI list; `collected_at` records the time and differs between recollections.

# **Makefile target**

```
linkcheck-diff: install
	@export BASE_BRANCH; \
	BASELINE=$$(. $(DOCS_VENV); python3 -m sphinx_linkcheck_diff '$(SPHINX_OPTS)') || exit 1; \
	test -z "$$BASELINE" && exit 0; \
	. $(DOCS_VENV); $(SPHINX_BUILD) -b linkcheck "$(DOCS_SOURCEDIR)" "$(DOCS_BUILDDIR)" $(SPHINX_OPTS) -D linkcheck_diff_baseline="$$BASELINE" || { grep --color -F "[broken]" "$(DOCS_BUILDDIR)/output.txt"; exit 1; }
```

The target differs from `linkcheck` only in the `export BASE_BRANCH` line, the baseline step, and the `-D` flag. It does not pass `-q`: the per-URL output is the point of the command.

When HEAD is the base branch tip, the helper prints nothing and exits 0, and the recipe stops before Sphinx runs: the diff is empty by definition, so there is nothing to check. This makes `make linkcheck-diff` a guaranteed no-op on the base branch, including in a CI run on a push to main. Uncommitted changes on the base branch are not checked; you need to be on a branch.

The recipe exports `BASE_BRANCH` into the helper's environment. The helper reads it and falls back to `repo_branch` (or the older `repo_default_branch`) when it's unset or empty, so which branch is the base is the author's intent: `make linkcheck-diff` uses the default branch, and `make linkcheck-diff BASE_BRANCH=1.19-maintenance` collects a maintenance branch's baseline instead. The cache is keyed by SHA, so a repository's default- and maintenance-branch baselines coexist without invalidating each other.

If the helper fails, it prints one `linkcheck-diff:` line and exits nonzero, which stops the recipe before Sphinx runs.

# **Implementation and packaging**

The pip package is `sphinx-linkcheck-diff`, listed in `docs/requirements.txt`. It ships three modules:

- `sphinx_linkcheck_diff._extension` — the extension, registered as `sphinx_linkcheck_diff`.
- `sphinx_linkcheck_diff.baseline` — the library: the git and JSON plumbing (repo root, `conf.py` execution, remote matching, fetch and fallback, worktree, `output.json` parsing, cache, baseline reading and writing), including the collection driver `collect`, which carries the Stack's defaults (`make install`, `make linkcheck`, `_build/output.json`).
- `sphinx_linkcheck_diff.sphinx_stack_baseline` — the policy module: the entry point and the `html_context` values it requires, exported from the package root as `sphinx_stack_baseline`.

The helper supports standard Sphinx Stack projects by default. If your project builds its docs differently, vendor the policy module: copy `sphinx_stack_baseline.py` into `docs/_dev/` and adapt its wiring. Swap the `html_context` values, or replace a `baseline.*` call with a call to a local function that fits the build. Then point the Makefile recipe at the copy instead of the installed module. The interface is the same: print the baseline path.

To adopt it in a project:

1. Add `sphinx-linkcheck-diff` to `docs/requirements.txt`.
2. Add `sphinx_linkcheck_diff` to the `extensions` list in `conf.py`.
3. Add the `linkcheck-diff` target to the `Makefile`, as shown above.
4. Add `_dev/.linkcheck-diff/` to `docs/.gitignore`.

# **CI caching**

PR checks must not pay the baseline cost on every run. The cache directory holds one small JSON file per base SHA, and the helper re-resolves the base SHA and validates the file name on every run. A stale entry is a miss followed by recollection, never a wrong baseline. No invalidation logic is needed.
The cache key determines the meaning of an entry. `baselines/<sha>.json` is the complete URI set of that commit, a fact about the commit itself, independent of who collected it or why. That property is what makes sharing safe. A run can inherit an entry from another scope and use it without trust questions, because the helper validates the file name against the base SHA it resolved itself. Anything derived from a baseline is computed per run and written outside the cache.
The workflow adds one step before `make linkcheck-diff`:

```
- uses: actions/cache@v4
  with:
    path: docs/_dev/.linkcheck-diff
    key: linkcheck-diff-${{ github.run_id }}
    restore-keys: |
      linkcheck-diff-
```

The key can't contain the base SHA, because the SHA isn't known until the run fetches. It doesn't need to be exact: `restore-keys` restores the branch's most recent cache directory, and the helper picks the `<sha>.json` file matching the current base out of it. If the base has moved, the file isn't there, so the run recollects and the post-step saves the updated directory.

Each PR populates its own cache. Re-runs and pushes to the branch reuse the baseline for as long as the base SHA stays put. A PR's first run collects, unless it inherits: when no cache entry exists in the PR's own scope, the cache action falls back to the default branch's scope, and a `linkcheck-diff-` entry saved there may hold the base SHA's baseline already. Whether one exists depends on whether the default branch's CI has run the target since the base SHA appeared.
Don't arrange for that inheritance. Running the target on the default branch just to warm the cache is extra machinery for a one-time saving per PR. On the default branch the target is a guaranteed no-op: HEAD is the base branch tip, so the helper stops before any baseline is used or collected, and no cache entry is saved. The inheritance is worth knowing about because it explains why a restore can never produce a wrong baseline, not because it's a pattern to build on.
