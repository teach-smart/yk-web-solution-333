# YK WEB SOLUTIONS website + admin dashboard
React + Vite, Tailwind CSS, React Three Fiber, Framer Motion, Supabase (database, auth, RLS).

## 1. Run locally
1. `npm install`
2. `cp .env.example .env` (Windows: copy the file manually) and fill in the values from step 2
3. `npm run dev` then open http://localhost:5173 (website) and http://localhost:5173/admin (dashboard)

## 2. Create the Supabase backend
1. Sign up at supabase.com and create a new project. Save the database password.
2. Open **SQL Editor > New query**, paste all of `supabase/schema.sql`, click **Run**. This creates the tables, validation rules, Row Level Security policies and starter content. It is safe to run again later.
3. Open **Project Settings > API**. Copy the **Project URL** and the **anon public** key into `.env` as `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.
   Never put the `service_role` key anywhere in this project. It is not needed and must stay secret.

## 3. Create your admin account
1. **Authentication > Users > Add user > Create new user**. Enter your email and a strong password, tick "Auto confirm user".
2. **Authentication > Sign In / Providers**: turn **off** "Allow new users to sign up" so nobody else can register.
3. Back in the SQL Editor run this once, using your email:
   `insert into public.admins (user_id) select id from auth.users where email = 'you@example.com';`
4. Visit `/admin` and sign in. Only users listed in `public.admins` can read enquiries or change content.

## 4. Using the dashboard
- **Enquiries:** see every contact form message, filter by status, set New / Pending / Completed, reply by email, delete.
- **Projects, Services, Pricing:** add, edit, delete, reorder (lowest display order first) and hide items. Changes appear on the public site on the next page load.

## 5. Deploy free on Cloudflare Pages
Follow **DEPLOY.md** (beginner steps, environment variables, test checklist). Vercel and Netlify also work with `npm run build` and output folder `dist`.

## Old deploy notes (Vercel or Netlify)
1. Push the project to GitHub and import it. Build command `npm run build`, output folder `dist`.
2. Add environment variables `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `VITE_CONTACT_EMAIL`, then deploy.
   `vercel.json` and `public/_redirects` already make `/admin` work on refresh.
3. In Supabase **Authentication > URL Configuration**, set Site URL to your live domain.

## Security notes
- The anon key is safe in the browser because Row Level Security decides access. Visitors can only insert enquiries (always as status New) and read visible services, projects and plans.
- Admin rights come from the `admins` table, which can't be edited from the browser.
- Database constraints validate lengths, email format, https-only links and allowed statuses even if the frontend is bypassed.

## Before launch
Set `VITE_SITE_URL` to your live address (robots.txt and sitemap are generated from it); edit sample testimonials/stats in `src/data.js`.
