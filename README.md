# cofiswarm-backend-vllm

Cofiswarm component: `backend-vllm`.

- Layout: [REPO-STANDARD-LAYOUT](https://github.com/keepdevops/cofiswarm-docs/blob/main/REPO-STANDARD-LAYOUT.md)
- Migration: [MIGRATION-SPRINTS](https://github.com/keepdevops/cofiswarm-docs/blob/main/MIGRATION-SPRINTS.md)

## Paths

Reads no config, state or log paths of its own. Tests use the XDG-shaped
sandbox under `test/standalone/` (`config/`, `share/`, `state/`).

## Test

```bash
./test/scripts/assert-layout.sh backend-vllm
```
