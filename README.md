<p align="center">
  <img src="https://img.shields.io/badge/stars-0-lightgrey?style=flat-square" alt="GitHub stars">
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="License MIT">
  <img src="https://img.shields.io/badge/platform-web-blue?style=flat-square" alt="Platform web">
  <img src="https://img.shields.io/badge/type-website-orange?style=flat-square" alt="Type website">
  <img src="https://img.shields.io/badge/status-demo-yellow?style=flat-square" alt="Status demo">
</p>

# CurateChain — One pipeline. One paper. One view.

## The Problem

Academic publishing is undergoing its largest structural shift in decades. The **Publish-Review-Curate (PRC) model** — where preprints are posted first, reviewed openly second, and curated into endorsed collections third — is being formalized by COAR and ASAPbio through the PRC Alliance (launching September 2026). cOAlition S has enshrined PRC in its 2026–2030 strategy. Peer Community In has processed over 2,000 submissions. eLife has fully adopted reviewed preprints.

But there's a critical missing layer: **the researcher has no unified view of their manuscript's journey through the pipeline.** A paper today lives across arXiv (preprint), PREreview or PCI (reviews), email (editor correspondence), and an overlay journal platform (curation). Four different URLs, four different notification systems, zero unified timeline. When a colleague asks "what's happening with your paper?", the answer requires opening four browser tabs and mentally reconstructing the story.

Research on task-switching costs in knowledge work (Mark et al., 2008) shows that fragmented digital workflows impose measurable cognitive penalties. The PRC model improves transparency and speed but inadvertently increases administrative burden for researchers — a well-documented source of friction that CurateChain eliminates.

## How It Works

CurateChain is the universal client for the protocols that are already being standardized across the PRC ecosystem. It consumes COAR Notify's Linked Data Notification streams and DocMaps editorial process representations to render a unified manuscript lifecycle timeline — without lock-in to any single service.

```
┌─────────────────────────────────────────────────┐
│  Enter a preprint DOI                            │
│  [10.48550/arxiv.2606.12345        ] [Track]    │
└─────────────────┬───────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────┐
│  arXiv → Review Request → Review #1 → Review #2  │
│  Jun 12      Jun 14        Jun 18     Jun 21    │
│                                                 │
│  Status: UNDER REVIEW                           │
│  2/3 stages complete · 1 pending                 │
└─────────────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────┐
│  Connected Services: arXiv ✓ · PCI ✓ · PREreview ✓│
└─────────────────────────────────────────────────┘
```

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/Hhhpraise/curate-chain.git
cd curate-chain

# 2. Open in your browser — no build step, no dependencies
open index.html

