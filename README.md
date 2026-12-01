# manaelproxy/.github

Default community health files for the [manaelproxy](https://github.com/manaelproxy) organization.

GitHub uses the files in this repository for every public repository in the organization that does not have its own copy, so files that are the same everywhere, such as Issue and pull request templates, live here once instead of being copied into each repository. See [Creating a default community health file](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file).

Files that differ between repositories, such as `README.md`, `CONTRIBUTING.md`, and `AGENTS.md`, stay in each repository. `SECURITY.md` here covers how to report a vulnerability; a repository that lists supported versions keeps its own copy.

## Renovate preset

The repository also hosts the [Renovate](https://docs.renovatebot.com/) settings shared by the repositories of the organization, in [`renovate-config/default.json5`](renovate-config/default.json5). Unlike the community health files, GitHub does not apply it on its own: a repository extends it from its Renovate config, which then holds only the settings specific to that repository.

```json5
{
  extends: ['github>manaelproxy/.github//renovate-config/default.json5'],
}
```

The preset is referenced by its full path, extension included, because Renovate looks up only `default.json` when a preset is referenced without a file name.

## Development

The repository includes a Dev Container (`.devcontainer/devcontainer.json`) with the GitHub CLI and Claude Code. Conventions for agents, and for commits and pull requests, are in [AGENTS.md](AGENTS.md).

