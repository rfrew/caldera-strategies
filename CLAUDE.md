# Caldera Strategies website

Five-page site for Caldera Strategies, a consulting business: home, about, services, work, contact.
Next.js 16 App Router, React 19, TypeScript, Tailwind CSS 4. GitHub repo `rfrew/caldera-strategies`.
Hosting is not configured in this repo yet; do not add deploy config unless asked.

Much of the copy is still placeholder text waiting on the client, so a change request here is often a
text swap. Headshots were added to the About page; images live in `public/images/`.

## Layout
- `src/app/` one folder per page, plus `layout.tsx` and `globals.css`.
- `src/components/` Header and Footer, shared by every page.
- Contact is a mailto link to the business address shown on the site; there is no form backend.

## Working here
- Check before committing: `npm run lint` and `npx tsc --noEmit`. `npm run build` may fail offline on the
  font download; that is not a code error.
- Next.js 16 differs from older versions. When unsure of an API, read `node_modules/next/dist/docs/`.
- Every page exports `metadata`. Server Components by default. No new dependencies without a clear need.

## Unattended runs
Change requests may arrive by email and run without a human present. Keep to the request, commit on the
task branch, never push or deploy; a PR is opened for Rob to review.
