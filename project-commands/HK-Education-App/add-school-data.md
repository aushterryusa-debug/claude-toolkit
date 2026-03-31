# Add School Data

Import and integrate school data from the scraped JSON assets into the app.

## Instructions

1. **Read the source data**
   - Primary: `skills/hk-secondary-enrollment/assets/secondary-schools.json` (623 schools)
   - Enriched: `skills/hk-secondary-enrollment/assets/batch-enriched-merged.json` (detailed admission data)
   - Schema: `skills/hk-secondary-enrollment/assets/school-data-schema.json`

2. **Create TypeScript data layer**
   - Define types matching the schema in `src/data/schools.ts`
   - Import and export the school data with proper typing
   - Include helper functions for filtering (by district, school net, type, gender, religion)

3. **Build school directory pages**
   - `/secondary/schools` — Searchable/filterable school directory
   - `/secondary/schools/[code]` — Individual school detail page
   - Include admission criteria, contact info, fees (DSS), and links

4. **Ensure bilingual support**
   - School names in EN and ZH
   - District names in both languages
   - All UI labels bilingual

5. **Verify build succeeds** after adding new pages

## Data Quality Notes
- Some schools have incomplete admission data (null fields are expected)
- DSS fee data available for DSS schools only
- CHSC profile URLs follow pattern: `chsc.hk/ssp2025/sch_detail.php?...`
