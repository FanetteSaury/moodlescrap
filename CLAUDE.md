# MoodleScrap — Project Conventions

## Overview
Chrome MV3 browser extension that scrapes EPITA's Moodle (`moodle.epita.fr`). Reads from an already logged-in session. Exports structured JSON.

## Tech Stack
- Chrome Manifest V3 (Firefox-compatible later)
- TypeScript, minimal dependencies
- Moodle REST API (primary) + HTML scraping (fallback)

## Conventions
- Always commit after completing a feature
- Create pull requests for feature branches
- Keep dependencies to an absolute minimum
- No UI beyond a popup dropdown with a download link
- Target: `moodle.epita.fr`
