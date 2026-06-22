# Contributing to CurateChain

Thanks for your interest in contributing. CurateChain is a single-page web application that provides a unified PRC (Publish-Review-Curate) manuscript lifecycle dashboard for researchers.

## Contribution Process

1. **Fork** the repository
2. **Create a feature branch**: `git checkout -b feature/your-feature-name`
3. **Make your changes**: CurateChain is a single self-contained HTML file (`index.html`). Keep it that way — all CSS and JS should remain inline. No build tools, no frameworks, no external dependencies beyond Chart.js (CDN, for future analytics).
4. **Test your changes**: Open `index.html` in your browser. Verify the demo DOIs work, the timeline renders correctly, and the share/copy functionality functions.
5. **Submit a PR** with a clear description of what you changed and why. Link to any related issues.

## What to Contribute

### Mock Data
The demo uses three hardcoded papers in the `PAPERS` object. New mock data scenarios are welcome — especially papers showing edge-case PRC states (rejected reviews, revised and re-reviewed, split curation decisions, etc.). Add your scenario to the `PAPERS` object and create a demo DOI link in the `.demo-hint` section.

### COAR Notify + DocMaps Integration
The production path is to replace the mock `PAPERS` object with real data fetched from COAR Notify LDN inboxes and DocMaps endpoints (Sciety, EEB). This involves:

- A COAR Notify LDN consumer that subscribes to preprint-linked notification streams
- A DocMaps JSON-LD parser that normalizes diverse editorial process representations into the CurateChain timeline format
- A status state machine that computes pipeline stage from raw protocol events

### UI/UX Refinements
CurateChain's aesthetic is editorial-archival (amber tones, serif typography, provenance-ledger layout). UI contributions should respect this design language. Before making visual changes, review the existing CSS for the design token system (`:root` variables).

## Code Style

- CSS: Use the existing design token system (CSS custom properties in `:root`)
- JS: Vanilla JS only — no frameworks, no build tools
- HTML: Semantic elements, keep accessibility in mind (the search input, timeline, and share widget should all be keyboard-navigable)

## Questions?

Open an issue or start a discussion. For PRC ecosystem questions, the [COAR Notify documentation](https://coar-repositories.org/tools-and-resources/notify/) and [DocMaps specification](https://docmaps.knowledgefutures.org/) are the best resources.
