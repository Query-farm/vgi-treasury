# Changelog

## 0.2.1 (2026-12-06)

- Dependency updates:
  - Bump ruff from 0.17.4 to 0.17.6 in the python group (#6)

## 0.2.0 (2026-11-25)

- Speaks VGI protocol 3.4: require vgi-python `>=0.55.2,<0.56`; uv.lock re-locked. This release
  needs Haybarn 2.0.1 (or stock DuckDB 2.0 with `INSTALL vgi FROM query_farm`): Haybarn 2.0.0
  loads a 3.3 `vgi` extension that cannot attach it.
- SQL tests run on haybarn-unittest 2.0.1rc3 (CI and Makefile).
- `serve` extra includes `vgi-python[http,oauth]`; the Docker image installs it, so the image runs in
  Orchard hosted mode (`VGI_ORCHARD_HOSTED=1` with VGI_JWT_ISSUER, VGI_JWT_AUDIENCE,
  VGI_JWT_JWKS_URI and VGI_SIGNING_KEY). The Docker HEALTHCHECK uses `HEAD /health`, which
  stays anonymous in hosted mode.

## 0.1.3 (2026-11-16)

- Bump vgi-python to 0.52.2.
- Requires Python 3.14 (CI, Docker image and tooling moved to 3.14).

## 0.1.2 (unreleased)

- Docs link to Treasury Fiscal Data: the catalog documentation now ends with a
  "Sources and references" section linking the upstream service and its API
  documentation (VGI183).
- The `main` schema comment is now a short one-line summary, so the schema's
  `vgi.doc_md` adds detail instead of repeating it (VGI102).
- The catalog's executable example now calls the worker instead of only
  querying DuckDB's own catalog (`duckdb_functions()`): `treasury.main.datasets()` looks up the endpoint behind debt_to_penny.

## 0.1.1 (unreleased)

- The catalog comment (the one-line description directories show, VGI001) is now
  a short plain-text sentence of at most 300 characters saying what data the
  worker covers. The long-form Markdown documentation remains in the catalog's
  `vgi.doc_md` tag and agent guidance in `vgi.doc_llm`.

## 0.1.0 (unreleased)

Initial worker generated from the VGI starter template.

- Composed examples: debt_to_penny × public_debt_transactions (daily debt change
  reconciled with issues minus redemptions), operating_cash_balance × debt_to_penny
  (TGA cash as a share of debt) and records × fields (a raw record labelled field by
  field), plus a composed agent task, SQL tests and a README example.
- Fix: live HTTPS requests failed certificate verification on Python builds whose
  OpenSSL CA bundle lacks the Treasury chain's root (uv's standalone Python on macOS);
  requests now verify against the operating system trust store via truststore.

Targets: vgi-python 0.51 · VGI protocol 3.3 · Haybarn 2.0.0rc11 · vgi-lint-check 2.x (unpinned)
