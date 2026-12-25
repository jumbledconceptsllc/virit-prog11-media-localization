# Program 11 — Media Localization / Content Operations — findings

Dec 24, 2026. Fake data only. Media/content-ops buyer end of the spectrum.
Tony send HELD until all 12 programs exist — nothing sent.

## Status: BUILT and journey-tested Dec 24, 2026

Stack prog-11-media-localization (stk_4j4z2udrxdbx): 22 components,
9 tables, search index ml-catalog, 12 flows. Journey tag mlnfgzn,
withdraw-fix retest same tag. Frontend site files ready with
`__CLIENT_KEY__` placeholder; publish awaits client key + repo + Pages,
same as programs 1–10.

Components (catalog-verified Dec 24, all 22 exact IDs, no substitutions;
10 media/content components not stressed in earlier programs):
access-control, auth-tokens, password-hasher, speech-to-text (Whisper),
translations (i18next), locale-formatting, sitemaps, markdown-renderer,
turndown, document-converter, media-tools (FFmpeg), image-toolkit,
file-metadata (ExifTool), templates, money, dates, search-engine, cache,
flagsmith-flags, file-storage, input-validation, ids. None need external
credentials (all `youBring: []`).

Design: 9 tables (ml_assets, ml_transcripts, ml_jobs, ml_versions,
ml_vendors, ml_costs, ml_publications, ml_audit, ml_notifications),
12 flows (mlSetupDemo ingest+vendors, mlTranscribe, mlCreateJob,
mlSubmitTranslation, mlRejectJob, mlApproveJob, mlPublishVersion,
mlPayVendor, mlExpireRights, mlWithdrawVersion, mlGetPublished,
mlPublicCatalog). State machines: asset
ingested→transcribed→in_localization→published; job
open→submitted→rejected→submitted→approved; version
draft→in_review→rejected/approved→published→expired/withdrawn. Casbin:
ED-1 editor (ingest/transcribe/job), RV-1 reviewer (approve/reject),
PB-1 publisher (publish/expire/withdraw/pay); translator is the vendor
code, actor==job.translator_code. Public index ml-catalog holds published
version title/slug only — asset private_note and vendor email are never
indexed. **Honest design-around, visible in the demo: `translations`
looks up wording you supply (i18next) — it does not translate.** Human
vendors supply es/fr wording; the component renders greeting/plurals.
Sitemap component is stateless: caller supplies the live page list on
publish/expire/withdraw.

What works: publisher-ingest 403; ingest setup 932ms (FFmpeg probe wav,
ExifTool WAV, file stored, es vendor 12¢/word + fr vendor 10¢/word);
duplicate setup 409 unique; job-before-transcribe 409; transcribe
without consent 403, reviewer-transcribe 403; Whisper transcribe 7,320ms
(1s silent WAV → " [BLANK_AUDIO]", language english); re-transcribe 409;
locale-mismatch job 400, rate-mismatch job 400; es job 1,200w×12¢=$144.00
466ms, fr job 1,200w×10¢=$120.00 561ms; wrong-translator submit 403;
es submit with `<script>` 479ms — render strips it
(`<h1>Puerto falso</h1><p>Hola <strong>mundo</strong> </p>` verified);
resubmit-in-review 409; translator-approve 403, editor-reject 403;
reviewer reject 534ms → approve-rejected 409 → publish-rejected 409 →
resubmit 661ms → approve 419ms (accrual $144.00); re-approve 409;
fr submit/approve (accrual $120.00); editor-publish 403; publish es
735ms (render + document-convert md→html + turndown roundtrip, greeting
"Hola Ana" found:true, locale cost "144,00 €", sitemap built, catalog
indexed, cache set); re-publish 409; publish fr 523ms; catalog search
finds published versions, private token found 0; public fetch es 624ms
(cache URL), unknown 404; editor-pay 403, wrong-amount pay 400, pay es
$144.00 555ms, double-pay 409; expire es rights 431ms — catalog
"Puerto" found 0, fr "Port" still found, sitemap rebuilt fr-only,
fetch-expired 409, re-expire 409; reviewer-withdraw 403; withdraw fr
first failed mid-flow (VIR-ML-002), fixed flow retested clean 592ms —
version withdrawn, publication withdrawn, catalog empty for the asset,
fetch-withdrawn 409, re-withdraw 409; fr vendor still paid $120.00
after takedown. Consistency: accruals 26,400¢ = payments 26,400¢ =
$264.00; job paid_cents = cost_cents both locales; version/publication
statuses agree (es expired/expired, fr withdrawn/withdrawn). Warm steps
mostly 320–932ms; transcription is the slow step by design.

