# Problem Tracker

## Project Overview

A small personal tool for capturing problems noticed throughout the day.

## Tech Stack

- Plain HTML, CSS and JavaScript
- Browser `localStorage` for persistence
- Open `index.html` directly in a browser to run it; there is nothing to install

## Development Notes

- No frameworks and no build step: everything stays in index.html.
- Never store data on a server; localStorage only.
- Problems saved before a field was added may be missing it (e.g. early problems have no `frequency`). Rendering code must handle missing fields rather than assume them.
- Never rename the `problems` storage key or change what an existing field means. localStorage holds the only copy of the data, so a breaking change silently loses or corrupts saved problems. Add new fields instead.
