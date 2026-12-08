# Review

Code review on GitHub and GitLab, without leaving Fenix: the pull and
merge requests waiting, one under review with its files, threads, checks
and the comments you're holding for it, sent with a verdict -- and a new
pull request for the branch, prefilled from its commits.

It's the forge for Fenix's Git pages too: the Git status page's header
says how the branch's request stands (its checks, approvals and open
threads), and `o` there reviews it, or opens a new one.

| Key | What it does |
| --- | --- |
| `SPC g M` | The reviews: open requests, yours, those waiting on you |
| `SPC g P` | A pull request for the branch |

With standard keys they're `Ctrl+K g M` and `Ctrl+K g P`. What it says
names the keys as the key scheme in use has them, and yours when you've
bound your own: "set one in `C-,`" with standard keys, "in `SPC ,`" with
Vim keys. It needs Fenix 1.5 or later.

## The reviews

| Key | What it does |
| --- | --- |
| `Enter` | Review it |
| `w`, `c` | Review it in a worktree of its own beside the repository; check it out here (`mr-N`) |
| `Tab` | Which requests: open, yours, waiting on you |
| `o`, `u`, `q` | The browser, read again, close |

## A review

| Key | What it does |
| --- | --- |
| `Tab`, `v` | Open a file's diff; mark it viewed |
| `C`, `S` | Comment on the line or the lines marked, suggest a change -- held until you submit |
| `r`, `R` | Reply to a thread, resolve it |
| `]t` | The next thread |
| `i` | Only what changed since your last review |
| `s` | Submit: `a` approve, `r` request changes, `c` comment, `e` a summary, `S S` sends it. In the summary's box, `A` in Normal mode (`Ctrl+Shift+A` with standard keys) has your coding agent write it while the box is empty |
| `m` | Merge: squash, rebase, delete the branch, when the checks pass; `m m` |
| `E` | Edit the request: its title, description, draft or ready, assignees, labels and target; `S S` saves it |
| `w`, `o`, `q` | A worktree, the browser, close |

A check's log opens as text; a failed one can run again. Your held
comments and what you've seen are kept in the extension's data folder, so
they wait for you across restarts.

## A new request

The branch's commits against its base, whether it's pushed and merges
cleanly, and the title, description (the repository's template, or the
commits), reviewers and draft: `Enter` edits a field, `e` the
description, `S S` pushes the branch if it has to and opens it. A branch
named after a Jira issue puts the key in the title.

`A` in the description's box, in Normal mode (`Ctrl+Shift+A` with standard
keys), has your coding agent write
it, from the branch's change against its base and its commits, filling in
the repository's template heading by heading. It works while the box is
empty or still the template; with your text in it, `A` is Vim's. It's
yours to edit before `S S`. The first time, Fenix asks whether the Review
extension may send the branch's diff to that agent.

Once it's opened, a notification says so; Enter on it, or a click, opens
the request in the browser.

## Changing it once it's open

The same form edits a request that's open: opened again for a branch
whose request is open (`o` on the Git page, the command), it's that
request's, filled in as it stands; and `E` on a request's review page
opens it for any request, its branch checked out or not. Make it a draft
or ready for review, change who it's assigned to, its labels, title,
description or target branch, then `S S` saves it. `A` in the
description's box, while it's as it stands on the forge, has your agent
bring it up to date: from the request's own change -- its head fetched
when the form opens, whatever is checked out here -- and its description
as it stands, keeping its headings and what's still true. On GitHub
the draft state moves by its GraphQL API, the rest by REST; on GitLab
it's one change, a draft marked in its title as GitLab does.

## Settings

Fenix's own, under Git and Forges (`SPC ,`, `Ctrl+,` with standard keys):

| Setting | What it does |
| --- | --- |
| `git.base_branch` | The branch requests go into (else the remote's default, main or master) |
| `git.reviewers` | Who's asked to review a new request |
| `gitlab.base_url`, `gitlab.token` | Your GitLab server, and a personal access token with the `api` scope |
| `github.token` | GitHub's token, when the GitHub CLI isn't signed in (`gh auth login`) |

A GitHub `origin` is GitHub's; any other is taken to be your GitLab.
