---
kind: spec
status: draft
area: infra
updated: 2026-12-01
repos: [udab-server]
summary: "Ranked udab-server cleanup backlog (~5,000 removable lines): SF sync upsert, dead code, search criteria, vendor reports."
---

# udab-server code cleanup backlog

**Repo**: `udab-server` (`app/`, about 150k lines). Audit of 2026-12-01 against `master`. Analysis only; nothing has been changed and nothing here is approved.

The aim is real code reduction and DRY-ness, not style. Items are ranked by payoff ÷ effort. Each is independent and should be its own PR.

## How to read the numbers

- A token-level clone detector (jscpd, 12 lines / 100 tokens minimum) found only about 2 % exact duplication (3,307 of 157,621 lines). Most of what is below is the same field or parameter list restated several times, which a clone detector does not see.
- Line counts are estimates.
- **Checked** = spot-checked against the code after the audit. **Audit** = reported by the audit pass with instances read, not re-checked. **Grep** = inferred from counts only.
- Paths are relative to `udab-server/app/`.

## Bug found along the way

`routes/tag.py:88`, `routes/mailbox.py:97` and `routes/role.py:114` call `db.delete(obj)` on an `AsyncSession` without `await`. As written the delete never runs, yet the endpoint returns success. Read, not executed. Fix separately from any cleanup PR. (Checked)

## Ranked backlog

### 1. `commands/sfdc/sync.py`: finish the migration to `_upsert_record` (about 900 lines)

- 17 hand-written `process_*_record` functions list every Salesforce field twice: once in the update branch, once in the constructor. Example: `process_contact_record` at `:553`. (Checked)
- The replacement already exists in the same file: `_upsert_record(db, model, record, fields, date_fields)` at `:409`, used by the four newest objects (client meeting, creative content, invoice, record type). (Checked)
- Convert the rest to field lists plus a small post-hook where needed. The 23-branch `elif` dispatch at `:281-327` becomes a dict. (Audit)
- Estimate: 462 fields × 2 lines become about 160 lines of lists. (Audit)
- Objects needing a hook: company (`clean_and_convert_*` on 16 fields), account, company_account, survey_response. Quality scorecard (`:1584`) is 321 lines on its own.
- The two branches had drifted in exactly three places (confirmed by running both branches of every function on the same records):
  - contact `Square_Footage__c` was set only on update;
  - lead `Appt_Date__c` and `Appt_Scheduled_Date__c` were parsed on update but stored raw on create.
- Keep the function names: `sfdc/sync_shards.py` and `services/salesmanship_scorecard.py` import them.
- Risk: low. Five `tests/test_sfdc_sync_*` files cover it.

**Status 2026-12-01: implemented in the working tree, not committed.** `sync.py` went from 2,054 to 1,033 lines.

- Fully on `_upsert_record`: contact, project, opportunity, user, county_zip_code, lead, metro_area, metro_county, account_survey_question, account_survey_question_option, survey_group, qualified_appointment_sheet, quality_scorecard, task, event.
- `_get_or_create` + `_set_fields` + a hand-written remainder: company (numeric cleaning), account (derived services columns, services rows, client-domain DNC), survey_response (account lookup), company_account (date-only column).
- `process_raw_record` left alone: different signature and columns.
- The dispatch is a dict built inside `sfdc_sync_internal`, because tests patch `process_*_record` on the module and a module-level dict would bypass the patches.
- Task and event keep their field lists as local `fields_to_update` / `date_fields` literals: `tests/test_sfdc_sync_activity.py::TestFieldMappingIntegrity` reads them out of the function source.
- Intended behaviour changes: the three drift fixes above, on the create path only. An unparseable lead appointment date now stores NULL on create, as update always did.
- Side effect of `mapped_value`: a dict or list value in any converted field is now stored as JSON text instead of being passed raw to the driver. None of the listed fields are compound types.
- Verified: old and new modules run side by side on a fake session over all 23 functions, create and update, ten kinds of values; the only differences are the three fixes and the JSON-text case. 2,101 tests pass across the 50 test files that touch Salesforce sync or its importers.

### 2. Delete dead code (about 1,200 lines certain, up to about 3,700 more)

Certain:

- **Legacy SQL `/search` endpoints** (about 640 lines plus tests): `routes/prospects.py:29-166`, `sf_contact.py:26-165`, `company.py:26-117`, `sf_company.py:28-120`, `five_five_universal_person.py:44-171`. Neither `udab-client/src` nor the extension `src` calls them; both use the `/opensearch` variants. Only `tests/test_search_permissions.py` and `tests/test_reader_routes.py` reference them. (Checked by grep of both clients)
  - `prospects.py:136` prints the compiled query, with user search terms bound in, to stdout. Five such `literal_binds` prints go away with the endpoints.
  - Four `*SearchRequest` schemas go with them.
  - Before deleting: check access logs for callers outside these repos.
