# Issue title convention

All issues across mkivtech repos follow one pattern:

```
[Type] (scope) Short imperative description
```

For how to choose and fill in a form, see [Using the issue forms](using-issue-templates.md).

## Components

### `[Type]`: required, square brackets, matches the issue type

The prefix is the name of the issue's GitHub **issue type**, written exactly as the type is named:

| Prefix | Issue type | Form | Use for |
|---|---|---|---|
| `[Bug]` | Bug | Bug report | Something is not working as expected |
| `[Feature]` | Feature | User story | A deliverable unit of user value |
| `[Task]` | Task | Technical task | Engineering work with no direct user-facing outcome (infrastructure, refactoring, spike, ops) |
| `[Epic]` | Epic | Epic | A significant outcome delivered through sub-issues |

Each form pre-fills the prefix and sets the issue type for you. If you create an issue another way
(blank issue, CLI, "Create sub-issue"), set the type in the issue sidebar and use the matching prefix.

### Why keep a prefix when the issue has a type?

The issue type is shown in the GitHub web interface, but not in notification email subjects. The
visible prefix still earns its space in email and in any list that shows only the title. Making the
prefix match the type name means there is one vocabulary, not two.

Revisit dropping the prefix once every new issue carries a type and the team relies on type
filters (`type:Bug`) rather than titles.

### `(scope)`: optional but encouraged

A short component, module or area in parentheses. Lowercase, kebab-case.

Examples: `(sync)`, `(settings)`, `(auth)`, `(ci)`, `(build)`, `(docs)`, `(spike)`

When to include it:
- Multi-module repos where the title alone doesn't tell you which area the issue touches
- Cross-cutting issues where naming the primary area helps triage

When to omit it:
- Genuinely repo-wide work that touches everything
- Tiny repos where every issue is "the app"

Borrowed from the Conventional Commits ecosystem (`feat(parser): add array support`). Familiar to
anyone who has worked with conventional commits, semantic-release, or modern monorepo tooling.

### Short imperative description

- Imperative mood ("Add", "Fix", "Migrate") not past tense ("Added", "Fixed")
- No trailing period
- 2 to 8 words is the sweet spot
- Total title length 60 characters maximum to stay within email-subject-friendly width

## Examples

### Good

```
[Bug] (sync) Duplicate records after offline edit
[Bug] (auth) Session expires during long form entry
[Epic] (offline) Full offline mode with background sync
[Task] (build) Migrate Gradle to version catalogs
[Task] (spike) Evaluate on-device database options
[Feature] (reports) Manager can export a monthly summary
[Feature] (onboarding) New user can resume an interrupted setup
```

### Bad

| Title | Why it's bad |
|---|---|
| `Sync broken` | No prefix, no scope, no specifics |
| `[Bug] The app crashed when I tapped a thing.` | Trailing period, vague description |
| `[Bug] (Sync) (Offline) (Database) Multiple scopes confuse readers` | One scope only, pick the primary area |
| `[Epic] Add stuff` | No scope, no capability statement |
| `[Task] Refactor` | No scope, no verb-object |
| `[BUG] (sync) Duplicate records after offline edit` | Old upper-case prefix; use the type name `[Bug]` |
| `[Feature] As a manager, I want to export a monthly summary of activity so that I can report to the board without manual work` | Far too long for any list view. The "As a / I want / so that" Connextra format goes in the body, not the title |

## User stories: title vs body

The User story form asks for the full Connextra format in the body (`As a [role], I want [goal],
so that [benefit]`). The title carries a declarative compression of the same idea using the
`<role> can <action>` pattern. Both shapes are present in the issue, each where it is most useful:

- **Title**: short, scannable, fits in the GitHub list view and email subjects
- **Body**: full Connextra triple plus acceptance criteria and Definition of Done

This split is the recommended practice per Mountain Goat Software, the Agile Alliance, and Crisp
("As a, I want, So that Considered Harmful"). Connextra in titles produces titles too long to read in
any list view.

## Migration policy

The convention applies to **issues filed from the date it changes**. Existing issues with
non-conforming titles, including the earlier upper-case prefixes (`[BUG]`, `[EPIC]`, `[TECH]`,
`[STORY]`), are not bulk-retitled. The cost (notification spam, broken in-body references,
cross-repo link rot) exceeds the cosmetic benefit. Existing issues live out their lifecycle with
their current titles.

Case-by-case retitling of a high-traffic existing epic is acceptable when the new title materially
helps triage; do it with a comment explaining the change.

Setting the issue **type** on an existing issue does not send title-change noise and is encouraged
when you touch an issue anyway.

## Enforcement (deferred)

A GitHub Action regex enforcer can be added later once the convention has been in routine use for a
sprint or two. The pattern would be:

```
^\[(Bug|Feature|Task|Epic)\]( \([a-z0-9-]+\))? \S.+$
```

Not adding this now. Premature automation creates more friction than it removes; let the convention
bed in through normal practice first.

## Why this shape

Research summary supporting the recommendation:

| Source | Position |
|---|---|
| DSDM Agile Project Framework | No prescriptive title format; team-local choice |
| Scrum.org | No mandated format; consistency matters more than shape |
| Mountain Goat Software | Connextra belongs in body, not title |
| Crisp blog (David Evans) | Connextra-in-title considered harmful; declarative title preferred |
| Agile Alliance | User Story Template is a body convention, not a title format |
| Atlassian community / The Jira Guy | Short `[scope] verb-object` is the real-world consensus |
| Conventional Commits v1.0.0 | `type(scope): description` shape; widely adopted |
| GitHub Docs | Templates can pre-fill a `title` prefix and set an issue `type` |

Large open-source projects such as Kubernetes, VS Code and Rails drop bracket prefixes because they
have rich label automation (CODEOWNERS, bots, area routing). mkivtech is a smaller org without that
automation today, so the visible prefix earns its space in email subjects and the mobile list view.
Revisit when the team grows past about 15 active contributors.
