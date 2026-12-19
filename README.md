# sphinx-linkcheck-diff

Canonical's [Sphinx Stack](https://github.com/canonical/sphinx-stack) provides a link check command that uses the Sphinx `linkcheck` builder. This command checks every link in a project's docs, which can take _a long time_ and produce distracting failures. When you're working on a branch that only touches a few links, it's extremely wasteful to check every link.

sphinx-linkcheck-diff is an extension that enables the `linkcheck` builder to ignore a baseline of assumed-good links. The sphinx-linkcheck-diff package also provides a link "collector" that extracts a baseline from a project's main branch.

**Upshot:** You can use sphinx-linkcheck-diff to check only the links that changed on your development branch, giving you confidence that you didn't introduce any broken links.

## Basic usage

Once you've [set up your project](#project-setup) and are working on a dev branch, use the following command to check every link your branch introduced:

```
make -C docs linkcheck-diff
```

For advice about running this command in CI, see [Update GitHub workflows](#update-github-workflows).

> [!NOTE]
> If you cloned a fork of the project, your clone must have a Git remote that points at the upstream project. To create a Git remote:
>
> ```
> git remote add upstream https://github.com/<org>/<project>
> ```

`linkcheck-diff` checks a subset of the URLs that `linkcheck` checks. The commands have identical output formats and pass/fail behavior. `linkcheck_ignore` in `docs/conf.py` applies to both commands.

When you first run `linkcheck-diff` on your dev branch, the collector extracts a baseline from the main branch. The baseline is cached and reused on subsequent runs.

## Project setup

### Prerequisites

- Your project uses [Sphinx Stack](https://github.com/canonical/sphinx-stack) version 2.0 or later.
- `github_url` is set in `docs/conf.py`.

If your project doesn't meet these prerequisites, see [Customization](#customization).

### Add sphinx-linkcheck-diff to your project

1. Add `sphinx-linkcheck-diff` to `docs/requirements.txt`.

   While sphinx-linkcheck-diff is still in early development, add it as a Git dependency:

   ```
   sphinx-linkcheck-diff @ git+https://github.com/canonical/sphinx-linkcheck-diff@dda57409dfbb603a685a6cac89bc1c13178f2070
   ```

2. Add `sphinx_linkcheck_diff` to `extensions` in `docs/conf.py`.

   If your project uses Sphinx Stack version 3.0 or later, make sure that `repo_branch` in `html_context` is set to your project's main branch.

3. Add a `linkcheck-diff` target to `docs/Makefile`:

   ```Makefile
   linkcheck-diff: install
       @export BASE_BRANCH; \
       BASELINE=$$(. $(DOCS_VENV); python3 -m sphinx_linkcheck_diff '$(SPHINX_OPTS)') || exit 1; \
       test -z "$$BASELINE" && exit 0; \
       . $(DOCS_VENV); $(SPHINX_BUILD) -b linkcheck "$(DOCS_SOURCEDIR)" "$(DOCS_BUILDDIR)" $(SPHINX_OPTS) -D linkcheck_diff_baseline="$$BASELINE" || { grep --color -F "[broken]" "$(DOCS_BUILDDIR)/output.txt"; exit 1; }
   ```

   Remember to indent with tabs instead of spaces.

   Also extend the `clean-doc` target:

   ```Makefile
   clean-doc:
       ...
       rm -rf $(DEV_DIR)/.linkcheck-diff
   ```

4. Add `_dev/.linkcheck-diff/` to `docs/.gitignore`.

For example, see https://github.com/canonical/charmlint/pull/558.

### Update GitHub workflows

Our general recommendation is to run `linkcheck-diff` on PRs and `linkcheck` on a schedule.

1. Change `linkcheck` to `linkcheck-diff` in `.github/workflows/docs.yaml`.

   That workflow will run `linkcheck-diff` on PRs and pushes to your project's main branch. It's not worth complicating the workflow to exclude `linkcheck-diff` from pushes to main; `linkcheck-diff` is an immediate no-op when run on main.

2. Add a scheduled workflow that runs `linkcheck`.

For example, see https://github.com/canonical/charmlint/pull/558.

### Customization

It's possible to customize sphinx-linkcheck-diff to work with projects that don't meet the prerequisites. The typical customization patterns will be documented here as they emerge. In the meantime, please open an issue and describe your project.

## Community and support

[Report an issue](https://github.com/canonical/sphinx-linkcheck-diff/issues/new)

sphinx-linkcheck-diff is covered by the [Ubuntu Code of Conduct](https://ubuntu.com/community/ethos/code-of-conduct).

## License and copyright

sphinx-linkcheck-diff is released under the [GPL-3.0 license](LICENSE).

© 2026 Canonical Ltd.
