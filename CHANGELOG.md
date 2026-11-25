# Changelog

## 0.4.3

- Extract NBB financial rows with the patched PDF.js legacy build, removing the outdated PDF.js and Canvas dependencies of pdf-parse.

## 0.4.1

- Infer DuckDB parameter types so numeric pagination, booleans, and null values bind correctly.
- Run the activity lookup regression test against an isolated database without requiring environment variables.
- Add coverage for mixed-type writes and paginated reads.

## 0.4.0

- Update dependencies, including DuckDB 2, dotenv 18, Prisma 7, TypeScript 7, and Vitest 5.
- Refresh the lockfile and replace private Artifactory URLs with public npm registry URLs.
- Resolve dependency audit findings.

## 0.3.1

- Fix CI typecheck: use `moduleResolution: bundler` so extensionless imports stay Next.js-compatible

## 0.3.0

- Load KBO open-data `activity.csv` into `Activity` (NACE-BEL codes)
- `listEnterprisesByNaceCode` — paginated enterprise list by NACE code (enterprise + establishment activities)
- Indexes on `(naceCode, naceVersion)` for list queries
- Script: `npm run load:activity`
- Branch CSV loader (`070_load_branch`) wired into `load:all`; treat `9.*` entity numbers as Branch
- Hardened contact/denomination/address loaders (streaming batches, entity-type detection, FK fallbacks)
- Helper script: `npm run load:missing`

## 0.2.0

- NBB CBSO Authentic Data Query client: `fetchCompanyFinancials`, `checkNbbConfigured`
- Fetch last N fiscal years of revenue, net result, and computed margin from annual account rubrics
- Env: `NBB_CBSO_SUBSCRIPTION_KEY`, optional `NBB_CBSO_BASE_URL`

## 0.1.1

- Remove `.js` import extensions for Next.js `transpilePackages` compatibility

## 0.1.0

- Initial standalone release extracted from monday2.0
- Dedicated KBO Postgres schema and baseline migration
- ETL loaders ported from root `kbo/` scripts
- Lookup service: `lookupByEnterpriseNumber`, `lookupByName`, `lookupByVatNumber`
