# Upstream

- Origin (personal fork): https://github.com/dralves/claude-code-proxy
- Upstream: https://github.com/raine/claude-code-proxy
- Pin: `dc61029dfdea54fda7367d064885aaceb8d1ac80` (`v0.1.35`, `release v0.1.35`)
- Branch: `mux` tracks `origin/mux`; `main` tracks `upstream/main`
- License: MIT © 2026 Raine Virta
- This tree is the mux workspace sibling for GPT/Grok translation. Do not publish it as the upstream project.
- Mux builds this tree instead of `brew install raine/claude-code-proxy`. Re-run mux install after changing the pin or the local binary.

Refresh from raine:

```bash
git fetch upstream
git checkout mux
git merge --ff-only upstream/main
git push origin mux
```
