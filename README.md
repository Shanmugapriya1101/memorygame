# memorygame
# Pair Garden — Memory Game, version 2

HTML/CSS/JavaScript frontend, Supabase Auth and PostgreSQL backend. Cloudflare Pages can serve the `web` folder within its free plan. Hosting and database free quotas still apply.

## What changed

1. Home opens first. Log in / Sign up appears at the top right. After login it becomes a profile icon that remains in the sticky header on every screen, including gameplay. Click it to see username, Player ID and Log out. Opening the profile does not pause the game timer.
2. Signup and login require only a username and password. Player ID is generated automatically. No personal email, phone number or name is requested. Signup includes an acknowledgement that password recovery is unavailable. There is no Forgot password flow.
3. Ten themes are available, including Clothes and Fashion, Underwater Treasure, Enchanted Kingdom and Retro Arcade. Gameplay, scoring, difficulty levels and history remain supported.

## New project setup

1. Create a Supabase Free project.
2. Run ALL of `database/setup.sql` ONCE in SQL Editor on the new project, before creating accounts.
3. In Authentication → Sign In / Providers → Email (labels can vary), keep the email/password provider enabled but turn OFF **Confirm email**. This is required for username-only accounts. Keep email security notification sends disabled for these non-deliverable account addresses. The game does not use email sending, SMTP, magic links or recovery.
4. Copy your project URL and PUBLIC publishable key (or legacy anon key) into `web/config.js`. Never put a secret/service_role key there.
5. Add your PNGs using the asset table below.
6. Serve `web` locally or deploy its contents to Cloudflare Pages.

### How username-only accounts work

Supabase's password API takes an email-shaped identifier. `web/account.js` converts a username into a non-deliverable INTERNAL identifier, e.g. `Shaya` → `shaya@players.pairgarden.invalid`. Players never supply an email and no messages are sent. The reserved `.invalid` domain is deliberately not an actual inbox. Do not replace it with somebody else's email/domain. The signup database trigger checks that the internal identifier matches the username.

Usernames contain 3–24 ASCII letters, numbers or underscores and are case-insensitive. Passwords are case-sensitive, at least eight characters in the UI, and handled/hashed by Supabase Auth. Match your project's configured password policy to these rules or explain any stricter rules to players.

A Player ID is an automatically generated UUID, separate from the authentication user UUID; it is displayed in the profile and on signed-in Home. It does not replace the password.

Forgetting credentials does not delete stored scores, but the app cannot grant access to that account without the credentials. A new account starts separate history. This app collects no recovery contact details; it does not promise total anonymity from the hosting provider's normal logs.

## Upgrading an existing version 1 project

Do NOT rerun `setup.sql`, delete tables, or create replacement accounts if you want to keep history.

1. Keep the existing `web/config.js` values and your existing PNG folders when replacing the frontend with this version.
2. Run `database/upgrade_v2.sql` in SQL Editor. It adds the four theme values and updates the signup trigger, preserving players, Player IDs and game history.
3. Turn OFF Confirm email as described above.
4. If old accounts were created using real email addresses, run the owner-only migration below once. It replaces their sign-in identifiers with username-derived labels while retaining their authentication UUIDs, passwords, Player IDs and results. New accounts created with version 2 do not need this step.
5. Deploy the updated `web` contents and test logging in using an existing username and password.

### Migrating existing email-based accounts

This is a local administrative script, not website code. Node.js 18+ is required, with no npm dependencies. Use a Supabase server secret key (or legacy service_role key) ONLY in your local terminal. Never copy it into `web`, a screenshot, or a public repository.

In PowerShell, from the `memory-game` folder:

```powershell
$env:SUPABASE_URL = "https://YOUR_PROJECT.supabase.co"
$env:SUPABASE_SECRET_KEY = "YOUR_SERVER_SECRET_KEY"
node tools/migrate-accounts.cjs
```

The default run only lists usernames needing conversion and makes no changes. After reviewing that list:

```powershell
node tools/migrate-accounts.cjs --apply
Remove-Item Env:SUPABASE_SECRET_KEY
```

