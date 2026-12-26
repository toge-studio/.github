# toge-studio/.github

The Toge Studio organization's settings repository:

- the [organization profile](profile/README.md),
- [default community health files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)
  for every repository that lacks its own: [code of conduct](.github/CODE_OF_CONDUCT.md),
  [contributing guide](.github/CONTRIBUTING.md), [security policy](.github/SECURITY.md),
  [support](.github/SUPPORT.md), issue forms, and a pull request template,
- the studio logo in [`brand/`](brand): `logo.svg`, and `org-avatar.png` for the profile picture.

It holds no reusable workflows. A repository that needs one calls
[`repobuddy/.github`](https://github.com/repobuddy/.github) at `@v2`.

## Organization setup

These settings live outside any file, so they are listed here. Each line says whether
it is in place yet.

- **Discussions:** on in [`community`](https://github.com/toge-studio/community), and
  off in this repository, so moderators need no write access here. *Done.*
- **Organization discussion source:** `community`, set under
  **Settings → Discussions**. *Not yet.*
- **Avatar:** upload `brand/org-avatar.png` under **Settings → Profile picture**. *Done.*
- **Code scanning:** CodeQL default setup, enabled for all repositories at the
  organization level. *Not yet.*
- **Private vulnerability reporting:** on for every repository, so the security
  policy's **Report a vulnerability** button exists. *Not yet.*
