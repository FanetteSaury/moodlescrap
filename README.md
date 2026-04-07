# MoodleScrap

A lightweight Chrome extension that scrapes your Moodle data from `moodle.epita.fr` and exports it as JSON.

## Features

- Scrapes grades, course structure, deadlines, and metadata
- Uses Moodle REST API with HTML scraping fallback
- Exports everything as a single JSON download
- Zero-config: works from your already logged-in Moodle session

## Tech Stack

- Chrome Manifest V3
- TypeScript
- Minimal dependencies

## Development

```bash
npm install
npm run build
```

Load the `dist/` folder as an unpacked extension in `chrome://extensions/`.

## Usage

1. Log into `moodle.epita.fr` in your browser
2. Click the MoodleScrap extension icon
3. Select what to export from the dropdown
4. Click download — your data is saved as JSON
