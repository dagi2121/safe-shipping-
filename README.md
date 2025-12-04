# EthioSooq-like Full Marketplace (Deployment Ready)

This project is a **deployment-ready starter** for a marketplace with:
- Product listing and product pages
- Admin panel (simple add-product API)
- NextAuth credentials provider (demo)
- Checkout UI scaffold (place to integrate Stripe)

## Quick local run
1. Install Node 18+
2. `npm install`
3. `npm run dev`
4. Open http://localhost:3000

## Deploy to Vercel (one-click)
1. Create a Vercel account (https://vercel.com)
2. Create a new project -> Import from Git or Upload ZIP
3. Add these Environment Variables in Vercel:
   - `NEXTAUTH_URL` = `https://your-deployment-url`
   - `NEXTAUTH_SECRET` = a long random string
   - (Optional) `DATABASE_URL` = if you replace the demo data storage with a DB
   - `STRIPE_SECRET_KEY` and `STRIPE_PUBLISHABLE_KEY` if integrating Stripe
4. Deploy — Vercel will build and publish a public URL.

## Notes & Next steps
- `data/products.json` is used for demo product storage. Serverless hosts may not preserve file writes. Replace with a DB (Supabase/Postgres/Prisma) for production.
- Replace placeholder images in `public/placeholders/` with real assets.
- Add real payment integration in `pages/api/checkout` and front-end.
- Secure the admin routes (this demo does not protect admin).

Enjoy! If you want, I can:
- Create a GitHub repo for this project.
- Produce a one-click Vercel import link (I will provide steps & config).
- Replace the file-based data with Supabase and add migrations.
