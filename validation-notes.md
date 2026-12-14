# Session 12 — W3C Validation & Clean Code Notes

## HTML5 Checklist (all 5 pages)
- `<!DOCTYPE html>` and `<html lang="en">` verified on `index.html`, `about.html`, `activities.html`, `media.html`, and `contact.html`.
- All tags are properly closed and nested with zero duplicate `id` attributes.
- Exactly one `<h1>` per page; every `<img>` carries a descriptive `alt` attribute.
- Zero inline `style="..."` attributes; all styling lives in `css/style.css`.
- Consistent 2-space indentation and HTML section comments (`<!-- Header Section -->`, `<!-- Navigation -->`, `<!-- Main Content -->`, `<!-- Footer -->`).

## CSS3 Checklist (`css/style.css`)
- Balanced braces and valid standard CSS3 declarations across all selectors.
- Organized into commented sections (`/* Reset and Box Sizing */`, `/* Base Typography and Colors */`, `/* Header Styles */`, `/* Navigation Styles */`, `/* Main Content Layout */`, `/* Schedule Table Styles */`, `/* Video and Audio Media Styles */`, `/* Footer Styles */`).
- Consistent 2-space indentation throughout.

## How to Confirm on W3C Validators
1. Open https://validator.w3.org/ -> **Validate by Direct Input** and paste each `.html` file to confirm 0 errors.
2. Open https://jigsaw.w3.org/css-validator/ -> **By direct input** and paste `css/style.css` to confirm 0 errors.