- **`commands/import_5x5coop_universal_person.py`** (430 lines): all six commands are commented out in `commands/__init__.py:154-159`. `normalize_json_fields` is still imported by `five_five/sync_5x5_company.py:26` and must move first. (Checked)
- **`commands/five_five/update_columns_5x5.py`** (134 lines): imported in `commands/__init__.py:51` but reportedly not registered. (Audit)
- **`log_first_result`** in `commands/sequencer/core.py:1912` (about 145 lines): no callers, only an import at `cli.py:43`. (Checked)
- **`search_companies_denorm`** in `services/opensearch_search.py:1471-1612` (about 142 lines): only `tests/test_search_companies_denorm.py` calls it. `build_multi_prefix_filter` is likewise test-only. (Checked)
- **About 18 schema classes** referenced only at their definition (about 190 lines). Largest: `HeyReachCampaignGet`, the four `*SearchRequest`, the four `*Minimal`. (Grep)
- `routes/smartpixl.py:1073-1118`: commented-out webhook, about 45 lines. `utils/permission.py`: `require_permissions_dependency` and `require_admin` have no route callers. (Grep)

Probable one-offs. Scheduling lives outside this repo, so check the Batch/cron job definitions before deleting any of these (Audit):

- `five_five/sync_{full_name,zipcode_id,naics_list,sic_list}_5x5.py` (479 lines): post-migration column fills. naics and sic differ in two tokens. If kept, one parametrised coordinator and worker is about 120 lines.
- `primary_tables/backfill_success_metrics.py` (288): reads a scratch table `_backfill_upids` that exists nowhere else.
- `primary_tables/recompute_success_metrics_disposition.py` (327).
- `primary_tables/fix_addresses.py` (868, six commands).
- `primary_tables/repair_missing_companies.py` (563).
- `sfdc/backfill_fields.py`, `dnc/backfill_devoutcomes.py`, `dnc/backfill_client_domains.py`, `smartpixl/backfill_groups.py`.
- `sequencer/update_schema.py`, `sequencer/delete_activity_records.py`, `survey_reorder.py`, `data_back_pull.py`, `sfdc/sync_country.py`, `dnc/sync_account_ids.py`.
- `smartlead_reset_rejected_flags` (its docstring says one-time repair).
- `_batch_task_metrics` and `_batch_contact_metrics` exist in three files, identical apart from variable names; `propagate_sf/mappings/success_metrics.py` is the live copy.

### 3. Search filters: one criteria object per index family (about 600-800 lines)

- `services/opensearch_search.py` (3,675 lines) restates each family's parameter list in the filter builder, again in every search function, then passes it `x=x`:
  - denorm family, 39 params: `_build_denorm_filters` (`:1105`), `search_prospects_denorm` (`:1248`), `search_companies_denorm` (`:1471`);
  - AIQ family, about 62 params: `_build_aiq_contact_filters` (`:1799`), `search_aiq_contacts` (`:1966`), `search_aiq_companies` (`:2222`).
- Pass-through `x=x,` lines by file: `services/opensearch_search.py` 201, `routes/aiq_primary.py` 123, `routes/five_five_universal_person.py` 78, `routes/sf_contact.py` 40, `routes/prospects.py` 33, `routes/company.py` 28, `routes/sf_company.py` 26. (Checked by script)
- The routes add a third copy: each filter is a `Body(...)` param, appears in a hand-written "any filter set?" expression, and again in the pass-through. Eight endpoints in six files, 415 `= Body(` params. `_has_value` is copy-pasted in six route files. (Audit)
- Replacement: one Pydantic model per family on a shared base, used as the request body and handed to the service.

  ```python
  class AiqContactCriteria(SearchBase):
      first_name: FieldFilter | None = None
      ...

  if not body.has_any_filter():
      return EMPTY
  results = await search_aiq_contacts(body, page, db=db, extra_filters=[...])
  ```

- What differs between endpoints, and must be preserved:
  - renames: `naics_code` → `naics`; `contact_zipcodes` → `zipcode_ids` or `zipcode_strings`;
  - emptiness rules: `is not None` for numbers, `_has_phone_value` in 5x5;
  - return tuple arity.
- Risk: medium. `search_utils.filter_params_for_search_fn` (`:585`) uses `inspect.signature` to drop unsupported kwargs and would need to switch to model fields. Four to seven test files call each function by keyword. The JSON request shape stays the same, but pin the emptiness gate with tests first.

