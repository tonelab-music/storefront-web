# storefront-web

Customer-facing storefront for the Tonelab Music marketplace. Browse instruments, effects pedals, recording gear, and Tone Box subscriptions.

## Stack

- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS v3
- **Auth**: Clerk
- **Deployment**: Vercel (auto-deploy on merge to `main`)

## Local development

```bash
npm install
cp .env.example .env.local   # fill in API_URL, Clerk keys, Stripe key
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Key environment variables

| Variable | Description |
|---|---|
| `NEXT_PUBLIC_API_URL` | Tonelab backend base URL |
| `NEXT_PUBLIC_STRIPE_KEY` | Stripe publishable key |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk auth key |
| `CLERK_SECRET_KEY` | Clerk secret (server-side) |
| `NEXT_PUBLIC_ALGOLIA_APP_ID` | Algolia app ID (search) |

## Project structure

```
app/                     # App Router pages
  (shop)/                # Product catalog & PDPs
  (account)/             # Orders, profile, subscriptions
  checkout/              # Cart → payment flow
components/
  ui/                    # Shared primitives (Button, Card, Input)
  product/               # ProductCard, ProductGrid, PDP components
  cart/                  # CartDrawer, CartItem, OrderSummary
  layout/                # Header, Footer, Navigation
lib/                     # API client, utilities, shared types
```

## Deployment

Merges to `main` deploy to production automatically via Vercel. Every PR gets a preview URL.

## Related services

- [`payment-service`](https://github.com/tonelab-music/payment-service) — checkout & subscription billing
- [`inventory-service`](https://github.com/tonelab-music/inventory-service) — stock levels
- [`user-api`](https://github.com/tonelab-music/user-api) — accounts & wishlists
