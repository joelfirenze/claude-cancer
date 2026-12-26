# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**CancerInsight SG** — a static cancer information website focused on the Singapore healthcare context. Covers cancer statistics, survival rates, treatment protocols (NCCN-based), costs with Singapore subsidy calculations (MediShield Life, MediFund, MAF), health assessment, and support resources.

## Development

No build tools, package manager, or framework. Pure HTML/CSS/JavaScript served as static files.

- **To develop locally:** Open any `.html` file in a browser, or use any static file server (e.g., `python3 -m http.server`)
- **External CDN dependency:** Chart.js 4.6.4, version-pinned (used only for the survival charts on survival.html)
- **Fonts:** Google Fonts (Inter, Playfair Display)
- **Deployment:** GitHub Pages via Actions workflow (`.github/workflows/deploy.yml`), auto-deploys on push to `main`
- **Live site:** https://joelfirenze.github.io/claude-cancer

## Architecture

All 7 pages share a single `styles.css` and `script.js`. There is no routing — standard multi-page navigation via `<a href>`.

**Important:** The footer HTML is duplicated in each file. `index.html`, `survival.html`, and `assessment.html` use a `<footer class="footer">` with a 4-column layout and `footer-bottom` div. `treatment.html`, `costs.html`, `resources.html`, and `references.html` use a simpler `<footer class="main-footer">` with `footer-content` div. Cross-page changes (like adding footer links) must be applied to all 7 files.

### script.js Structure

Single DOMContentLoaded handler calls modular `init*()` functions. Each function is self-contained and only activates if its target elements exist on the current page:

- `initTabs()` / `initAccordions()` — reusable UI components (treatment.html, costs.html)
- `initCancerFilters()` — data-attribute filtering/sorting on cancer cards (index.html)
- `initTreatmentSelector()` — cancer type → stage → treatment flow (treatment.html)
- `initCostCalculator()` — cost estimation with MediShield/MAF subsidy tiers (costs.html)
- `initSurvivalCharts()` — Chart.js line charts for survival curves (survival.html)
- `initFormHandling()` — health profile form with sessionStorage persistence (assessment.html)
- `initMobileNav()` — hamburger menu toggle

### styles.css Structure

CSS custom properties define the design system in `:root` (colors, spacing, typography, shadows). Uses BEM-like class naming (e.g., `.cancer-card__header`, `.cancer-card__stat-value`). Responsive breakpoints at 1024px, 768px, and 480px.

Key color semantics:
- `--color-primary` (#1E6091): medical blue
- `--color-secondary` (#2A9D8F): teal
- `--color-accent` (#E76F51): warm orange
- Survival grade palette: `--color-excellent` through `--color-poor` (green→red)

### Data Approach

- Cancer statistics, treatment protocols, and cost data are hardcoded in HTML with `data-*` attributes for filtering
- Health profile form data stored in `sessionStorage` (cleared on browser close — intentional for medical data privacy)
- Hazard ratios for comorbidity adjustments and MAF subsidy brackets are documented in `DATA_SOURCES.md`

### DATA_SOURCES.md

Documents all data sources: Singapore Cancer Registry, SEER/NCI, GLOBOCAN 2022, NCCN Guidelines 2024, MOH Singapore fee schedules. Contains the specific hazard ratio values and MAF subsidy tier thresholds used in calculations.
