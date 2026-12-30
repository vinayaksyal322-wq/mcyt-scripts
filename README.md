# MC_YT v2 website

A responsive, dark violet gaming-style resource hub for **Roblox Studio learning resources**, guides, announcements and safe Lua examples.

## Included
- Animated responsive homepage and resource cards
- Search and category filters
- Individual resource pages with a copy-content button
- Admin sign-in and create/edit/delete/publish dashboard (Supabase)
- SQL schema with Row Level Security starter policies

## Preview locally
Open `index.html` in a browser. The sample content works without a backend.

## Enable the admin dashboard
1. Create a project at https://supabase.com/.
2. Open the SQL Editor and run `supabase-setup.sql`.
3. In Supabase Authentication, create your own admin user. Disable public sign-ups so random visitors cannot create accounts.
4. Copy the Project URL and anon/public key from Project Settings → API.
5. Paste them into `assets/config.js`.
6. Deploy the folder to GitHub Pages.

**Security:** Never put the Supabase `service_role` key in browser code. The SQL policy shown is a starter for a single-owner site. For a public production deployment, replace the broad authenticated policy with an explicit admin allowlist (for example, an `admin_users` table keyed to `auth.uid()`), and keep sign-ups disabled.

## Important publishing note
The current homepage and resource detail page use built-in sample resources so the site previews immediately. The admin dashboard stores resources in Supabase, but connecting the live homepage to Supabase is a next integration step. Do not assume newly created dashboard items appear on the public homepage until that integration is added.

## Deploy free with GitHub Pages
1. Create a GitHub repository named `mcyt-scripts.github.io` (if available).
2. Upload all files and folders from this project to the repository root.
3. In repository Settings → Pages, choose Deploy from a branch and select `main` / root.
4. Your site will be available at `https://mcyt-scripts.github.io/` after GitHub finishes publishing.

This project is a website starter, not a hosted website. You still need to create the GitHub repository and configure Supabase yourself.