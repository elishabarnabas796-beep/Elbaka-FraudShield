# Elbaka FraudShield

The site is a static installable PWA. Cloudflare Pages hosts the files and a Pages Function accepts reports into a D1 database. The checker remains safety guidance only; it does not query a fraud database.

## Local preview

From this folder in the VS Code terminal:

```powershell
npx.cmd --yes wrangler@latest d1 migrations apply fraudshield-reports --local
npx.cmd --yes wrangler@latest pages dev ./public --port 8788
```

Open `http://localhost:8788`. Stop the local server with `Ctrl+C`.

## Publish on Cloudflare Pages

1. Sign in to Cloudflare from this folder:

   ```powershell
   npx.cmd --yes wrangler@latest login
   ```

2. Create the D1 database:

   ```powershell
   npx.cmd --yes wrangler@latest d1 create fraudshield-reports
   ```

   Copy the returned database ID into `wrangler.toml`, replacing the placeholder `database_id`.

3. Create the production database table:

   ```powershell
   npx.cmd --yes wrangler@latest d1 migrations apply fraudshield-reports --remote
   ```

4. Create the Pages project once:

   ```powershell
   npx.cmd --yes wrangler@latest pages project create elbaka-fraudshield --production-branch main
   ```

5. Deploy the site and its function:

   ```powershell
   npx.cmd --yes wrangler@latest pages deploy ./public --project-name elbaka-fraudshield
   ```

Wrangler will print the public `pages.dev` address. Cloudflare Pages Functions require Git integration or Wrangler deployment; dashboard drag-and-drop alone does not deploy the report function.

## Reports and retention

Reports are not publicly readable. To review them, open the D1 database in the Cloudflare dashboard and run:

```sql
SELECT category, description, created_at
FROM reports
ORDER BY created_at DESC;
```

The privacy notice promises manual deletion within 90 days; it is not automated. To remove reports older than 90 days, run:

```sql
DELETE FROM reports
WHERE julianday(created_at) < julianday('now', '-90 days');
```

Cloudflare D1 has free-tier usage limits; check Cloudflare's current limits before launch. The report endpoint validates fields and has a honeypot, but does not include CAPTCHA or automatic rate limiting. Add Cloudflare Turnstile or an equivalent abuse control before promoting the form widely.

The checker does not verify whether a number, account, or website is fraudulent. Do not ask visitors for passwords, codes, account numbers, or identifying details.
