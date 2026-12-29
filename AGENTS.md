# AGENTS.md — ZQM-Computing/geospatial-api-reference

## Identity
- Repository: `ZQM-Computing/geospatial-api-reference`
- Brand context: ZQM Computing; verify actual ownership for shared or legacy components.
- Visibility at installation: public.
- Repository role: Public FastAPI/PostgreSQL/PostGIS reference implementation of OGC API – Features, with synthetic in-memory sample mode and optional PostGIS-backed GeoJSON endpoints; an educational/prototyping reference, not a conformance certification.

## Institutional context
This is a public repository: include only approved public information. Do not copy private institutional records, client data, internal architecture, private endpoints, or operational details here. Request authorized context from the owner if nonpublic decisions are needed.

## Rules
1. Read this file, README, contribution guidance, local instructions, and relevant source before changes. Stricter local instructions take precedence.
2. Preserve disclaimers, privacy/licensing notices, synthetic-data labels, evidence limitations, and statements of what the system does not prove.
3. Do not invent capabilities, metrics, provenance, test results, production readiness, live hosting, scheduled events, checkout, fulfillment, or deployment state.
4. Treat public-domain status, public-record access, license terms, and redistribution rights separately. Verify source/field rights and privacy before acquisition, transformation, display, or publication.
5. Keep secrets, credentials, private infrastructure identifiers, client-confidential data, protected personal information, and unverified internal endpoints out of source, logs, fixtures, builds, and public artifacts.
6. Distinguish observations, derived estimates, synthetic fixtures, and AI inferences. Record provenance, version, CRS/units where relevant, lineage, coverage gaps, uncertainty, and review state.
7. Make scoped, reversible changes. Read before writing; record branch/commit; fetch changed files again and verify. Never claim checks not run.
8. No merge, deployment, DNS, production settings/data, secret changes, repository visibility/ownership/archive changes, or recurring costs without explicit authorization.
9. Run relevant checks only; report skipped checks accurately.
10. Keep Computing and Labs distinct. Cross-brand dependencies require explicit ownership, interface, and data-flow contracts.

## Acceptance
- Confirm scope and behavior from current source, not the repository name alone.
- Update docs/provenance when interfaces, schemas, datasets, procedures, or public claims change.
- Report outcome, evidence, blockers, and next action.

## Repository-specific operating boundaries
- Keep bundled synthetic sample data explicitly labelled synthetic and isolated from observed/customer datasets.
- Preserve the distinction between sample mode and PostGIS mode. Verify the actual schema, database, and environment before claiming behavior beyond the documented sample backend.
- Passing tests does not establish full OGC API – Features conformance, production readiness, deployment, or compatibility with arbitrary PostGIS schemas.
- This is a public repository: do not add private ZQM Wiki links, internal endpoints, Project Volusia data, or client-confidential material.
