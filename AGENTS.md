# Workspace

This repository holds the tooling that clones and synchronizes every sibling
project under `~/dev/github/personal/` using the "adjacent worktree" pattern. In
addition, the VS Code workspace file, devcontainer config, and workspace-level
`AGENTS.md` file get symlinked into the root of the workspace.

> [!IMPORTANT]
> The capitalized words REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD,
> SHOULD NOT, OPTIONAL, and MAY are to be interpreted as described in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Tech stack

- **Python 3** with **`pyyaml`** installed globally.

- **Docker**, for building the workspace devcontainer.

- **pre-commit**, for commit-message validation.

## Project structure

- **`repos.yaml`** — The manifest of every managed repository.

- **`run/install.py`** — Reads `repos.yaml` and, for each repo, it bare-clones
  the repository, writes a project-level `AGENTS.md` file, and fetches then
  fast-forwards every declared worktree. It also sets up pre-commit hooks.

- **`run/AGENTS.template.md`** — Template written as `AGENTS.md` into each
  newly-cloned project root, outside any worktree. This orients agents to the
  bare-clone/worktree layout.

- **`root/`** — The contents of this directory are symlinked into the
  workspace root at `~/dev/github/personal/`.

- **`docs/`** — Requirements, installation, usage docs, and architecture
  decision records for the workspace tooling.

## Tools

- **`pip install -r requirements.txt`** — Install `pyyaml` before running the
  installer.

- **`make install`** — Clone/update all repos declared in `repos.yaml`, and
  refresh the symlinked root assets.

- **`docker build -t personal-workspace root/.devcontainer`** — Verify the
  devcontainer image builds. MUST be run on the host — there is no Docker in the
  devcontainer.

- **`make format`** — Format the Markdown files, in place. To format only some
  files, run `./run/format <file>...` directly.

## Rules

- MUST add a `repos.yaml` entry, and run `make install`, to bring a
  new repository into the workspace, rather than cloning manually. Manual
  clones are not tracked and will not be kept in sync.

- Worktrees created manually with `git worktree add`, rather than configured in
  `repos.yaml`, MUST be understood as untracked. `install.py` will not recreate
  or remove them.

- MUST commit changes to `repos.yaml`. It is the single source-of-truth for
  the repositories and worktrees that exist in the workspace.

- To remove a repository, delete its `repos.yaml` entry and run
  `rm -rf ~/dev/github/personal/<name>`.

- MUST NOT hand-edit a generated project-root `AGENTS.md`. The template is
  the source-of-truth for its content.

- Agents SHOULD use `tmp/` at the repository root as their scratchpad. Create
  the directory as needed. Git ignores its contents.

## References

The following technical standards (TS) govern this project. Fetch and ingest
the relevant standards as-and-when required for the task at hand.

- [**TS-35: Python**](https://kieranpotts.com/standards/035/AGENTS.md)
- [**TS-58: Docker**](https://kieranpotts.com/standards/058/AGENTS.md)
