<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo-dark.svg">
    <img alt="ShopFast demo" src="docs/logo-light.svg" width="380">
  </picture>
</p>

<h3 align="center">A tiny online shop with bugs on purpose.</h3>

<p align="center">
  <img alt="Flawed on purpose" src="https://img.shields.io/badge/flawed-on%20purpose-d04e6a">
  <img alt="Next.js 15" src="https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-Postgres-3ecf8e?logo=supabase&logoColor=white">
  <img alt="Stripe" src="https://img.shields.io/badge/Stripe-checkout-635bff?logo=stripe&logoColor=white">
  <a href="https://github.com/Wasif0410/Visualize-anything"><img alt="Visualized with /visualize-anything" src="https://img.shields.io/badge/visualized%20with-%2Fvisualize--anything-f3b47f"></a>
</p>

ShopFast is the sample app for [**/visualize-anything**](https://github.com/Wasif0410/Visualize-anything). It looks like a normal little store (a home page, a product list and a Stripe checkout), but it hides the kind of mistakes that are easy to ship when you build fast. Point the skill at it and watch them light up.

> [!WARNING]
> This code is broken on purpose. Read it, analyse it, learn from it, but don't copy it into a real app.

<p align="center">
  <img alt="The ShopFast health check in /visualize-anything" src="docs/tour-errors.png" width="900">
</p>

## Spot the bugs

| | Problem | Where | Why it hurts |
|---|---|---|---|
| 🔴 | **One database call per product** (an N+1 query) | [`app/api/products/route.ts:7`](app/api/products/route.ts#L7-L9) | 50 products means 51 queries on every visit. Fine for 10 users, painfully slow for 10,000. |
| 🔴 | **A secret key in browser code** | [`lib/supabase.ts:5`](lib/supabase.ts#L5) | The products page imports it, so anyone can open developer tools, copy it, and read or delete the data. (The key here is fake.) |
| 🟠 | **Checkout has no error handling** | [`app/api/checkout/route.ts:10`](app/api/checkout/route.ts#L10) | If Stripe fails, the customer gets a crash instead of a message and a way to try again. |
| 🟣 | **No cache, tests, staging or monitoring** | (missing) | Problems reach customers first, and nobody finds out until they complain. |

## See it for yourself

With the skill installed in Claude Code:

```text
/visualize-anything https://github.com/Wasif0410/shopfast-demo
```

You get a tour of how the shop works, a health check with every problem at its exact line, and a load lab showing where it slows down. Every problem comes with a ready-made prompt to fix it with your own AI agent.

<p align="center">
  <img alt="A fix prompt for the N+1 query" src="docs/fix-prompt.png" width="760">
</p>

Want to skip ahead? [Open the finished tour of this repo in your browser](https://visualize-anything-app.vercel.app/#/learn), no install needed. It also ships as the code sample in /visualize-anything:

```sh
git clone https://github.com/Wasif0410/Visualize-anything
cd Visualize-anything && npm install && npm run dev:code
```

## Try fixing it

Pick a bug, paste its fix prompt into your agent, and compare what it changes with the table above. It's a quick way to see how an AI agent handles real-world mistakes.

## What's inside

```
app/
  page.tsx                 home page
  products/page.tsx        product list and Buy button (runs in the browser)
  api/products/route.ts    GET /api/products: products and prices
  api/checkout/route.ts    POST /api/checkout: starts a Stripe payment
lib/
  db.ts                    database client for the server
  supabase.ts              database client used in the browser
```

It's meant to be read and analysed, not deployed. There's no database schema or project config, so it won't run as-is.

## Credits

Built at Terminal X26 in Toronto, with [omer-chandna](https://github.com/omer-chandna), as the demo for Blueprint, which grew into [/visualize-anything](https://github.com/Wasif0410/Visualize-anything).
