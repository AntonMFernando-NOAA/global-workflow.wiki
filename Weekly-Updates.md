# Weekly Updates

Automatically maintained log of weekly activity across `NOAA-EMC/global-workflow` and `NOAA-EMC/GDASapp`.

---

## Week of February 16–20, 2026

### 🔀 Pull Requests

| # | Repository | Title | Status |
|---|-----------|-------|--------|
| [#4540](https://github.com/NOAA-EMC/global-workflow/pull/4540) | global-workflow | Rename EE2 Environment Variables: Replace NET-Specific (`VARgfs`) with Global (`VARglobal`) names | 🟢 Open |
| [#4492](https://github.com/NOAA-EMC/global-workflow/pull/4492) | global-workflow | Remove `path_exists` Calls from `stage_ic` YAMLs or Move them to `link_opt` Sections | 🟢 Open |

### 💾 Commits

#### Branch `maint/EE2_rename` — EE2 variable renaming (`gfs` → `global`)

- [`1fad4ae`](https://github.com/AntonMFernando-NOAA/global-workflow/commit/1fad4ae3) update gdas app
- [`2fabbf9`](https://github.com/AntonMFernando-NOAA/global-workflow/commit/2fabbf98) update HOMEgfs → HOMEglobal
- [`26d1fbf`](https://github.com/AntonMFernando-NOAA/global-workflow/commit/26d1fbfc) Merge branch `develop` into `maint/EE2_rename`
- [`1209650`](https://github.com/AntonMFernando-NOAA/global-workflow/commit/1209650a) Merge remote-tracking branch `origin/develop` into `maint/EE2_rename`
- [`148794b`](https://github.com/AntonMFernando-NOAA/global-workflow/commit/148794b5) update exglobal\_scripts
- [`0756c02`](https://github.com/AntonMFernando-NOAA/global-workflow/commit/0756c028) sorc files update
- [`9d63f91`](https://github.com/AntonMFernando-NOAA/global-workflow/commit/9d63f910) update submodules
- [`8a963db`](https://github.com/AntonMFernando-NOAA/global-workflow/commit/8a963db9) gfs → global
- [`46973b2`](https://github.com/AntonMFernando-NOAA/global-workflow/commit/46973b2a) update convert scripts
- [`4c194f3`](https://github.com/AntonMFernando-NOAA/global-workflow/commit/4c194f3c) Fix shellcheck formatting in `convert_from_global_to_net.sh`
- [`f3b96d6`](https://github.com/AntonMFernando-NOAA/global-workflow/commit/f3b96d66) update convert scripts
- [`2e5e8bd`](https://github.com/AntonMFernando-NOAA/global-workflow/commit/2e5e8bd8) update `sorc/link_workflow.sh`
- [`cdc06ed`](https://github.com/AntonMFernando-NOAA/global-workflow/commit/cdc06ed2) update gdas to current hash

#### Branch `maint/gfs17_EE2_global` — ufs\_utils updates

- [`75e6ffa`](https://github.com/AntonMFernando-NOAA/global-workflow/commit/75e6ffac) update ufs\_utils
- [`53aba15`](https://github.com/AntonMFernando-NOAA/global-workflow/commit/53aba156) update ufs\_utils
- [`90b90a9`](https://github.com/AntonMFernando-NOAA/global-workflow/commit/90b90a95) update ufs\_utils.fd

#### Branch `maint/path` — path handling

- [`87201f6`](https://github.com/AntonMFernando-NOAA/global-workflow/commit/87201f6f) Merge branch `NOAA-EMC:develop` into `maint/path`

#### Branch `feature/daily-wiki-automation` — wiki automation

- [`918375c`](https://github.com/AntonMFernando-NOAA/global-workflow/commit/918375c1) Add daily wiki update automation (weekdays, 06:00 UTC)

### 📋 Summary

| | Count |
|-|-------|
| Pull Requests active | 2 |
| Commits this week | 18 |
| Branches worked on | 4 |
| Repositories | global-workflow |

This week's work centered on the **EE2 environment variable renaming effort**, progressing systematically through the codebase to replace NET-specific `gfs`-prefixed variables (e.g. `HOMEgfs`, `VARgfs`) with their global equivalents (`HOMEglobal`, `VARglobal`). Changes spanned scripts, YAML configs, submodules (gdas, ufs_utils), and conversion utilities across branches `maint/EE2_rename` and `maint/gfs17_EE2_global`. In parallel, the `maint/path` branch continued tracking upstream `develop`, and a new `feature/daily-wiki-automation` branch was set up to automate weekday wiki activity summaries via GitHub Actions.

---
