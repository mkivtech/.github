# .github

Organisation-wide default issue forms, pull request template and contributor docs for mkivtech.

**New here? Read [Using the issue forms](docs/using-issue-templates.md).** It covers which form to
pick, how to fill each one in, triage, epics and sub-issues, labels, and closing issues from pull
requests.

## What's in this repository

| Path | What it is |
|---|---|
| `.github/ISSUE_TEMPLATE/1-bug-report.yml` | **Bug report** form. Sets issue type *Bug*, title `[Bug] (scope) …` |
| `.github/ISSUE_TEMPLATE/2-user-story.yml` | **User story** form. Sets issue type *Feature*, title `[Feature] (scope) …` |
| `.github/ISSUE_TEMPLATE/3-technical-task.yml` | **Technical task** form. Sets issue type *Task*, title `[Task] (scope) …` |
| `.github/ISSUE_TEMPLATE/4-epic.yml` | **Epic** form. Sets issue type *Epic*, title `[Epic] (scope) …` |
| `.github/ISSUE_TEMPLATE/config.yml` | Template chooser settings: blank issues off for contributors, links to the docs below |
| `.github/pull_request_template.md` | Default pull request description |
| `docs/using-issue-templates.md` | Full guide to using the forms |
| `docs/issue-title-convention.md` | The `[Type] (scope) Short imperative description` title convention |
| `profile/README.md` | The organisation's public profile page |

## Methodology

The forms keep the practices that work for small teams and leave the rest to project tooling:

- **MoSCoW** priority (DSDM), suggested on the form and applied as a label in triage
- **Given / When / Then** acceptance criteria and a **Definition of Done** on user stories
- **Time-boxed spikes** with a stated question, on technical tasks
- **Native sub-issues** for epics, instead of checklists of links
- **Planning data** (status, size, estimate, dates) in GitHub Projects fields, not in the issue body

## How inheritance works

- Every repository in the organisation that has **no `.github/ISSUE_TEMPLATE/` folder of its own**
  uses the forms and `config.yml` from this repository. This includes private repositories: this
  repository must stay public for that to work.
- The pull request template is inherited the same way, by repositories without their own pull
  request template.
- Changes take effect when they are merged to `main` here. Nothing needs to be copied to other
  repositories.

## Overriding for one repository

Add a `.github/ISSUE_TEMPLATE/` folder to that repository. **Overriding is all or nothing**: once a
repository has its own folder, none of the files here are used for it, including `config.yml`. Copy
the forms you want to keep into the repository's folder and change them there.

The same applies to the pull request template: a repository's own template replaces this one.

## Things to know

- **Issue types** (Bug, Feature, Task, Epic) are defined in the organisation settings under
  **Planning → Issue types**. Each form names one in its `type:` key, so a type must exist at
  organisation level before a form can set it.
- **Required fields are enforced only in public repositories.** In private repositories a form can
  be submitted with required fields empty; triage catches gaps.
- **Labels are per repository.** A form's `labels:` entry is skipped where the label doesn't exist.
  The recommended label scheme is described in the
  [guide](docs/using-issue-templates.md#8-priority-severity-and-labels).
- **Issue forms are a GitHub public-preview feature** and their syntax may change. See GitHub's
  [syntax for issue forms](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-issue-forms).
- **This repository is public.** Keep everything here generic: no product, customer or programme
  details, internal links, names or identifiers.

## Changing a form

1. Edit the `.yml` file on a branch and open a pull request into `main`.
2. Every form needs `name` (unique, more than 3 characters), `description` and `body`. Every field
   other than `markdown` needs a unique `id` and an `attributes.label`.
3. The chooser lists forms alphanumerically by file name, so the number prefix sets the order.
4. Check that the file parses before you push:

   ```sh
   python3 -c 'import sys, yaml; [yaml.safe_load(open(f)) for f in sys.argv[1:]]; print("ok")' .github/ISSUE_TEMPLATE/*.yml
   ```

5. After merging, open **New issue** in any repository that inherits the forms to check the result.

## Not here yet

- `CONTRIBUTING.md`: contribution guidelines for all repositories
- `SECURITY.md`: how to report a vulnerability
- `workflow-templates/`: reusable GitHub Actions workflows
