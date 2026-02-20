# Weekly Updates

Automatically maintained log of weekly activity across `NOAA-EMC/global-workflow` and `NOAA-EMC/GDASapp`.

---

## Week of February 16–20, 2026

### 🔀 Pull Requests

| # | Repository | Title | Status |
|---|-----------|-------|--------|
| [#4540](https://github.com/NOAA-EMC/global-workflow/pull/4540) | global-workflow | Rename EE2 Environment Variables: Replace NET-Specific (`VARgfs`) with Global (`VARglobal`) names | 🟢 Open |
| [#4492](https://github.com/NOAA-EMC/global-workflow/pull/4492) | global-workflow | Remove `path_exists` Calls from `stage_ic` YAMLs or Move them to `link_opt` Sections | 🟢 Open |

### 💾 Work Summary

This week's work centered on the **EE2 environment variable renaming effort**, progressing systematically through the codebase to replace NET-specific `gfs`-prefixed variables (e.g. `HOMEgfs`, `VARgfs`) with their global equivalents (`HOMEglobal`, `VARglobal`). Changes spanned scripts, YAML configs, submodules (gdas, ufs_utils), and conversion utilities across branches `maint/EE2_rename` and `maint/gfs17_EE2_global`. In parallel, the `maint/path` branch continued tracking upstream `develop`, and a new `feature/daily-wiki-automation` branch was set up to automate weekday wiki activity summaries via GitHub Actions.

---
