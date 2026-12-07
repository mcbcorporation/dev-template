# McB OS Data Pipeline Standards

Governing standards for `mcbos-data-pipelines` (the Git repo backing
`adf-mcbos-shared-prod`). These are working decisions made for this specific
infrastructure — grounded in DAMA-DMBOK2 principles but not a restatement of
the book itself. See `azure-naming-standard.md` for the general McB OS naming
convention this repo inherits.

## Scope of this pipeline

`adf-mcbos-shared-prod` is cross-company, shared data integration
infrastructure — not scoped to any single operating company (BCC, OMW, or
future acquisitions). It exists to land ERP source data into
`db-mcbos-shared-prod` so the McB OS app reads from a stable staging layer
instead of connecting directly to source ERPs.

## Naming

Follow `<type>-mcbos-<component>-<env>` from `azure-naming-standard.md`.
Cross-company shared infrastructure uses `component = shared`
(e.g. `adf-mcbos-shared-prod`, `sql-mcbos-shared-prod`,
`db-mcbos-shared-prod`). Do not invent a new component name for
infrastructure that serves all companies — reuse `shared`.

## Schema-per-source pattern (not database-per-source)

`db-mcbos-shared-prod` holds **one schema per ERP source**, not one database
per source:

- `spectrum.*` — Spectrum tables (e.g. `spectrum.VN_VENDOR_MASTER_MC`)
- Future sources (e.g. a Global Shop or other ERP from a future acquisition)
  get their own new schema — never merged into an existing source's schema,
  and never split into a separate database by default.

Rationale: one database keeps cross-source/cross-company reporting a simple
join, and one Linked Service target instead of many. This was a deliberate
choice over per-source database isolation, made when only one source
(Spectrum) existed and volume was unknown.

**Do not split a schema into its own database** unless resource contention
(vCore/DTU throttling under concurrent load, not just data volume) has
actually been observed and documented. Volume alone is not sufficient
justification — Azure SQL General Purpose scales to several TB per database.

## Credentials

- Never hardcode connection strings, passwords, or keys in pipeline JSON,
  linked service definitions, or any file in this repo.
- Each ERP source gets its own dedicated, least-privilege (ideally
  read-only) SQL account. Never reuse another integration's existing
  credentials (e.g. do not reuse the AP Invoice automation's Spectrum
  login for this pipeline).
- All secrets are stored in Azure Key Vault and referenced by name only.
  If a linked service needs a secret, reference the Key Vault secret URI —
  do not paste the value into ADF's UI-stored fields where avoidable.
- Prefer Managed Identity auth (ADF's system-assigned identity) for Azure SQL
  targets once the pipeline is proven stable. SQL auth is an acceptable
  fallback during initial build/testing.

## Network access to on-prem/firewalled sources

Sources behind a firewall that only allowlists a specific static IP
(e.g. Spectrum via Dexter Chaney, IP `149.154.7.246`) require a
**Self-Hosted Integration Runtime (SHIR)** installed on a machine whose
outbound traffic already egresses from that allowlisted IP. Do not attempt
to replicate SSH-tunnel patterns used by other apps (e.g. the AP Invoice
automation's `paramiko`/`sshtunnel` approach) inside ADF — SHIR is ADF's
native mechanism for this and makes a tunnel unnecessary if placed on the
correct machine.

## DII metadata documentation (DAMA-DMBOK2 Ch. 8, Section 2.4.1)

Before merging any new Linked Service, dataset, or pipeline mapping, document:

- Source structure and target structure (business and technical definitions)
- Transformation/mapping rules applied (if any)
- Which Business Glossary term IDs (BG-###) the source/target fields map to,
  where applicable — do not silently rename or reinterpret a field without
  a glossary cross-reference.

This documentation should live alongside the pipeline definition in this
repo (e.g. a `docs/` folder per source), not only in chat history or
someone's memory.

## Environment status (update as this changes)

As of the pipeline's initial build: this is production infrastructure
(`-prod` in all names) but **no application yet depends on it** — the McB OS
app and other consumers still read Spectrum directly. This means pipeline
changes currently carry low operational risk. That will no longer be true
once any consumer is cut over to reading from `db-mcbos-shared-prod` instead
of a source ERP directly — at that point, treat changes to this repo with
the same review rigor as any other production dependency, and revisit
whether auto-pause on the staging database should be disabled.

## Tags

All resources tagged: `project=mcbos`, `company=shared`, `environment=prod`
(or `stg` if a staging-tier ADF is ever added alongside this one).

## Recorded exceptions

> **Source note (dev-template):** The text above is the committed copy from
> `mcbcorporation/pw-spectrum-sync` (2026-11-06). The canonical file has
> since gained dated exceptions, but it was never committed — every repo
> that "has" it holds a symlink to a path on one person's machine. The two
> exceptions below are reconstructed from
> `mcbcorporation/mcbos-data-pipelines` `docs/spectrum/README.md`, which
> says they were recorded here. Replace this section with the canonical
> wording if it differs.

- **Spectrum load mechanism (2026-11-06, confirmed with the ProjectWorks
  side).** "Spectrum ingestion pipelines use a standalone Azure Function
  reusing the existing SSH tunnel instead of ADF+SHIR, until a Windows host
  is provisioned on that network." The SHIR needs a Windows host, and the
  only machine on the `149.154.7.246` network is Linux. Applies to future
  Spectrum pipelines too. Revisit once a Windows host exists.
- **Spectrum credentials (2026-11-06, reconfirmed 2026-11-12).** The Spectrum
  staging pipeline runs under the shared `MCBAdmin` login as an explicit,
  dated exception to "each ERP source gets its own dedicated account." A
  dedicated read-only `spectrum_staging_reader` login has been requested
  from Spectrum/Dexter Chaney. Because no DB-level grant backstops column
  restrictions under this login, any column exclusions must be enforced by
  an explicit SELECT column list in the loader — never `SELECT *`.
