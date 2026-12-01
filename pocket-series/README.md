# Pocket Series — Pokémon TCG Pocket Community

A responsive, GitHub Pages-ready fan community website with tournaments, a player directory, rankings, deck sharing, Discord OAuth, tournament registration and match reporting. It uses vanilla HTML/CSS/JavaScript and Supabase for its optional live backend.

> Unofficial fan community. Not affiliated with or endorsed by Nintendo, Creatures Inc., GAME FREAK inc. or The Pokémon Company. Pokémon names and trademarks belong to their respective owners.

## Files

```text
pocket-series/
├── index.html             # Main site and all sections
├── styles.css             # Theme and responsive layout
├── app.js                 # UI logic and Supabase integration
├── config.js              # Main editable settings
├── privacy.html           # Privacy notice starter — review before launch
├── assets/favicon.svg
├── supabase/schema.sql    # Tables, views and row-level security
├── .nojekyll
├── .gitignore
└── README.md
```

## Quick customisation

Edit `config.js` to change the site name, announcement bar, homepage introduction, Discord invite and Supabase settings. Edit the CSS variables at the top of `styles.css` to change the colours. Demo players and events are sample data in `app.js` and appear until Supabase is enabled.

## Run locally

Use a local server because the project uses JavaScript modules:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`.

## Enable the live features

1. Create a project at [Supabase](https://supabase.com/).
2. In Supabase SQL Editor, run the entire `supabase/schema.sql` file.
3. Copy the Project URL and anon/publishable key from Project Settings → API into `config.js`.
4. Set `enableBackend: true`.
5. In Supabase Authentication → Providers, enable Discord.
6. Create a Discord application at [Discord Developer Portal](https://discord.com/developers/applications), then follow Supabase's current Discord-provider instructions to enter the client ID and client secret. Add the Supabase callback URL displayed in Supabase to the Discord OAuth redirect URLs.
7. Add both your local development URL and deployed GitHub Pages URL to Supabase Authentication → URL Configuration → Redirect URLs.

**Security:** `config.js` is public. It may contain only the Supabase anon/publishable key. Never commit a Supabase `service_role` key, Discord client secret, passwords or other private credentials. Discord secrets belong only in Supabase provider settings. Row-level security is enabled in the supplied schema.

## Staff access

A user must sign in once to create their profile row. Find their UUID in Supabase Authentication → Users, then run this in SQL Editor:

```sql
update public.profiles set role = 'admin' where id = 'USER-UUID-HERE';
```

Use `moderator` for a moderator. Keep admin access limited to trusted operators. Staff can create tournaments from the website; match approval and moderation can be performed from Supabase Table Editor by a trusted staff operator. Do not expose service-role credentials.

## Tournament setup

Staff can use **New tournament** on the website. Alternatively, insert a row in the `tournaments` table. Only published tournaments appear publicly. Event statuses supported: `Coming soon`, `Registration open`, `Registration closed`, `In progress`, `Completed`, `Cancelled`.

## Match reports and rankings

Signed-in players can report a match by entering their opponent's profile UUID. Reports are inserted as `pending`; staff review them in Supabase Table Editor by changing status to `approved` or `rejected`. Only approved matches count towards the public player statistics view. The starter leaderboard awards 30 points per approved win. Adjust this scoring formula in the `public_player_stats` view in `schema.sql` if your rules differ.

## Deploy to GitHub Pages

1. Create a GitHub repository.
2. Upload the *contents* of this folder to the repository root.
3. Go to Settings → Pages.
4. Select **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
5. Add the published GitHub Pages URL to Supabase's allowed redirect URLs.

## Scope and limitations of this release

- Included: responsive public website, tournament creation by staff, player profile creation/editing, Discord OAuth integration, tournament registration, deck publishing, match report submission, staff role foundation, database schema and RLS.
- Staff review: moderators/admins have an in-site pending match review panel to approve or reject results. Tournament and profile administration beyond the included tournament creation flow can also be managed through Supabase Table Editor.
- Brackets: automated bracket generation, round advancement, standings and live match sync are not included yet; this version supports event registration and reviewed match results, not automatic bracket progression.
- External verification: Limitless account linking/verification is not included; it requires a supported public API or an agreed verification method. Do not assume an unofficial endpoint is stable.
- No official Pokémon TCG Pocket game integration is implied.

## Before public launch

Replace the Discord invite. Update `privacy.html` with your real contact details, retention/deletion process and accurate description of your data handling. Test OAuth, registration, RLS and match review with test accounts. Add moderation rules and a dispute process. Use only assets you have permission to use. This starter privacy notice is not legal advice.

## Licence

Choose a licence before accepting contributions. MIT is a common permissive option. Pokémon trademarks and related intellectual property remain with their respective owners.


## Dark League colour theme

The site uses a black and deep-purple palette with violet highlights. To adjust the theme, edit the CSS custom properties at the top of `styles.css` (`--bg`, `--panel`, `--panel2`, `--text`, `--muted`, `--line`, and `--accent`). The favicon and browser theme colour are in `assets/favicon.svg` and `index.html`.
