# `asmrsh/.agents`

> **Shared AI Agent Skills for the [`asmr`](https://github.com/asmrsh/asmr) x86_64 Assembly Ecosystem.**

Every `asmr` project automatically attaches this repository as a Git submodule at `.agents/` via `asmr init`, keeping agent skills synced across the entire ecosystem.

## Included Skills

| Skill | Path | Purpose |
| --- | --- | --- |
| **`asmr-init`** | `skills/asmr-init/SKILL.md` | Initialize a new `asmr` binary or library project with `asmr.toml`, `linux`/`mem`/`std`, `.github/workflows/ci.yml` (`asmrsh/setup-asmr@v1`), and `.agents` submodule |
| **`asmr-dev`** | `skills/asmr-dev/SKILL.md` | Write safe, zero-libc x86_64 GAS assembly: COMDAT dead-code elimination, `.ifndef` include guards, SysV ABI rules, and `asff` static safety checks (`S001–S012`, `A001`) |
| **`asmr-publish`** | `skills/asmr-publish/SKILL.md` | Package, verify with `asff`, tag/release on GitHub, and submit to `asmrsh/asmr-index` |

## Syncing Skills in Any Repo

```sh
# Automatically done by `asmr init`, or add manually:
git submodule add https://github.com/asmrsh/.agents.git .agents

# Pull latest skills:
git submodule update --remote .agents
```

## License

MIT

## Documentation

[Project documentation](https://asmrsh.github.io/.agents/) is generated from this repository.