The script checks for conflicts before updates. If a network failure interrupts a run, it reports failure and can be rerun; already migrated users are skipped. It does not delete users or change passwords. It updates only users with a matching row in this game's players table. Existing admin records or unrelated auth users are not changed. The game should use its own Supabase project.

## Add your artwork

Each theme directory needs individual images `1.png` through `24.png` and a background named `playfield.png`. Filenames and folder names are case-sensitive when hosted.

| Theme shown in the game | Folder inside `web/assets/themes/` |
|---|---|
| Space | `space` |
| School | `school` |
| Food | `food` |
| Animals | `animals` |
| Emoji | `emoji` |
| Flower | `flower` |
| Clothes and Fashion | `fashion` |
| Underwater Treasure | `underwater` |
| Enchanted Kingdom | `enchanted` |
| Retro Arcade | `retro` |

Example: `web/assets/themes/fashion/1.png` and `web/assets/themes/fashion/playfield.png`.

Copy PNGs out of your original theme folders; do not use the PDF or ZIP as a website asset. Your icons can keep their backgrounds. Until your files are added, emoji placeholders and theme colour backgrounds appear. Your custom artwork is not included in this ZIP because it was not provided with this code-edit request.

Easy uses icons 1–12 twice (24 cards), Medium 1–18 twice (36 cards), and Hard 1–24 twice (48 cards).

## Run locally

From inside `web`:

```bash
python -m http.server 5500
```

On Windows, `py -m http.server 5500` also works. Visit `http://localhost:5500`. VS Code Live Server is another option. Do not just double-click the HTML file. Supabase and the Supabase JS CDN require internet access.

Home and previews can open before login; Start Game and History prompt for login. Guest selections are stored in the browser and carried into the account if selected during the current visit. Signed-in selections are saved in the database.

## Publish

Upload only the CONTENTS of `web` to a Cloudflare Pages Direct Upload project, with `index.html` at the root. Keep `assets/themes` intact. Do not publish `tools`, `database` or `tests`. Use the supplied free Pages subdomain. If using GitHub integration, publish the `web` directory with no build step. Keep your configured project URL/public key when redeploying.

The free plans can pause or restrict service when inactivity/usage limits apply. Check current provider terms; this is not a promise of unlimited free uptime.

## Game rules and scoring

The server shuffles the hidden deck, checks card flips and matches, records attempts and computes scores. Matching cards disappear but retain their spaces. Mismatches flip back after a delay. Players can replay the same theme/level directly from Results or return Home.

Score = `round(1000 × weight × accuracy / (1 + seconds / reference))`.

Accuracy = matches / (matches + mismatches). Easy weight/reference = 1/60; Medium = 1.5/120; Hard = 2/180. Time is server wall-clock time, rounded up to seconds with a minimum of one second. Network delays count toward elapsed time; use a stable connection.

History stores completed and unfinished attempts, paginated 50 at a time. Best scores and totals use all records. Refreshing and resuming keeps the timer running. Leaving through the game's Home button marks the attempt abandoned. Starting a new game abandons the account's prior unfinished game. Logging out leaves an unfinished game available to resume later. Concurrent play across multiple tabs/devices is not supported.

Database Row Level Security limits reads to the signed-in player's own rows. Direct result writes and hidden-deck reads are denied; authenticated functions check ownership. There is no global leaderboard or complete anti-bot protection.

## Files

- `web/`: the deployable website.
- `database/setup.sql`: new projects only.
- `database/upgrade_v2.sql`: existing version 1 projects.
- `tools/migrate-accounts.cjs`: optional local owner-only upgrade of existing email accounts.
- `tests/`: database, interface, username and migration checks.
- `VALIDATION.md`: what was actually tested and the remaining live setup checks.

## Official references

- https://supabase.com/docs/reference/javascript/auth-signup
- https://supabase.com/docs/guides/auth/general-configuration
- https://supabase.com/docs/reference/javascript/auth-admin-updateuserbyid
- https://supabase.com/docs/guides/database/postgres/row-level-security
- https://developers.cloudflare.com/pages/get-started/direct-upload/
