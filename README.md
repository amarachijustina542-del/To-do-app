# To-Do Lists

Multi-user to-do app: sign up/log in, lists (create, rename, delete with confirmation), items (add, edit, done/undone, delete), open-item counts. Responsive, with automatic dark mode.

**Live URL:** [your vercel link]

## Stack and hosting
Plain HTML/CSS/JavaScript (single `index.html`), Supabase (Auth + Postgres + Row Level Security), hosted on Vercel.

## Security
Supabase hashes passwords. Only the public publishable key is in the page. Row Level Security policies in `schema.sql` ensure users can only read or change their own data, even through direct API calls.

## Run locally
1. Create a free Supabase project and run `schema.sql` in the SQL Editor.
2. Also run: `grant usage on schema public to authenticated; grant select, insert, update, delete on public.lists to authenticated; grant select, insert, update, delete on public.items to authenticated;`
3. In Authentication, Sign In / Providers, Email: turn off "Confirm email".
4. In `index.html`, set SUPABASE_URL and SUPABASE_KEY to your project's URL and publishable key.
5. Open `index.html` in a browser.

## Test account
Email: [test email]
Password: [test password]

## Known issues
- Rename and edit use browser prompts.
- No password reset or list sharing (stretch goals not attempted).
## Team
- Anyalemechi Amarachi Justina
- Onuoha Emmanuel 
- Okocha John Jesse
- Ezerioha Gabriel 
- Uba Austin 