### 4. Vendor reporting commands: shared error-report module (about 900 lines, up to 1,400)

- `commands/gtmetrix.py`, `semrush.py`, `yext.py`, `ctm.py`, `google/{gads,gsc,ganalytics,gmbdata}.py` each define `generate_error_id`, `log_error_to_redshift`, `get_sendgrid_api_key`, `get_default_recipients` and `send_error_report_email` (five definitions per file; `errorlog.py` has two), plus an inline-CSS HTML report. (Checked by def count)
- That is 120-190 lines × 8 files; one `commands/_vendor_report.py` of about 150 lines nets about 900. (Audit)
- `semrush.py:257-1193`: five `fetch_*` functions with the same skeleton (SOQL for active accounts, test-mode sample of 5, stats init, per-account request, CSV parse, upsert, three `except` arms). One driver plus five `(report_type, columns, row_mapper, table)` specs saves about 500. (Audit)
- The same 20-line date-range block sits in `google/gsc.py:441`, `ganalytics.py:759`, `gmbdata.py:636`; `gads.py:186` is a variant. (Audit)
- Differences: gtmetrix truncates to 250 chars; `property_id` means customer or property id; gsc's error id adds type and URL; report table columns differ.
- Risk: no tests for any of these. A personal email address is hard-coded as the default recipient; move it to config in the same PR.

### 5. Search execution tail in `opensearch_search.py` (about 250 lines)

- Five contact searches repeat count, `exists` append, collapsed body, `all_company_ids` / `unique_company_count` aggregations, extraction and the `has_more` maths: `search_prospects` `:960-1015`, `search_prospects_denorm` `:1383-1468`, `search_aiq_contacts` `:2148-2219`, `search_sf_contacts` `:2554-2603`, `search_universal_persons` `:2725-2756`. The random-cursor branch is repeated four times. The two company-collapse searches (`:1574-1612`, `:2381-2419`) are identical apart from field names. (Audit)
- Replacement: `_run_contact_search(index, filters, must_not, *, collapse_field, sort_resolver, postprocess, page) -> SearchResult`, driven by a small per-index spec.
- Differences: return tuple arity (4 to 7); SF joins company/account lookups afterwards; AIQ wraps the body in `_exclude_retired_contact_fields`; denorm adds an id tiebreak sort. Callers unpack positionally, so call sites change.
- Small extras in the same file: the include/exclude halves of `_build_first_name_filter` and `_build_state_filter`; the seven range lines at `:1948-1961`.
- Do after item 3; the criteria object makes this simpler.

### 6. Call-analysis generation jobs (about 400 lines)

- Commands `call_insights_generate.py`, `call_adherence_generate.py`, `call_adherence_engage_generate.py`, `gong_call_insights_generate.py` each carry identical `_now`, `_log`, `_heartbeat`, the cancel/gather wrapper (twice per file), `_claim` (conditional update or insert, swallowing error 1062), parked-count query, dry-run listing and summary line. `call_transcript_generate.py` shares the names. (Audit)
- Services repeat `_sf_row` (`call_adherence.py:441`, `call_insight.py:332`, `call_adherence_engage.py:973`), `_record_failure` (`:425`, `:316`, `:1045`; Gong variant at `gong_call_insight.py:300`), `_not_applicable`, `_person_name`, and the eight-line "completed" stamp. `call_insight.py:82-102` is a verbatim copy of `preprocess_turns` / `render_turns` from `call_adherence.py:65-96`. (Audit)
- Four models repeat `STATUS_*` plus the same nine generation columns.
- Replacement: a `GenerationState` model mixin, `services/generation.py` (`not_applicable`, `record_failure`, `mark_completed`, `claim`, `heartbeat`) and a shared `with_heartbeat()` (Gong already has one at `gong_call_insights_generate.py:227`).
- The Bedrock call itself is already centralised in `services/bedrock.py::converse_structured*`; nothing to do there.
- Cautions:
  - Talk Tracks are on hold: delete `call_adherence_generate.py` (256 lines) when they retire rather than refactoring it, and point the others at the shared module.
  - The Gong model has different column types and deliberately updates by id to avoid gap-lock deadlocks (`gong_call_insight.py:490`).
  - `_person_name` falls back to "Unknown" in one copy and `None` in another.

### 7. Smaller mechanical wins (about 100-200 lines each)

