# Vehicle record contract — schema 1

The canonical adopter record is state/vehicle.json. The source ships only templates/vehicle.json; the blank template is not a real vehicle. A private repository represents one vehicle, not an owner fleet. Use separate repositories for other vehicles. JSON is for durable, structured storage; the owner may interact in ordinary language.

Vehicle identity fields: make, model, year, market, trim, powertrain, engine, transmission, drivetrain and acquisition. Unknown values are null. A distance observation records numeric value >= 0, unit mi or km, date and evidence; unknown is null, never 0. Odometer is not assumed equal to engine mileage. Preserve prior observations and units; do not silently convert.

Records arrays:
- sources: id, title, origin/reference, applicability, retrieval date, and evidence type (manufacturer, official, observed, owner-reported, third-party, unverified).
- events: id, date or null, distance or null, type, description, components, evidence_refs, status and optional supersedes. Distinguish planned, reported-performed, verified-performed, cancelled. A verified event requires actual supporting evidence; no AI inference of physical completion.
- problems: id, observed symptoms, codes if observed, hypotheses, tests/results, evidence_refs, status (open, investigating, repair-planned, reported-repaired, verified-resolved, recurring), related event IDs. DTC is not proof of root cause.
- work: id, objective, state (planned, in-progress, paused, awaiting-verification, closed, cancelled), prerequisites, completed steps with evidence, next step, safety notes, parts and measurement/source references. Rebuilds may span sessions. Closure requires owner-reported completion and applicable verification; unknown evidence stays unknown.
- parts: id, manufacturer/part number when known, applicability evidence, status (candidate, ordered, received, installed, removed), related event; no assumed compatibility or installation.
- modifications: id, description, status, evidence_refs, date/distance if known, acquired-with-vehicle indicator when known; distinguish unknown prior history from installation by current owner.
- maintenance: id, item, applicability, interval and units, source_refs, last_serviced_event and last_replaced_event separately, due status (unknown, not-due, due, overdue) only when supported. Missing history does not establish overdue.
- handoff: open work IDs, next actions, uncertainty, outstanding operation IDs.
- receipts: operation_id, target and prior revision, effect summary, affected record IDs, outcome (verified, failed, blocked, uncertain), evidence references and date. Actual resulting Git revision is read externally; never embed a self-referential enclosing commit.

Each array record has a stable unique id (receipts use operation_id); references resolve within this installation or to explicitly authorized external evidence. Preserve historical events, corrections and meaningful transitions rather than rewriting history. Validate before mutation, then read back; corrections reference prior record, and Git preserves previous revisions. For safety-critical specifications, cite exact applicable manufacturer material or mark unverified and stop affected guidance. Store no secrets. Do not infer physical safety from JSON validity.
