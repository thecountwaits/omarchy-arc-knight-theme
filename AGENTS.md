# Arc Knight — Omarchy Theme Project Instructions

## Theme Workflow Rules

1. **Always present three options** for any design decision, palette variant, wallpaper set, or refinement so the user can compare and choose.
2. **Four-window desktop previews (Jade Horse style)**: Always render previews showing four open windows over the wallpaper with the top bar visible — Neovim (top-left), `btop` (top-right), terminal file listing (bottom-left), and Folio file manager (bottom-right) — so colors can be judged across real apps.
3. **Keep unapproved previews strictly separate**:
   - Never overwrite `~/.config/omarchy/themes/arc-knight/` or the repo's published `colors.toml` / `backgrounds/` with unapproved experiments.
   - Generate and store all unapproved previews and draft palettes inside `.previews/` (gitignored).
4. **Apply agreed changes & auto-refresh**:
   - As soon as the user approves a change, apply it to the repo (`~/Projects/omarchy-arc-knight-theme/`) and sync the approved theme files (`colors.toml` and `backgrounds/`) to `~/.config/omarchy/themes/arc-knight/`.
   - If `Arc Knight` is the currently active theme (`omarchy theme current`), automatically run `omarchy theme refresh` immediately after applying the approved change.
   - Validate with `omarchy agent look theme` before finalizing.
5. **Publishing hygiene**:
   - Repo name `omarchy-arc-knight-theme` matches `omarchy theme install` naming conventions (installs as `arc-knight`).
   - Keep only publishable theme assets (`colors.toml`, `backgrounds/`, `preview.png`, `README.md`, `AGENTS.md`, `.gitignore`) tracked in git. Never commit `.previews/` or `.tools/`.
   - Always set descriptive GitHub repository topics (tags) and submit every published theme to the official Omarchy Theme Marketplace (`https://themes.omarchy.org/` via `omacom/omarchy-theme-registry`'s `submit-theme.yml` issue form — providing a 1-click pre-filled URL if `omacom` OAuth restrictions block `gh`).
