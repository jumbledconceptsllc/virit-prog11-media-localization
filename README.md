# ViRit Program 11 — Media Localization / Content Operations

Live demo frontend for a ViRit backend stack (`prog-11-media-localization`,
`stk_4j4z2udrxdbx`). Fake data only.

Journey: ingest asset (FFmpeg probe + ExifTool metadata + file storage) →
Whisper transcription (consent required) → per-locale translation jobs
(es/fr) at vendor per-word rates → submit (safe markdown strips scripts) →
reviewer reject loop → approve (cost accrual ledger) → publish localized
versions (markdown render + document-convert roundtrip, i18n lookup, locale
currency, sitemap, public catalog index, cache) → pay vendors exactly once
→ rights expiry removes Spanish from search/sitemap/cache → takedown
withdraws French the same way. Private rights notes and vendor email never
enter public search.

Honest limit: ViRit's `translations` component looks up wording you supply
(i18next) — it does not translate. Human vendors supply the wording here.

Backend: 22 components, 9 tables, 12 guarded flows, search index
`ml-catalog`. The page calls ViRit with a scoped client key limited to the
`ml*` flows. Fresh asset/vendor codes per page load.
Findings: [findings.md](findings.md).
