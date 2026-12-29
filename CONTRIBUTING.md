# How we work together

More than one person works on Deciderly, each with their own Claude. These rules prevent double work and broken releases. If your Claude works in this repository, tell it to read this file first.

## Before you start

1. Each task is an [issue](https://github.com/shayafek/deciderly/issues). If there is none, open one.
2. Look at the open pull requests and at the comments of the issue. If a different person has the task, ask there first.
3. Write "I start this" on the issue. Now the task is yours.
4. Open a draft pull request on the same day, also if it is almost empty. Write the number of the issue in it.

A task with no commit and no comment for three days is free again. The next person writes on the issue before they take it.

## While you work

- One task for each pull request. Keep it small.
- Only one open pull request at a time changes the page (`skills/deciderly/assets/page.html`). If one is open, write your idea there.
- Do not change the version numbers or `demo/`. The release does that.
- Never put private data in the repository: no real questions, names or screenshots of your own page.

| Part | Who changes it |
|---|---|
| `skills/deciderly/assets/`, `demo/`, `skills/deciderly/reference/` | Shay's side. The files come from a build. Other people can change them in a pull request, and the release copies the change into the source |
| `skills/deciderly/SKILL.md`, `README.md` | Everyone, with a pull request |
| `plugins/deciderly-hooks/` | Everyone, with a pull request |

## Before you ask for a review

1. Merge the newest `main` into your branch.
2. Run `claude plugin validate . --strict`.
3. Try the change in a real session. In the pull request, write what you tested and what you did not test.

## Release

1. Shay approves each merge into `main`. Nobody pushes directly to `main`.
2. Before a release, the release side reads all open pull requests and comments, and checks that no change in `main` gets lost.
3. If two changes touch the same file, we talk about it on the pull request before a merge.
4. After a release, a comment tells the other people what is new.
