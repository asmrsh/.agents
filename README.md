# `asmrsh/.agents`

> **Shared AI Agent Skills for the [`asmr`](https://github.com/asmrsh/asmr) x86_64 Assembly Ecosystem.**

Install and manage project-level skills with [`npx skills`](https://skills.sh) and `skills-lock.json` (do not attach `.agents/` as a Git submodule).

## Included Skills

| Skill | Path | Purpose |
| --- | --- | --- |
| **`asmr-init`** | `skills/asmr-init/SKILL.md` | Initialize a new `asmr` binary or library project with `asmr.toml`, `linux`/`mem`/`std`, and `.github/workflows/ci.yml` (`asmrsh/setup-asmr@v1`) |
| **`asmr-dev`** | `skills/asmr-dev/SKILL.md` | Write safe, zero-libc x86_64 GAS assembly: COMDAT dead-code elimination, `.ifndef` include guards, SysV ABI rules, and `asff` static safety checks (`S001–S012`, `A001`) |
| **`asmr-publish`** | `skills/asmr-publish/SKILL.md` | Package, verify with `asff`, tag/release on GitHub, and submit to `asmrsh/asmr-index` |

## Installing & Updating Skills (`npx skills` + Lockfile)

```sh
# Install skills into the current project (records skills-lock.json):
npx skills add asmrsh/.agents

# Update installed project skills:
npx skills update
```

## License

MIT

## Documentation

[Project documentation](https://asmrsh.github.io/.agents/) is generated from this repository.
