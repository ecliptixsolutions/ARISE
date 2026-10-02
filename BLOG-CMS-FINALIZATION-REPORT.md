# Blog CMS Finalization Report

## Status

The Blog CMS code path is implemented. The remaining production step is database migration plus one admin seed run.

## Safe SQL / Migration

Use the existing non-destructive migration command:

```bash
cd hostinger-api
npm run migrate
```

What it does:

- Executes `CREATE TABLE IF NOT EXISTS` statements from `hostinger-api/schema.sql`
- Includes the new `blogs` table
- Does not run `DROP`, `TRUNCATE`, or `DELETE`
- Verifies expected tables, including `blogs`

Destructive: NO

## Seed

After deploying the frontend/API with these changes and logging in as Super Admin:

1. Open `/admin/blogs`
2. Click `Seed Existing Blogs`

Expected bundled blogs: 67

The seed endpoint uses `slug` as the unique key:

- Missing slug: insert
- Existing slug: update
- Duplicate blog records: not created

## Read-Only Verification

After migration and seed:

```bash
cd hostinger-api
npm run check:blogs
```

This only runs `SHOW TABLES` and `SELECT` checks.

Expected:

- `blogs table exists: YES`
- `final database count: 67`
- `duplicate slug groups: 0`
- `missing title: 0`
- `missing slug: 0`
- `missing content: 0`

## API Checks

Use lightweight requests after deploy:

```bash
curl https://arise-api-bqvq.onrender.com/api/blogs
curl https://arise-api-bqvq.onrender.com/api/blogs/laparoscope-fogging-and-moisture-diagnosis
```

Expected:

- `/api/blogs` returns published blog records
- `/api/blogs/:slug` returns the matching article

## Important

Seed from the deployed production admin page, not a local dev page, so thumbnail URLs resolve to deployed static assets rather than local development paths.
