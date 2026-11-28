# 0001. Share the security policy and issue forms from one public repository

> Status: accepted
> Date: 2026-11-28
> Decision makers: Kyle Park (account owner)
> Related: kyle-server `docs/decisions/0001-allow-search-crawlers-and-keep-ai-training-crawlers-blocked.md`

## Context

- On 2026-11-28 the community profiles of the 67 public repositories averaged 18%, and none had a `SECURITY.md`.
- GitHub shows the files in an account's public `.github` repository in every repository that lacks its own: "GitHub will use and display default files for any repository owned by the account, regardless of the destination repository's visibility, that does not have its own file of that type". It also says "You cannot create a default license file" ([GitHub Docs](https://github.com/github/docs/blob/main/content/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file.md), read 2026-11-28).

## Decision

- Keep one `SECURITY.md` and one set of issue forms (`.github/ISSUE_TEMPLATE/`) in this repository instead of copying them into each repository.
- Take security reports through GitHub private vulnerability reporting instead of email, so no personal address appears in a public file. Private vulnerability reporting is turned on in every public repository.
- A repository that needs different guidance overrides it with its own file of the same name.

## Options considered

| Option | Why it was not chosen |
| --- | --- |
| Copy `SECURITY.md` into every repository | Changing the guidance would mean editing more than 80 public repositories |
| Use an email address as the contact | A personal address would stay in public files and in `security.txt` |

## Consequences

- Good: editing one file changes the guidance in every repository.
- Bad: in a repository where private vulnerability reporting is off, the button the policy points to does not appear, so it has to be turned on whenever a new public repository is created.
