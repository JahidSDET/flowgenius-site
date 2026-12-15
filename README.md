# FlowGenius site

One-page website for FlowGenius (flowgenius.tech): hero, jobs to be done (each with In / Out / Runs on), n8n + Claude automation, proof cards (Before / Build / Result), starting-at pricing, chat widget demo, process, FAQ, and a job request form. Organization, Service and FAQPage structured data sit in a JSON-LD block in the head; if you edit the FAQ, update both the HTML and that block.

It is a single static page with no build step: `index.html` plus `assets/`. It can be hosted anywhere that serves static files (Vercel, Hostinger, GitHub Pages, Netlify).

## Settings

At the top of the script in `index.html`:

- `FORM_ENDPOINT`: URL that receives job requests as JSON (for example an n8n webhook). Fields: `name`, `email`, `company`, `job`, `bottleneck`, `link`, `start` ("Quick fixed-scope build" or "Custom workflow / free audit"), plus `service`/`message` copies for older handlers. Empty means the form shows a "not connected" message.
- `BOOK_URL`: booking link (Calendly, Cal.com) used by the "Book a call" buttons.

## Payments (Stripe Payment Links)

The pricing section needs no server and no Stripe keys in the code. It only uses Stripe Payment Links, which are plain URLs.

1. In Stripe, create a product per service: one **recurring** monthly price and, if you charge one, a **one-time** setup fee. Create a Payment Link for each (Payment Links > Create payment link).
2. Paste the links into `STRIPE_LINKS` at the top of the script in `index.html`:

```js
const STRIPE_LINKS = {
  website: { monthly: 'https://buy.stripe.com/...', setup: 'https://buy.stripe.com/...' },
  ...
};
```

3. Change the prices and turnaround (`turn`) in `PLANS` to match. They are placeholders.

While a link is empty, that plan shows a "Get a quote" button that opens the contact form. Once a `https://buy.stripe.com/...` link is filled in, it shows "Subscribe" (monthly) and "Pay setup fee" (one-time) instead. Commit and push, and the site updates.

## Images

`docs/IMAGE-SLOTS.md` lists the image slots (marked `data-slot` in the HTML) and what each should show.

## Deploy on Vercel

Import this repo in Vercel as a new project (framework preset: Other, no build command, output directory `.`), then add `flowgenius.tech` under Project > Settings > Domains and set the DNS records Vercel shows.
