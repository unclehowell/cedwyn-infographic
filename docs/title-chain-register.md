# Parcel title-chain register (stream step 2)

Status: DRAFT schema, proposed by Claude 18 Dec 2026 under cedwyn-hive#51. Nothing here is a finding.

## Purpose
One row per instrument or registry event, per parcel, so every parcel can show a complete title chain and every step of the chain points at catalogue evidence or is marked GAP. The same row feeds the 3D Wales beat and the Argentina museum beat, so the stream write-back is one edit, not six.

## Rules
1. Parcel first: every row names a parcel (tithe no., OS field no., HMLR title no., Parcel A/B/woodland/green) or says `parcel_not_identified` with what would identify it.
2. Source state is explicit: `instrument_inspected`, `plan_inspected`, `register_entry_inspected`, `recited_in_judgment_or_register`, `reported_by_party`, `not_inspected`. Only the first three support a chain link.
3. Rights (easements, tenancies, licences) and possession are different `kind` values from ownership. Never merge them.
4. Unplaced geometry stays unplotted. No boundary is drawn without a primary plan.
5. Description and interpretation are separate fields; interpretation is signed, dated and versioned.
6. Unknown is a value: `status: gap` with `settling_record`.
7. Existing identifiers and history are preserved; rows are appended, not rewritten.

## Files
- `data/schema/title_chain_row.schema.json`: JSON Schema for a row.
- `data/title_chain_register.seed.json`: seed rows. Every row is `not_inspected` or `recited`; none is a chain link yet.

## Write-back links
Each row carries `catalogue_ids`, `chronology_ref`, `wales3d_beat`, `argentina_record_id` and `artefact_ids`. A stream step closes only when each is set or `GAP`.
