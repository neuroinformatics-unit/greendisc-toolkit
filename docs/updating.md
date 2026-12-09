# Updating the toolkit

Your repository is a copy of the toolkit template, with no link back to it. Most of the toolkit's logic lives in its shared actions, which your workflows use at pinned versions, so most updates are new versions of those actions.

> [!NOTE]
> Most updates arrive by themselves, as Dependabot pull requests to review and merge. Nothing else needs regular attention.

## Action versions

Dependabot (`.github/dependabot.yml`) opens one pull request a month updating the workflows' pinned versions of the actions they use: GitHub's, pinned to commit SHAs, and the toolkit's own, pinned to release tags. It waits a week after a release before proposing it.

## Template changes

Occasionally the template changes in a way you may want too, such as a record form if/when Green DiSC updates its criteria, or a workflow after an action's inputs change. Records are read by their column headers, so existing records keep working until you update a form.

The template is versioned: each [release](https://github.com/neuroinformatics-unit/greendisc-toolkit/releases) (`v0.1.0`, `v0.2.0`, …) has notes saying what changed and whether you need to do anything. `VERSION` holds the release your repository was created from or last updated to: the notes of every later release are new to you.

In a clone of your repository, add the template as a remote once:

```sh
git remote add template https://github.com/neuroinformatics-unit/greendisc-toolkit.git
```

Then, each time:

```sh
git switch main && git pull                    # start from your latest main
git fetch template --tags                      # get the template's releases
git switch -c update-toolkit-v0.2.0            # a new branch for the update
git merge v0.2.0 --allow-unrelated-histories   # merge in the release (here v0.2.0, or template/main for the latest version)
```

The merge keeps your changes and adds the template's. Resolve any merge conflicts and commit, then push the branch, open a pull request and merge it with **Create a merge commit** (not squash or rebase), so the next update starts from this one.

> [!NOTE]
> **The first time you update**, every file your group has changed, such as `README.md`, `config.yml` and the guides, conflicts, because your repository doesn't share history with the template yet. Resolve them as usual; for those files, that usually means keeping your version. `VERSION` conflicts too: take the template's. Later updates only conflict where you and the template changed the same lines.
