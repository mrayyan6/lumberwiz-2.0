# LumberWiz

Timber e-commerce store built for a client. Customers browse timber by category and read reviews, and an admin manages content behind a login.

**Live:** https://lumberwiz-2-0.vercel.app/

## Features

- Product catalogue with category pages and a downloadable premium range PDF
- Customer reviews, with an admin screen to moderate them
- Sign up, login, forgot and reset password through Supabase Auth
- Admin area protected by role, separate from the public site
- Responsive layout with light and dark theme, animations and a SEO sitemap

## Tech stack

- Next.js 16 (App Router) and React 19, TypeScript
- Supabase (Auth and PostgreSQL) through `@supabase/ssr`
- Tailwind CSS, Radix UI, Framer Motion, Swiper
- TanStack Query for data fetching
- Deployed on Vercel

## Run it locally

```bash
git clone https://github.com/mrayyan6/lumberwiz-2.0.git
cd lumberwiz-2.0
npm install
npm run dev
```

Create a `.env.local` file with your own Supabase project values:

```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

Open http://localhost:3000.

## Project structure

```
app/         routes: home, category, reviews, about, auth pages, admin, API
components/  shared UI
lib/         Supabase clients and product helpers
data/        product data
public/      images and assets
```

## Contact

Built by Muhammad Rayyan Masroor.
Email: rayyanmasroor8@gmail.com, portfolio: https://rayyan-masroor-portfolio.vercel.app
