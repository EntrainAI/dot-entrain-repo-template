# .entrain

This organization's Entrain repository: the gates Entrain reviews its pull
requests under, and the agent context (skills and instructions) its sandboxes
load. It is flat: its root is the organization's scope and `teams/<key>/`
each team's. Entrain still reads a team's directory at `projects/<key>/`, the
earlier name, but never both for one key: a key under both roots is an error
until one is removed.

- `gates/` (and `attributes/`, `review/`) at the root holds the organization's
  gates, which apply to pull requests into the default branch in its repositories.
- `classifiers/` at the root holds the organization's classifiers: the
  questions a decision model answers, such as `finding-kind.yaml`, the kinds
  Entrain tags each agent finding with for review analytics. Edit its kinds
  to fit your organization. A classifier is asked with the model its file
  names (`model: <provider>/<model-id>`), else the organization's default
  classifier model in Settings › Preferences; with neither, nothing is asked.
- `teams/<key>/gates/` holds a team's gates, which apply to the pull
  requests its sessions contribute to in its repositories, on the default branch.
- `.entrain/gates/` holds this repository's own gates, like any repository's:
  they apply to pull requests into the default branch in this repository alone.
- `AGENTS.md`, `skills/` and `prompts/` at each scope carry the agent context
  loaded in sandboxes.

In each scope with gates or attributes (the root, `teams/<key>/` or `.entrain/`),
put `version: entrain.dev/v1alpha3` in `spec.yaml`. Each scope selects its own
version. Gates use `action: merge` and gate the default branch unless they list
other `branches` explicitly.

When upgrading a scope from v1alpha2, change its `spec.yaml` and selectors together.
Use `session.team.name` instead of `session.project.name`, and
`session.team.workSettings.key` instead of `session.project.key`.
Check attributes and overrides as well as gates.

`gates/selector-inputs.yaml` asks for a person on any change to what gates read about a path:
a `.gitattributes` value, a file's code owners, or an integration's field. `.gitattributes` and
CODEOWNERS files themselves are no longer path-gated. Narrow it in a gate of your own, for example
`match: field == 'gitattributes.linguist-generated' && after == 'true'`. To keep a person on every
`.gitattributes` edit, for its effects outside Entrain such as LFS and line endings, add your own
path gate.

Entrain no longer reads v1alpha1. When migrating from it, also move `rules/`
to `gates/` and use `scope: fileChange` and `sides.exists(…)`/`sides.all(…)`
for a file change's paths and attributes. Write
`reviewers: [people]` (any person, the author included) rather than `[pr.author]`
or `[members]`, `.username` rather than `.login`, and `commit.action.actor`
(who made the commit) rather than `commit.author`.

Migrating from the earlier nested layout: move the organization's
`.entrain/gates/` to `gates/` (and the other scope directories alike), and each
`projects/<key>/.entrain/gates/` to `teams/<key>/gates/`. Leave a repository
scope only in `.entrain/` if this repository needs gates of its own.

The organization repository is flat so that its own `.entrain/` can be a
repository scope like any other repository's
([org trees in sandboxes](https://github.com/EntrainAI/entrain-src/blob/main/docs/working/org-trees-in-sandboxes.md), decision 4).

Changing a gate is a pull request here, reviewed under these gates.
`gate-changes` is locked: a change to a gate, an attribute, or `spec.yaml`
needs a person's approval, the author's included.
A push dismisses it only for the files it changes (`dismiss: on-change`, the default): an approval
counts for each file a later push left as approved.
It applies in every repository, so it covers only `.entrain/` there;
this repository's own `shared-gate-changes` asks the same for the organization's
and teams' gates here.

Keep the default branch protected, requiring a pull request and the
`entrain/gates` check, so that no direct push changes every repository's gates
unreviewed.