## Defects

### VIR-ML-001 S1 — Flagsmith cold start 503 after 75.4s (known recheck)
flagsmith-flags.getFlag {name:"ml-auto-publish"} first call → 503
component_unavailable after 75,375ms, retryable. Warm retry answered
404 "Given feature not found" but still took 34,625ms. Same class as
prog02/04/06/07/08/09/10.

### VIR-ML-002 S1 — withdraw with empty sitemap fails mid-flow, no rollback
First mlWithdrawVersion (remainingPages=[]) returned 400
"sitemaps.buildSitemap /pages must NOT have fewer than 1 items" AFTER
search-doc removal and cache delete had persisted: version and
publication stayed "published"/"live", mlGetPublished returned 200 with
cache {} — a takedown that half-happened and reported failure. Same
no-transaction class as VIR-CE-002. Workaround applied and retested:
sitemap step conditional on remainingPages non-empty; withdraw now 200
with empty remainder, re-withdraw 409. Platform ask unchanged: atomic
flows or explicit partial-completion reporting; sitemap should also
accept an empty page list (a site with nothing live is legitimate).

### VIR-ML-003 S2 — "Translations" does not translate; missing locale falls back silently
Catalog caveat is honest ("It does not translate: every language's
wording is yours to supply"), but a localization buyer picking this
component gets i18next lookup only — no machine translation anywhere on
the shelf. Worse, translate with an unprovided locale returns
200 {text:"hello", found:false} — the raw key as if it were copy.
Publish flow surfaces greetingFound, but nothing forces checking it.

### VIR-ML-004 S2 — no date logic: expired rights still publish
Asset with rightsUntil 2020-01-01 went ingest→transcribe→job→approve→
publish cleanly (612ms). No date comparison is expressible in-flow, so
the rights window is decoration until a human runs expire.
dates.isValidDate {"2027-02-30"} → valid:true again.

### VIR-ML-005 S2 — search auto-index absent; empty index errors instead of 0 hits
Direct data.insert published version "directonlymlnfgzn" → catalog
found 0. And before the first document was ever indexed, catalog search
returned 424 component_failed "Could not find a field named `title` in
the schema" instead of an empty result — a fresh catalog is an error
page, not an empty shelf.

### VIR-ML-006 S2 — no flow arithmetic; counts and page lists caller-supplied
Job cost_cents (words×rate), transcript word_count, and the sitemap
live-page list are all caller-computed. The silent WAV transcribed to
"[BLANK_AUDIO]" yet carried word_count=1200 into two priced jobs —
nothing checks claimed words against transcript text, and a caller bug
desyncs sitemap from live publications silently.

### VIR-ML-007 S3 — Whisper segment timing exceeds the audio
1-second WAV → segments [{start:0, end:10, text:" [BLANK_AUDIO]"}]:
segment end 10s on 1s of audio. Subtitle timing built on this would
drift. Transcribe latency 12,008ms cold / 7,320ms / 6,062ms warm.

### VIR-ML-008 S3 — no partial-unique constraint: duplicate locale job
Second es job for the same asset+vendor accepted (489ms), creating a
parallel draft version. No (asset, locale) uniqueness is expressible.
Same class as VIR-ED-007 / VIR-CE-006.

### VIR-ML-009 S3 — sitemap accepts "not a url"
buildSitemap pages [{url:"not a url"}] → 200, emitted
https://example.invalid/not%20a%20url. No URL validation (known class
from Dec 17 stress test, rechecked on the media path).

### VIR-ML-010 S3 — first-call latency + schema discovery (known classes)
Cold refusals: publisher-ingest 403 in 26,452ms, publish-rejected 409
in 24,527ms vs 320–932ms warm. Unguessable input names, clear errors:
translations `lng` not `language`, media-tools `mediaBase64`,
speech-to-text `audioBase64`+`consentConfirmed` (consent flag is good
design), document-converter `content`, image-toolkit `imageBase64`
(inspect verified 1×1 png 1,486ms).
