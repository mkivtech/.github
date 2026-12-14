# Using the issue forms

This guide explains how to raise, fill in, triage and organise issues with the organisation-wide
issue forms. It applies to every mkivtech repository that does not define its own issue templates.

Contents:

1. [Quick start](#1-quick-start)
2. [Which form to use](#2-which-form-to-use)
3. [The forms, field by field](#3-the-forms-field-by-field)
4. [What happens when you submit](#4-what-happens-when-you-submit)
5. [Triage checklist](#5-triage-checklist)
6. [Epics and sub-issues](#6-epics-and-sub-issues)
7. [Planning data lives in the project](#7-planning-data-lives-in-the-project)
8. [Priority, severity and labels](#8-priority-severity-and-labels)
9. [Pull requests and closing issues](#9-pull-requests-and-closing-issues)
10. [Finding issues](#10-finding-issues)
11. [Blank issues, the CLI and links](#11-blank-issues-the-cli-and-links)
12. [Good habits](#12-good-habits)

---

## 1. Quick start

1. In the repository, open **Issues → New issue**.
2. Pick the form that matches the work (see [section 2](#2-which-form-to-use)).
3. Replace `(scope)` in the pre-filled title with the area, then write a short imperative
   description. See the [issue title convention](issue-title-convention.md).
4. Fill in the fields. Fields marked as required are the minimum a reader needs.
5. Select **Create**. The issue type and a `needs-triage` label are set for you.

## 2. Which form to use

| If the issue is… | Use | Title prefix | Issue type |
|---|---|---|---|
| Something that used to work, or should work, and doesn't | **Bug report** | `[Bug]` | Bug |
| A slice of user-visible value one person can describe as "As a… I want… so that…" | **User story** | `[Feature]` | Feature |
| Engineering work users won't see directly: infrastructure, refactoring, CI, a spike, ops, docs | **Technical task** | `[Task]` | Task |
| A larger outcome that will take several stories, tasks or bugs to deliver | **Epic** | `[Epic]` | Epic |

Rules of thumb:

- **Bug or story?** If the behaviour was never specified, it is a story, not a bug.
- **Story or task?** If a user would notice the change, it is a story. If only engineers would, it
  is a task.
- **Story or epic?** If it will not fit in one iteration or needs several people, make it an epic
  and split the work into sub-issues.
- **Spike?** Use Technical task, choose **Spike / research**, and fill in the spike question and
  timebox. The output of a spike is a decision, not production code.

## 3. The forms, field by field

Text boxes accept Markdown, and you can drag in screenshots or files. Delete placeholder text you
don't need.

### Bug report

| Field | What to write |
|---|---|
| What happened? | What you saw, with the exact error message if there was one. |
| Expected behaviour | What should have happened instead. |
| Steps to reproduce | The shortest numbered list that shows the problem. |
| Environment | Platform and device model, OS and version, app or service version and build, how it was installed or deployed (store, managed install, sideloaded, debug build, server deployment), and the account, role or configuration used. Delete lines that don't apply. |
| Severity | The impact when it happens. This is not priority: a critical bug in a rarely used function may still be scheduled later. |
| Frequency | Always, often, sometimes, or once so far. |
| Screenshots, recordings or logs | Attach files or paste the relevant part of a log. |
| Possible cause | Optional. Any idea where the problem is. |
| Fix is done when | A pre-filled checklist. Edit it if the fix needs more. |
| Related issues | Optional. Link as `#123`. |

### User story

| Field | What to write |
|---|---|
| User story | The Connextra triple: **As a** role, **I want** goal, **so that** benefit. One role, one goal. |
| Suggested MoSCoW priority | Your suggestion. Triage confirms it and applies the label. |
| Why it matters | Optional. Who benefits and what changes for them. |
| Acceptance criteria | Given / When / Then statements that a tester can check, plus edge cases. |
| Definition of Done | A pre-filled checklist that applies to every story. Edit it only if this story needs more. |
| Out of scope | Optional, but it prevents scope creep. |
| Technical notes, risks and dependencies | Optional. Link blockers as `#123`. |

Title: `[Feature] (scope) <role> can <action>`, for example
`[Feature] (reports) Manager can export a monthly summary`.

### Technical task

The three main boxes are designed for short prose:

| Field | What to write |
|---|---|
| Kind of work | Infrastructure, refactor, spike / research, DevOps / CI, security, performance, tech debt, documentation, or other. |
| Background | Why this is needed now, and what it enables or unblocks. Assume the reader has no context. |
| Ask | What needs to be done. |
| Done when | How we will know it is finished. A sentence or two, or a short checklist. |
| Spike question / timebox | Spikes only: the question to answer and how long to spend. |
| Suggested MoSCoW priority | Your suggestion. Triage confirms it. |
| Risks, unknowns and dependencies | Optional. |

### Epic

| Field | What to write |
|---|---|
| Problem or opportunity | What is wrong or missing today, and for whom. |
| Outcome and proposed approach | What will be true when the epic is done, and the high-level approach. |
| Suggested MoSCoW priority | Your suggestion. |
| High-level acceptance criteria | How we will know the outcome is achieved. |
| Planned slices | Optional rough list. Each slice becomes a sub-issue (see [section 6](#6-epics-and-sub-issues)). |
| Out of scope | Optional. |
| Design, UX and technical considerations | Optional. |
| Dependencies and risks | Optional. Include any hard external deadline and the reason for it. |

## 4. What happens when you submit

- **Issue type** is set from the form: Bug, Feature, Task or Epic. You can change it in the sidebar.
- **Label** `needs-triage` is added, if that label exists in the repository. (Forms skip labels that
  don't exist in a repository.)
- **Body**: each field becomes a `### Heading` followed by your answer. Optional fields you left
  empty show as `_No response_`, which you can leave or delete.
- **Checklists** in the body become clickable task lists, so you can tick items off as work
  progresses.

> **Required fields are a guide in private repositories.** GitHub enforces required fields only in
> public repositories. In private repositories a form can be submitted with required fields empty,
> so triage checks that the essentials are there.

## 5. Triage checklist

Whoever triages new issues (look for `label:needs-triage`):

1. **Type**: confirm the issue type matches the work, and the title prefix matches the type.
2. **Completeness**: the required fields are filled in. If not, ask the reporter in a comment.
3. **Priority**: apply one MoSCoW label (`must-have`, `should-have`, `could-have`, `wont-have`).
4. **Severity** (bugs only): apply the matching severity label.
5. **Parent**: if the work belongs to an epic, add it as a sub-issue of that epic.
6. **Project**: make sure the issue is in the team's project, then set Status and the planning
   fields (see [section 7](#7-planning-data-lives-in-the-project)).
7. Remove `needs-triage`.

## 6. Epics and sub-issues

Epics use GitHub's native **sub-issues** rather than a checklist of links. The epic shows a
progress bar, and each sub-issue shows its parent.

**Add work to an epic:**

- Open the epic. Under **Sub-issues**, select **Create sub-issue** to file a new child issue (you can
  set its type, labels, assignees and project in the dialog), or **Add existing issue** to attach
  one that already exists.
- From the child's side, set **Parent issue** in its sidebar.
- From the command line:

  ```sh
  gh issue create --title "[Feature] (scope) …" --body "…" --parent 42   # new child of #42
  gh issue edit 42 --add-sub-issue 57                                    # attach existing #57
  gh issue edit 57 --remove-parent                                       # detach #57
  ```

**Good to know:**

- Sub-issues can come from other repositories in the organisation.
- A parent can have up to 100 sub-issues, nested up to eight levels. Two levels (epic → story or
  task) is usually enough.
- Issue forms cannot set a parent. Link the parent after filing, or use **Create sub-issue** from
  the epic.
- In a project, enable the **Parent issue** and **Sub-issue progress** fields (under hidden fields)
  to group items by epic and see progress in table views.

## 7. Planning data lives in the project

Estimates, sizes, iterations and dates are **not** asked for in the issue body. They live in the
team's GitHub Project, where they can be sorted, filtered, charted and changed without editing the
issue text.

Typical project fields:

| Field | Use |
|---|---|
| Status | Backlog → Ready → In progress → In review → Done |
| Size | T-shirt size, XS to XL |
| Estimate | A number, if the team estimates in points or hours |
| Start date / Target date | Planned start and finish; use Target date for hard deadlines |
| Parent issue / Sub-issue progress | Built-in fields for epics |

Each repository's project can use the **Auto-add to project** workflow so new issues land in the
project without anyone remembering to add them.

## 8. Priority, severity and labels

Two separate questions, two separate scales:

- **Priority: when will we do it?** Use MoSCoW labels: `must-have`, `should-have`, `could-have`,
  `wont-have` (won't have *this time*).
- **Severity: how bad is the impact?** Bugs only, using `severity: critical`, `severity: high`,
  `severity: medium` or `severity: low`. A severe bug is not automatically a high priority, and the
  reverse. Don't put severity labels on stories, tasks or epics.

Other useful labels:

| Label | Meaning |
|---|---|
| `needs-triage` | Filed but not yet reviewed (added by the forms) |
| `release-blocker` | Must be resolved before any release is cut |
| `demo-feedback` | Surfaced by a demo or trial |
| `documentation` | Improvements or additions to documentation |

**There are no type labels.** The issue type (Bug, Feature, Task, Epic) says what kind of issue it
is, so labels such as `bug`, `enhancement` or `technical-task` are not used. Filter with `type:Bug`
instead of `label:bug`.

Every repository uses the same twelve labels: the four MoSCoW labels, the four `severity:` labels,
`needs-triage`, `release-blocker`, `demo-feedback` and `documentation`. Labels are defined separately
in each repository, so ask a maintainer before adding a new one, and add it to every repository.

## 9. Pull requests and closing issues

New pull requests are pre-filled with the organisation's pull request template: what and why, the
linked issue, how it was tested, and a short checklist.

Closing keywords (`Closes #123`, `Fixes #123`, `Resolves #123`) close the issue automatically **only
when the pull request targets the repository's default branch**.

- **Pull request into the default branch**: write `Closes #123`. Merging closes the issue.
- **Pull request into another branch** (for example `develop`): write `Part of #123`. The keyword
  would be ignored anyway. Close the issue by hand once the work reaches the default branch or is
  released.
- To close an issue in another repository, use `Closes owner/repo#123`.

## 10. Finding issues

Useful searches in the issues list or a project:

| Search | Finds |
|---|---|
| `is:open label:needs-triage` | Issues waiting for triage |
| `is:open type:Bug` | Open bugs |
| `is:open type:Epic` | Open epics |
| `is:open type:Bug label:release-blocker` | Bugs blocking a release |
| `is:open label:must-have no:assignee` | Must-haves nobody has picked up |

In a project view you can also filter by `parent-issue:owner/repo#42` to see one epic's work.

## 11. Blank issues, the CLI and links

- **Blank issues**: people with Write access or above see an extra **Blank issue** option marked
  "Maintainers only". Use it sparingly, and set the issue type and title prefix by hand.
- **Command line**: `gh issue create --web` opens the form chooser in your browser.
  Issues created with `gh issue create` without `--web` get **no issue type**, because the form is
  not used. Set the type straight after creating the issue, in the sidebar or with:

  ```sh
  gh api -X PATCH repos/OWNER/REPO/issues/123 -f type=Task
  ```

  The same applies to issues created by scripts or other tools through the API: pass `type` when
  creating or updating the issue.
- **Direct link to a form**: add `?template=` and the file name to the new-issue URL, for example
  `…/issues/new?template=1-bug-report.yml`. Useful in docs and chat messages.

## 12. Good habits

- One issue, one problem or outcome. Split anything that has two "and"s in its title.
- Write for a reader with no context: link related issues, pull requests and documents.
- **Never paste secrets, tokens, passwords, personal data or device identifiers** into issues,
  logs or screenshots. Redact them first.
- Keep the title short and the detail in the body.
- Update the issue as you learn. A wrong acceptance criterion is a bug in the issue.
