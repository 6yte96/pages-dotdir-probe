# Findings — GitHub Pages and dot-directory paths

Probe run **2026-12-01** on this public repository, deployed with
**Settings → Pages → Deploy from a branch** (`main`, `/`), the legacy
Jekyll build (`build_type: legacy`).

Target path: `/.well-known/agent` (extensionless JSON, the grapheway
discovery-card shape). Each response below was fetched over HTTPS with a
cache-busting query string.

| Phase | Commit | Config | `GET …/.well-known/agent` | Content-Type |
| --- | --- | --- | --- | --- |
| 1 | `fe2338a` | no `.nojekyll`, no `_config.yml` | **404** | `text/html; charset=utf-8` |
| 2 | `c99c5ce` | empty `.nojekyll` | **200** | `application/octet-stream` |
| 3 | `8071a29` | `.nojekyll` removed (revert control) | **404** | `text/html; charset=utf-8` |
| 4 | `6601d96` | `_config.yml` with `include: [".well-known"]` | **200** | `application/octet-stream` |

## Exact responses

- Phase 1 and 3, `/.well-known/agent`: `404`, `content-type:
  text/html; charset=utf-8`, `content-length: 5254`, body title
  `Page not found · GitHub Pages` (GitHub's generic Pages 404).
- Phase 2 and 4, `/.well-known/agent`: `200`, `content-type:
  application/octet-stream`, `content-length: 124`, body is the JSON file.
- Phase 4, `/.well-known/agent.json`: `200`, `content-type:
  application/json; charset=utf-8`.
- Phase 4, `/.well-known/security.txt`: `200`, `content-type:
  text/plain; charset=utf-8`.
- Phase 4, `/.hidden.txt`: `404` — Jekyll still processes the site, so the
  `include` is surgical rather than a global bypass.
- Phase 2, `/.hidden.txt`: `200` — `.nojekyll` disables Jekyll for the whole
  site.
- `/.well-known/` (directory) is `404` in every phase (no directory listing).
- `robots.txt` is `200` in every phase (non-dot control).

## What it means

1. A branch deployment runs Jekyll by default. Jekyll does not build files
   or folders whose names start with `.`, so `/.well-known/agent` is absent
   from the published site even though it is in the repository.
2. Adding an empty `.nojekyll` at the root of the publishing source disables
   Jekyll and the dot path is served.
3. `_config.yml` with `include: [".well-known"]` is a narrower fix: Jekyll
   stays on, only the named directory is forced into the build.
4. GitHub Pages maps an extensionless file to `application/octet-stream`.
   There is no per-file or per-repository MIME override on Pages; the
   `.json` variant is served as `application/json`.
5. This repository is a **project site**, so the file is served at
   `https://6yte96.github.io/pages-dotdir-probe/.well-known/agent`, not at
   the origin root `https://6yte96.github.io/.well-known/agent` (which is a
   404 because no `<owner>.github.io` user site exists). A project site
   cannot own the origin root without a custom domain or a user site.

## Reproduction

```bash
gh repo clone 6yte96/pages-dotdir-probe && cd pages-dotdir-probe
git checkout phase1-no-nojekyll   # or phase2-nojekyll, phase3-revert, phase4-include
git push origin HEAD:main
# wait for the Pages build, then:
curl -sSI https://6yte96.github.io/pages-dotdir-probe/.well-known/agent
```

This repository exists only to record the probe. It serves no production
traffic and carries `robots.txt` disallow-all.
