# App Building CI

Public runner for the App Building factory worker. This repo exists so the
worker uses **unlimited public-repo Actions minutes** instead of consuming the
2,000 min/month private-repo allowance of `Modather22222/App-Building`.

The source app stays private in `Modather22222/App-Building`. This repo holds
only the worker workflow, the build scripts and the generation templates.

## Secrets required (repo Actions secrets)

- `SUPABASE_SERVICE_ROLE_KEY`
- `B2_ARTIFACT_KEY_ID`
- `B2_ARTIFACT_APP_KEY`
- `B2_BUCKET`
- `B2_S3_ENDPOINT`

(These are the same values used previously in the private repo's worker.)

## Dispatch

`request-build` edge function sends a `repository_dispatch` event of type
`build-requested` with `client_payload: { project_id, model }` to this repo.
