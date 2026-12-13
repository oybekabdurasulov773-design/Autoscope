# AutoScope — MVP

A responsive dark-mode prototype for a global Chinese automotive research and comparison platform.

## Run locally
Open `index.html` in any modern browser. No build tools or external dependencies are required.

## Included in this MVP
- English, Russian and Uzbek interface switching
- Searchable starter model collection
- Two-model specification comparison
- Generation / facelift timeline view
- Responsive mobile layout
- Clear demo-data and verification warnings

## Important data-quality note
The included vehicle records are illustrative starter data, not a verified automotive database. Do not publish technical claims or facelift classifications without source verification. The next development phase should add:
1. Structured vehicle, generation, trim, market and model-year entities
2. Source records with URLs, publication dates and evidence excerpts
3. Review status (`unverified`, `source-backed`, `confirmed`, `disputed`)
4. Market-specific variant mapping
5. Admin workflow for reviewing updates

## Suggested next stack
Next.js + TypeScript, PostgreSQL/Supabase, a source-ingestion service, and a human review queue.
