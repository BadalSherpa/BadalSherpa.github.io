# Resume

This folder holds **one PDF: your latest resume** (any filename).

- When you add a new resume, delete the old PDF(s). Only the latest is kept here, and
  older versions stay in git history.
- The PDF here is what the live site serves at
  https://badalsherpa.github.io/Badal_Sherpa_Resume.pdf — `scripts/sync-resume.mjs`
  copies it into `public/` on every `npm run dev` / `npm run build`.
- **Just deploy the PDF:** commit and push to `master`; GitHub Actions rebuilds and
  publishes the site.
- **Also update the site's text** (experience, skills, summary…): tell Claude
  "update my resume". The `update-resume` skill diffs the new PDF against the previous
  one, removes the old PDF, updates `lib/data.ts`, and deploys.
