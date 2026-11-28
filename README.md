# shopfast-demo

A tiny online shop (Next.js + Supabase + Stripe) used as Blueprint's seeded demo.

**It is flawed on purpose.** Every problem Blueprint reports points at a real line here:

| Problem | Where | Blueprint mode |
|---|---|---|
| N+1 query: one database call per product | `app/api/products/route.ts` | Errors |
| Secret database key shipped to the browser | `lib/supabase.ts` | Errors |
| Checkout crashes if Stripe fails | `app/api/checkout/route.ts` | Errors (warning) |
| No cache, CI, staging or monitoring | (missing) | Improve |

Don't copy this code into a real app. The fixed versions are what Blueprint's pull requests produce.
