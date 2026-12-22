# Deploy YK WEB SOLUTIONS free on Cloudflare Pages
Cost: 0. You get a free address like `https://yk-web-solutions.pages.dev` with HTTPS switched on automatically. No domain or paid plan is needed.
You need three free accounts: GitHub, Supabase and Cloudflare. Finish `README.md` steps 2 and 3 (Supabase project, SQL, admin user) first, and keep your Project URL and anon public key handy.

## Part 1. Put the code on GitHub
1. Unzip the project. Install Git (git-scm.com) and Node.js 20 LTS (nodejs.org) if you don't have them.
2. On github.com click **New repository**, name it `yk-web-solutions`, keep it **Private**, do not add a README, click **Create**.
3. In a terminal inside the project folder run (replace YOUR-NAME):
   ```
   git init
   git add .
   git commit -m "YK WEB SOLUTIONS first version"
   git branch -M main
   git remote add origin https://github.com/YOUR-NAME/yk-web-solutions.git
   git push -u origin main
   ```
4. Check on GitHub that no `.env` file was uploaded. It must not be (`.gitignore` blocks it).

## Part 2. Create the Cloudflare Pages site
1. Sign in at dash.cloudflare.com, open **Workers & Pages > Create > Pages > Connect to Git**.
2. Authorise GitHub and pick `yk-web-solutions`, then **Begin setup**.
3. Fill in:
   - Project name: `yk-web-solutions` (this becomes your address; if taken, pick another)
   - Production branch: `main`
   - Framework preset: **None** (or Vite)
   - Build command: `npm run build`
   - Build output directory: `dist`
4. Open **Environment variables** and add these (Production):
   | Name | Value |
   |---|---|
   | `VITE_SUPABASE_URL` | your Supabase Project URL |
   | `VITE_SUPABASE_ANON_KEY` | your Supabase **anon public** key |
   | `VITE_CONTACT_EMAIL` | your business email |
   | `VITE_SITE_URL` | `https://YOUR-PROJECT-NAME.pages.dev` |
   | `NODE_VERSION` | `20` |
   Never paste the service_role key anywhere. The anon key is safe because database rules (RLS) protect your data.
5. Click **Save and Deploy**. After 2 to 4 minutes you get your live link.
6. If the name you chose was changed or taken, fix `VITE_SITE_URL` under **Settings > Variables and Secrets**, then **Deployments > Retry deployment**. Variables are applied at build time, so any change needs a new deploy.

## Part 3. Tell Supabase your live address
In Supabase open **Authentication > URL Configuration**. Set **Site URL** to your pages.dev link and add `https://YOUR-PROJECT-NAME.pages.dev/**` under Redirect URLs. Save.

## Part 4. HTTPS
Nothing to do. Cloudflare issues the certificate for pages.dev automatically and the site uses HSTS. Confirm the padlock in your browser.

## Part 5. Test checklist (do this on the live link)
- [ ] Home page loads with the 3D background, menu links scroll to every section, mobile menu works (use your phone)
- [ ] Services, projects and pricing show your Supabase content
- [ ] Send a test message in the contact form. It shows a success message.
- [ ] `/admin` opens the sign in page. Refreshing it does not show an error.
- [ ] Sign in, and the test message appears under Enquiries. Change its status to Pending and Completed, then delete it.
- [ ] Add a project, edit it, see it on the home page after refresh, then delete it. Do the same with a service and a plan.
- [ ] Signing out returns to the sign in page
- [ ] `/robots.txt` and `/sitemap.xml` open and show your pages.dev address

## Updating the site later
Change files, then `git add . && git commit -m "update" && git push`. Cloudflare rebuilds automatically. Every branch also gets a free preview link.

## Alternative: deploy without GitHub
Run `npm run deploy` and follow the browser login. Use it once your environment variables are in `.env`.

## Troubleshooting
- **Blank services/projects, or contact form opens an email app:** the two Supabase variables are missing or wrong. Fix them and retry the deployment.
- **Build fails:** open the build log. Make sure `NODE_VERSION` is 20 and the output directory is `dist`.
- **"No admin access" after sign in:** run the `insert into public.admins` SQL from README step 3 with your exact email.
- **3D looks slow:** the scene adapts to the device, but older phones may stutter. Tell me and I can add a lighter mode.
