# Greenfield Public Library — Website UI Redesign

A concept UI/UX website redesign for a fictional public library (**Greenfield Public Library**), contrasting a legacy fixed-width table layout (`before/index.html`) with a responsive, accessible modern interface (`redesign/index.html`), supported by a style guide, mood board, before/after screenshots, and a redesign report.

## Features (Redesigned Concept)

- **Announcement Banner**: Highlights library closure schedule at the top of the page.
- **Responsive Navigation**: Single-row header on desktop with a mobile menu toggle button (`aria-expanded` state management) below `720px`.
- **Hero Catalogue Search**: Client-side search form with an accessible `aria-live="polite"` demo result region.
- **Services & Events Grids**: 3-column CSS Grid on desktop collapsing to 1 column on mobile for core actions (`Become a member`, `Renew a book`, `Browse new arrivals`) and upcoming events (`Summer reading programme`, `Story hour`, `Author meet and book fair`).
- **Design System**: Defined in `style_guide.html` and `Mood_Board_Style_Guide.png`:
  - **Colors**: Forest (`#14532d`), Amber (`#f59e0b`), Paper (`#faf8f3`), Ink (`#1c1917`), Stone (`#57534e`)
  - **Typography**: Georgia Bold headings (`42px` / `24px`), system sans-serif body (`16px`, `1.6` line-height)
  - **Layout**: `1080px` max-width container with `20px` horizontal padding

## Tech Stack

- HTML5
- CSS3 (CSS custom properties, Flexbox, CSS Grid, media queries)
- Vanilla JavaScript (inline mobile menu toggle and demo search handler)

## Project Structure

```text
.
├── before/
│   └── index.html              # Legacy fixed-width table-based sample page
├── redesign/
│   └── index.html              # Redesigned responsive concept page
├── screenshots/
│   ├── before_desktop.png      # Desktop screenshot of legacy design
│   ├── before_mobile.png       # Mobile screenshot of legacy design
│   ├── after_desktop.png       # Desktop screenshot of redesigned concept
│   └── after_mobile.png        # Mobile screenshot of redesigned concept
├── Mood_Board_Style_Guide.png  # Exported mood board and style guide visual
├── Redesign_Report.docx        # Written UI/UX redesign report
├── style_guide.html            # HTML/CSS mood board and style guide
├── .gitignore
├── LICENSE
└── README.md
```

## Screenshots

### Mood Board & Style Guide
![Mood Board and Style Guide](Mood_Board_Style_Guide.png)

### Before vs. After (Desktop)
| Before | After |
| --- | --- |
| ![Before Desktop](screenshots/before_desktop.png) | ![After Desktop](screenshots/after_desktop.png) |

### Before vs. After (Mobile)
| Before | After |
| --- | --- |
| ![Before Mobile](screenshots/before_mobile.png) | ![After Mobile](screenshots/after_mobile.png) |

## Usage

No build step or package installation is required.

1. Clone the repository:
   ```bash
   git clone https://github.com/nfsprogramming/Website-UI-Redesign.git
   cd Website-UI-Redesign
   ```
2. Open any of the HTML files directly in a browser:
   - `redesign/index.html` — Redesigned concept
   - `before/index.html` — Original sample page
   - `style_guide.html` — Style guide & mood board

   Or serve the directory locally with any static HTTP server, for example:
   ```bash
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000/redesign/`.

## Limitations

- This is a static UI/UX design exercise for a fictional library.
- The catalogue search form displays a client-side demo message rather than querying a real backend.
- Navigation and card links point to in-page section anchors (`#services`, `#events`, `#visit`, `#join`).

## Contributing

Issues and pull requests for documentation or accessibility improvements are welcome.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
