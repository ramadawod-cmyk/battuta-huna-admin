# battuta-huna-admin

Content admin for Battuta Huna (sites, cities, images, sync staging → production).

## Netlify environment variables (both admin sites)

| Variable | What it is |
|---|---|
| `ADMIN_PASSWORD` | The admin login password, checked server-side by every admin function. Mark it **secret**. Without it, all admin requests are refused. Use a new password, not the old one that was in the page source. |
| `SUPABASE_URL` | Supabase project the admin edits (staging). |
| `SUPABASE_SERVICE_ROLE_KEY` | That project's service role (secret) key. Mark it **secret**. Falls back to `SUPABASE_ANON_KEY` if unset. |
| `PROD_SUPABASE_URL` | Production Supabase project (target of "Sync to production"). |
| `PROD_SUPABASE_SERVICE_ROLE_KEY` | Production's service role (secret) key. Mark it **secret**. Falls back to `PROD_SUPABASE_ANON_KEY` if unset. |

Service role keys bypass Row-Level Security, so the database tables can block the public anon key.
Never expose them to the page.