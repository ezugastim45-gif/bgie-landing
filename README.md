# BrokerGuard — Public Landing Page

Marketing landing page for BrokerGuard identity verification platform.

## Stack

HTML + Tailwind CDN (single file, no build step)

## Deploy

- **Vercel**: `vercel --prod` (or drag-drop the folder)
- **Hostinger**: upload `index.html` to `public_html/`
- **Target domain**: brokerguard.io

## Backend

See `/root/bgie/` for the FastAPI backend (v0.7.0-dev)

## Sections

1. Sticky nav with mobile hamburger
2. Hero with broker profile card mockup (pure CSS)
3. Stats bar (500+ requests, 99.9% accuracy, <60s verification)
4. How it Works (3 steps)
5. For Clients / For Brokers (2-column)
6. Pricing (Free · Starter $9.99 · Pro $29)
7. Early Access / Waitlist CTA
8. Footer with links

## Notes

- No build step required — open `index.html` directly in any browser
- Waitlist form logs to console; wire to `/api/waitlist` in production
- Stripe integration handled by the FastAPI backend
