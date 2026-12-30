# Contributing

## Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<optional-scope>): <short description>
```

### Types

- `feat`: new config, tool, script, or keybinding
- `fix`: fix a broken config, path, or script
- `chore`: maintenance (`.gitignore`, cleanup, formatting)
- `docs`: documentation updates (`README.md`, `CONTRIBUTING.md`, etc.)
- `refactor`: reorganize configs without changing behavior

### Guidelines

- Use lowercase, imperative mood, no trailing period (e.g. `feat(tmux): add session switcher`, `chore: ignore .DS_Store files`).
- Keep the subject line under 72 characters.
- Use the tool/area as the optional scope (`tmux`, `zsh`, `hypr`, `aerospace`, `zed`, etc.).
- Keep commits focused on a single change.

## Branch Naming

Use lowercase kebab-case with a matching prefix:

```text
<type>/<short-description>
```

Examples:
- `feat/tmux-status-bar`
- `fix/aerospace-floating-rules`
- `chore/cleanup-zshrc`

Small, self-contained changes can be committed directly to `main`.

## General Hygiene

- Never commit secrets, tokens, or machine-specific private data.
- Don't commit OS/editor clutter (e.g. `.DS_Store`).
- Double-check your Git author identity (`git config user.name` / `user.email`) before committing from a new machine.
