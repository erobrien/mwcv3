# Moving the site to Astro on Vercel: how hard is it?

## Short answer
It's a medium-to-large job. Plan on about 3 to 6 focused days of developer work. It has to happen outside Lovable.

## What the site has today
- 50 pages, about 470 React files
- 72 files rely on the current page routing (links, redirects, reading the page address)
- Page titles and SEO tags are set with react-helmet-async
- Booking funnel answers are kept in the page address and browser session
- No backend is connected yet

## Effort breakdown
1. Easy: Vercel hosting. The current site can go on Vercel today with no changes. Connect GitHub, import the repo on Vercel, and add one rewrite rule so page refreshes don't 404.
2. Medium: Astro shell. Create one Astro page per route and load the existing React sections as "islands". Styles and design tokens carry over unchanged.
3. Hardest: routing and SEO. All 72 router-dependent files need to switch to plain links and Astro's routing. Every Helmet tag and JSON-LD block moves into Astro page headers.
4. Medium: interactive parts. The forms, booking funnel, calendar, mega menu, and sliders keep working as React islands. They need their shared state checked.

## What you gain
- Faster first load and better SEO, because pages are pre-built as HTML
- This matters most for location and service pages

## Trade-offs
- Lovable can no longer edit or preview the project once it's on Astro
- Every future change goes through a developer

## Lighter alternatives
- A: Deploy the current site to Vercel as it is. This takes under an hour.
- B: Stay in Lovable and migrate to TanStack Start, which Lovable supports. You get server-rendered pages for SEO and keep editing here.

## Recommendation
If SEO is the goal, B gets most of the benefit and keeps Lovable editing. Choose Astro only if you plan to leave Lovable.
