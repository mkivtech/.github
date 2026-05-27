# Issue title convention

All issues across mkivtech repos follow one pattern:

```
[TYPE] (scope) Short imperative description
```

## Components

### `[TYPE]` — required, uppercase, square brackets

Always one of:

| Tag | Template | Use for |
|---|---|---|
| `[BUG]` | bug_report.md | Something is not working as expected |
| `[EPIC]` | feature_request.md | A significant new capability that will be broken into user stories |
| `[TECH]` | technical_task.md | Engineering work with no direct user-facing outcome (infrastructure, refactoring, spike) |
| `[STORY]` | user_story.md | A deliverable unit of value from a user's perspective |

The four templates auto-populate this prefix when you start a new issue from the GitHub UI.

### `(scope)` — optional but encouraged

A short component, module, or area indicator in parentheses. Lowercase, kebab-case.

Examples: `(wallpaper)`, `(knox)`, `(settings)`, `(ci)`, `(docs)`, `(provisioning)`, `(spike)`

When to include it:
- Multi-module repos where the title alone doesn't tell you which area the issue touches
- Cross-cutting issues where naming the primary area helps triage

When to omit it:
- Genuinely repo-wide work that touches everything
- Tiny repos where every issue is "the app"

Borrowed from the Conventional Commits ecosystem (`feat(parser): add array support`). Familiar to anyone who has worked with conventional commits, semantic-release, or modern monorepo tooling.

### Short imperative description

- Imperative mood ("Add", "Fix", "Migrate") not past tense ("Added", "Fixed")
- No trailing period
- 2 to 8 words is the sweet spot
- Total title length 60 characters maximum to stay within email-subject-friendly width

## Examples

### Good

```
[BUG] (wallpaper) Renders wrong classification on lock screen
[BUG] (knox) License callback fires twice on activation
[EPIC] (provisioning) Bulk-enrol devices from CSV
[TECH] (build) Migrate Gradle to version catalogs
[TECH] (spike) Investigate AIDL access to IDeviceInfo.getSerialNumber
[STORY] (wallpaper) Operator can preview classification before deploy
[STORY] (provisioning) Field tech can resume an interrupted enrolment
```

### Bad

| Title | Why it's bad |
|---|---|
| `Wallpaper broken` | No prefix, no scope, no specifics |
| `[BUG] The app crashed when I tapped a thing.` | Trailing period, vague description |
| `[BUG] (Wallpaper) (Classification) (LockScreen) Multiple scopes confuse readers` | One scope only, pick the primary area |
| `[EPIC] Add stuff` | No scope, no capability statement |
| `[TECH] Refactor` | No scope, no verb-object |
| `[STORY] As an operator, I want to preview the classification on the wallpaper before deploying it so that I don't push the wrong marking` | 145 chars, unreadable in list view. The "As a / I want / so that" Connextra format goes in the body, not the title |

## Specifically on `[STORY]` titles

The user_story template body requires the full Connextra format (`As a [role], I want [goal], so that [benefit]`). The title carries a declarative compression of the same idea using the `<role> can <action>` pattern. Both shapes are present in the issue, but each lives where it's most useful:

- **Title**: short, scannable, fits in the GitHub list view and email subjects
- **Body**: full Connextra triple plus acceptance criteria plus story points

This split is the recommended practice per Mountain Goat Software, the Agile Alliance, and Crisp ("As a, I want, So that Considered Harmful"). Connextra in titles produces titles too long to read in any list view.

## Migration policy

The new convention applies to **issues filed from today**. Existing issues with non-conforming titles are not bulk-retitled. The cost (notification spam, broken in-body references, cross-repo link rot) exceeds the cosmetic benefit. Existing issues live out their lifecycle with their current titles.

Case-by-case retitling of a high-traffic existing epic is acceptable when the new title materially helps triage; do it with a comment explaining the change.

## Enforcement (deferred)

A GitHub Action regex enforcer can be added later once the convention has been in routine use for a sprint or two. The pattern would be:

```
^\[(BUG|EPIC|TECH|STORY)\]( \([a-z0-9-]+\))? \S.+$
```

Not adding this now. Premature automation creates more friction than it removes; let the convention bed in through normal practice first.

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
| GitHub Docs | Recommends `[Type]:` style prefix in template `title:` field |

Kubernetes, VS Code, and Rails drop bracket prefixes because they have rich label automation (CODEOWNERS, SIG bots, area routing). mkivtech is a smaller org without that automation today, so the visible bracket prefix earns its space in email subjects and the GitHub mobile list view. Revisit when the team grows past ~15 active contributors.