- **Get-or-404** (about 200): 118 lookup-then-404 pairs; "Strategy not found" appears 19 times. Local helpers already exist at `routes/appointment_email.py:121` and `routes/smartpixl.py:590`; promote one to `get_or_404(db, Model, id, detail)` with a sync twin (90 sync vs 307 async session dependencies). (Audit)
- **`search_utils.normalize_result`** (`:185-398`, about 120): five 40-line branches building the same 30-key dict. Replace with a per-source table of `key -> (candidate source fields)`. Fallback order differs per source and must be preserved. (Audit)
- **`search_utils` param converters** (`:438-728`, about 60): date-range unpack repeated five times, employees/revenue min/max three times. (Audit)
- **`routes/data_export.py:131-485`** (about 200 of 350): 16 thin options endpoints differing by field constant, source table and permission; a table-driven registration loop. Costs some readability and changes OpenAPI operation names. (Audit)
- **Sync vendor retry loops** (about 100): `services/smartlead.py:32-69`, `heyreach.py:36-84`, `unbounce.py:27-62`, `facebook.py:84-101` and `:122-140`. One `request_json(...)` with per-vendor fatal statuses. Side note: `unbounce.request` is `async` but uses a sync client and `time.sleep`. (Audit)
- **Extension `update-contact` / `update-company` / `update-lead`** (about 100): `routes/extension.py:614-677`, `:707-763`, `:817-873` share one scaffold. (Audit)
- **`routes/api/ignite_contact_api._build_contact_query`** (about 90): 13 "any-of" blocks that duplicate the already-imported `build_multi_case_insensitive_exact_filter`, and 8 numeric min/max blocks. (Audit)
- **Model pairs** (about 200): `universal_person` ↔ archive (74 of 83 lines match), `sf_event` ↔ `sf_task` (91 of 125), `sf_survey_response` ↔ history (73 of 82), via abstract declarative bases. (Grep/difflib)
- **Small duplicated helpers** (about 200 together): `_is_lock_error` / `_run_with_lock_retry` (`commands/smartlead/sync.py:651`, `sync_replies.py:88`); `_apply_survey_criteria` / `_apply_has_replied` (`commands/search_export.py:95`, `smartlead_export.py:56`); `s3_gzip_csv_reader` ×3; `_chunks` ×3; `_validate_hex_prefix` ×2.
- **Others**: `services/cleanser.py:449-528` two count methods (about 35); `routes/appointment_email.py:1853-1880` SendGrid send repeated in four endpoints (about 40); `main.py:155-245` six copies of a 401 `JSONResponse` with CORS headers (about 35); `CloudflareError` / `DynadotError` same class shape (about 30).

## Judged not worth doing

- **Talk track exception handlers** (`routes/talk_track.py`, about 175 lines, 25 `try:` blocks): mechanical, but the area is on hold. If done later, note there is no `exception_handler` in the app today, and a bare catch-all handler runs outside `CORSMiddleware`, so browsers would see a CORS failure instead of a 500.
- **`sequencer/core.py:967-1689` triple SF-contact criteria** (about 400 lines; `filters/criteria.py:276` and `:569` similar): this is the old Aurora flow, used only for calls (`cli.py:1306`). Delete it when calls move to OpenSearch.
- **`adherence_reporting` ↔ `adherence_engage_reporting`** (200 of 547 lines match): a fork of the dormant Talk Track report. Delete the original when it retires.
- **`data_export/export_contacts.py` vs `export_contacts_opensearch.py`**: two engines behind the `use-opensearch-endpoints` setting. Delete one once the flag is settled.
- **Generic CRUD router factory / generic command decorator**: instances differ too much to share a shape.
- **Shared pagination/sort dependency, `print` → logger, `itertools.batched`, CSV export helper**: consistency changes that remove almost nothing.
- **Salesforce audit-column mixin**: types, nullability and comments vary, so it would create Alembic autogenerate noise. A timestamps mixin already exists (`models/_timestampable.py`).
- **Settings object**: most `os.getenv` use is in `commands/google/*`, which item 4 already touches.
- **`main.py` router registration loop**: saves about 80 lines but hurts greppability.
- **`FILTER_METADATA` in `ignite_contact_api.py`** (about 880 lines): it is data and its output is a public API contract.

## Not examined

`app/prompts`, `app/constants`, `services/strategy_change_detector.py` body, `opensearch_search.py:3199-3675`, `routes/transcription_job.py`, `strategy_removal.py`, `data_ingestion/mapping.py`, `dnc.py`, `sequence.py`, `commands/sequencer/cli.py` ↔ `prospect_upload.py`, and `tests/` (about 130k lines, not audited at all).

## Suggested order

1. Fix the three un-awaited deletes.
2. Item 1 (SF sync) and the certain part of item 2 (dead code): largest, best tested, least likely to change behaviour.
3. Items 3 then 5 (search), with emptiness-gate tests first.
4. Item 4 (vendor reports), adding tests as part of the work.
5. Items 6 and 7 opportunistically, when the files are next touched.