# 3. Try a demo preprint (click a demo DOI or paste your own)
```

CurateChain is a single self-contained HTML file. No npm install, no build pipeline, no server. Open it and you're ready. The demo ships with three mock papers showing different PRC pipeline states (in-review, curated, and registered report).

## Usage

| Action | How |
|--------|-----|
| Look up a preprint | Enter a preprint DOI and click **Track** (or press Enter) |
| Try a demo | Click any of the three demo DOI links below the search bar |
| Share status | Click **Copy** in the sidebar to share the status page URL with co-authors, PIs, or funders |
| View source | Click **View source →** links on timeline events to jump to the original preprint/review/endorsement |

### Demo Paper DOIs

| DOI | Domain | Pipeline State |
|-----|--------|---------------|
| `10.48550/arxiv.2606.12345` | Genetics | Under Review (1 review in, 1 pending) |
| `10.1101/2026.03.15.584921` | Cell Biology | Curated & Complete (full PRC lifecycle) |
| `10.31219/osf.io/abcd1` | Psychology | Under Review (Stage 1 Registered Report) |

## Architecture

CurateChain is built on three design principles:

1. **Read-only aggregation.** CurateChain doesn't move your data — it connects to services you already use. No migration, no data entry, no platform lock-in.

2. **Protocol-native ingestion.** COAR Notify (W3C Linked Data Notifications + Activity Streams) and DocMaps (JSON-LD editorial process representation) provide the machine-readable data backbone. CurateChain consumes these standardized protocols rather than scraping or requiring manual input.

3. **Zero-switching-cost adoption.** Enter a DOI, see your timeline. That's the entire onboarding flow. For production, CurateChain would subscribe to COAR Notify streams for real-time updates — no polling, no configuration.

### Production Integration Points

The current demo uses embedded mock data. The production path involves:

| Component | Current | Production |
|-----------|---------|------------|
| Timeline data | Embedded mock PAPERS object | COAR Notify LDN Inbox subscription |
| DocMaps display | Static timeline rendering | DocMaps JSON-LD → timeline parser (Sciety endpoint: `sciety.org/docmaps/v1/index`) |
| Service discovery | Hardcoded per demo paper | Dynamic — derived from COAR Notify event sources |
| Status computation | Mock status objects | Computed from COAR Notify event state machine |
| Share URLs | Static format | Dynamic — hash-based routing with DOI encoding |

## Comparison vs Alternatives

| Tool | Scope | Data Source | Author-Facing? | Cross-Ecosystem? |
|------|-------|-------------|---------------|-----------------|
| **CurateChain** | Universal PRC dashboard | COAR Notify + DocMaps | **Yes** | **Yes** (any COAR Notify-enabled service) |
| Sciety | Reader-facing review aggregator | Preprint reviews | No (reader tool) | Yes |
| BMJ "Where Is My Paper?" | Journal-locked tracker | Proprietary | Yes | No (BMJ journals only) |
| ArticleOrbit | Manual submission tracker | User-entered | Yes | Yes (but manual entry only) |
| PREreview "My Requests" | Single-service review tracker | PREreview data | Yes | No (PREreview only) |
| EPrints COAR Notify Manager | Admin dashboard | COAR Notify LDN | No (admin tool) | No (single repository) |

**CurateChain is unique** in being (1) author-facing, (2) cross-ecosystem, and (3) protocol-native — consuming COAR Notify and DocMaps data rather than requiring manual entry or scraping.

## Research References

- COAR. (2026). "COAR Notify and the Launch of a Publish, Review, Curate Alliance." [coar-repositories.org](https://coar-repositories.org/news-updates/coar-notify-and-the-launch-of-a-publish-review-curate-alliance/)
- COAR. (2025). "Functional Requirements for an Open Source Overlay Journal Platform utilising COAR Notify." [coar-repositories.org](https://coar-repositories.org/wp-content/uploads/2025/12/Functional-Requirements-for-Overlay-Journal-v1.pdf)
- Waltman, L. (2026). "Publish, Review, Curate (PRC) Webinar." COAR. Data showing reviewer availability declined by nearly a third over seven years.
- Coates, J. (2026). "From Open Access to Preprints: Are We Repeating the Same Mistakes in Scholarly Publishing?" *The Scholarly Kitchen.*
- Kochetkov, D. (2026). "Peer Review at the Crossroads." *Learned Publishing.* Highlights gaps in evaluating PRC innovations.
- Mark, G., Gonzalez, V., & Harris, J. (2005). "No Task Left Behind? Examining the Nature of Fragmented Work." *CHI 2005.* Found that fragmented workflows impose measurable cognitive costs — relevant to PRC's multi-platform friction.
- DocMaps Implementation Group. "DocMaps: A Community-Endorsed Framework for Describing the Editorial Processes Around Scholarly Documents." [docmaps.knowledgefutures.org](https://docmaps.knowledgefutures.org/)

## Project Structure

```
curate-chain/
├── index.html        # The application — single self-contained file
├── README.md         # You are here
├── LICENSE           # MIT
├── CONTRIBUTING.md   # Contribution guide
├── PUBLISHING.md     # Launch checklist (internal, not public)
└── .gitignore        # Standard web ignores + PUBLISHING.md
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full contribution process. Quick version: Fork → Branch → Test → PR. CurateChain welcomes contributions in three areas: (1) new mock data scenarios, (2) COAR Notify + DocMaps integration, and (3) UI/UX refinements.

## License

MIT — see [LICENSE](LICENSE) for full text.
