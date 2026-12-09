# Kanxuan He — research site

Astro static site with four pages: Home, Research, About, and Contact. The interactive research map is an SVG and native JavaScript enhancement; the full map relationships are also available in an HTML disclosure list.

```sh
npm install
npm run dev
npm run build
```

## Content sources

- `src/data/publications.json` contains selected public fields from the nine non-attachment records in the local Zotero `_MyPaper` collection, read on 2026-10-07, and the Zotero record for the building-grid resilience paper, read on 2026-12-09. Crossref supplied the initial metadata for the latent-state dynamics paper. All 11 publication dates were checked against Zotero on 2026-12-09. Award labels are curated locally. An OpenReview URL was reduced to its canonical forum ID to remove a referrer parameter. The build reads this local file. [Crossref record](https://doi.org/10.1016/j.buildenv.2026.115694)
- `src/data/research.js` contains manually edited summaries, project descriptions, network positions, and the reasons for each connection. Its topic and method vocabulary is a curated subset of the local Obsidian `_Wiki`, not an export of internal notes. Publications are linked by their IDs in `src/data/publications.json`.
- The Latent Space and StreetDAO descriptions and education/work background were checked against a local CV source. That CV is not included in the repository or copied to the built site.

Publication metadata follows the source record. In particular, the publisher and Zotero record spell “termal” in the co-simulation title. The catalog displays the publication year and defaults to newest-first order using the available ISO publication dates. Venue sorting groups journals before conferences, alphabetizes venue names in each group, and lists papers in the same venue from newest to oldest. Zotero records the climate-zone paper's year, and HKU Scholars Hub provides the full date. The site uses DOI links where available and stable OpenReview forum links for workshop papers. [HKU Scholars Hub record](https://hub.hku.hk/handle/10722/376410)

The earlier `preview/` and `scripts/build_graph_data.py` are preserved as reference material. They are not imported by the Astro site and contain placeholders and local Obsidian paths unsuitable for public output.
