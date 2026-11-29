# Working in this repository

My GitHub profile: GitHub shows [README.md](README.md) on my profile page.

- **Check every change** with `mise run check`; it must pass before a change is proposed.
- **The repository list:** `README.md` names every public repository of mine that is not archived, and nothing private.
  When a repository is created, made public or archived, update it.
- **This repository meets my requirements** for public repositories, those of the `repo-requirements` plugin of [claude-plugins](https://github.com/RemkoMolier/claude-plugins): `/repo-requirements:public` shows where it stands.
- **Commits** follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/): `type(scope): description`, such as `docs(profile): add docker-hash`.
  `mise run check` checks the whole history with cocogitto.
- **GitHub settings** are not changed by an agent: say what to set, and let me do it.
- **Pull requests** reach `main` as one squashed commit, which GitHub signs and whose message is the pull request's title: it follows Conventional Commits, and cannot be corrected later ([merge a pull request](https://github.com/RemkoMolier/.github/blob/main/docs/runbooks/merge-a-pull-request.md)).
  Commits on a branch need no signature, and an agent's have none (`git commit --no-gpg-sign`).
