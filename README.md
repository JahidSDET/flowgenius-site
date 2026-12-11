# FlowGenius site

One-page website for FlowGenius (flowgenius.tech): hero, four services (AI website builder, voice AI agents, chat widget, application development), chat widget demo, process, and contact form.

It is a single static page with no build step: `index.html` plus `assets/`. It can be hosted anywhere that serves static files (Vercel, Hostinger, GitHub Pages, Netlify).

## Settings

At the top of the script in `index.html`:

- `FORM_ENDPOINT`: URL that receives contact form submissions as JSON (for example an n8n webhook). Empty means the form shows a "not connected" message.
- `BOOK_URL`: booking link (Calendly, Cal.com) used by the "Book a call" buttons.

## Images

`docs/IMAGE-SLOTS.md` lists the image slots (marked `data-slot` in the HTML) and what each should show.

## Deploy on Vercel

Import this repo in Vercel as a new project (framework preset: Other, no build command, output directory `.`), then add `flowgenius.tech` under Project > Settings > Domains and set the DNS records Vercel shows.
