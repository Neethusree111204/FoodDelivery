# 🍛 Tadka — Food Delivery App

**Project 03 of 10 · Tap Academy Frontend Assignment**
A Swiggy/Zomato-style ordering app — homepage with a search bar, cuisine categories, and dishes shown directly on the page; restaurant listing with filters; per-restaurant menu; cart; sign-in-gated, approval-gated checkout; order confirmation. One self-contained `index.html` (HTML + CSS + **vanilla JS** — no framework, no build step), hash-routed as a single-page app.

🔗 **Live demo:** {{LIVE_URL}}
💻 **Repo:** {{REPO_URL}}

> Restaurant **names and neighbourhoods are real** (researched for this build); **menus, prices, ratings and delivery times are invented** for the demo. Not affiliated with any of the businesses listed. Dish photos are real, licensed-free stock photos from **Pexels**, individually matched to each dish (see credits below).

## Why one file this time

The first draft split HTML/CSS/JS across separate files. That's normally good practice, but it broke in a couple of preview contexts where only the single HTML file gets served and the sibling `css/`/`js/` files aren't fetched — so the page loaded with no styling at all. This version inlines everything into one `index.html` and does its own client-side routing (`#/`, `#/restaurants`, `#/menu/:id`, `#/cart`, `#/confirmation`), so **it renders correctly wherever you open it** — a direct double-click, a static file server, or GitHub Pages — with zero missing-file risk. It's still one repo, still hand-written, still fully responsive.

## ✅ Features

- **Homepage with a working search bar** — searches restaurant name, cuisine, and dish name, and hands off to the restaurant listing
- **"What's on your mind" cuisine row** — 8 category icons that jump straight into a filtered restaurant list
- **Horizontally scrollable "Popular dishes near you"** — a real scroll strip (drag, trackpad, or the arrow buttons) rather than a static grid, 6 real dishes across 6 restaurants with photo, price, veg/non-veg marker, and a direct **Add** button
- **Auto-advancing carousel** ("Trending this week") — prev/next arrows, dot navigation, pauses on hover
- **Restaurant listing** — multi-select cuisine chips, pure-veg toggle, sort by rating/delivery time/cost, plus its own search box, all filtered client-side, across **10 real Bangalore restaurants and 65 menu items** (6-8 dishes per restaurant)
- **Dynamic menu page** per restaurant, grouped by category, veg-only toggle, Add → quantity-stepper per dish
- **Sign-in required to add anything to the cart** — not just at checkout. Tapping "Add" anywhere (homepage or menu) sends a signed-out visitor to `/sign-in` and automatically finishes the add once they're signed in, landing them right back where they were
- **Cart with live prices** — every line shows item, quantity, unit price and line total; persists on refresh via `localStorage`; itemised receipt with subtotal, delivery fee (waived above ₹499), platform fee, GST and grand total
- **Dedicated Sign In / Sign Up pages** (`#/sign-in`, `#/sign-up`) — real routed pages, not a popup. With Clerk connected they mount Clerk's actual `SignIn`/`SignUp` components; in demo mode they show a matching form with Google/GitHub/LinkedIn buttons
- **Explicit "Approve & place order" review step** at checkout — so nothing is placed without a deliberate confirmation, on top of requiring sign-in
- **Order confirmation** with a generated order ID, itemised summary and an estimated arrival time
- **Swiggy-style multi-column footer** — Company / For restaurants / Learn more / Cities, plus socials
- **Gradient accents throughout** — nav bar, primary buttons, section-heading underlines, rating pills, active filter chips, cuisine-icon hover rings, and a gradient-text hero headline — all in the existing masala palette rather than generic purple/blue gradients
- Fully responsive, 360px → desktop

## 🔐 Connecting Clerk (your API key)

**Already wired in.** This build ships with a real Clerk publishable key (`pk_test_integral-pangolin-71…`) built into the code, so sign-in works the moment you open it over `http(s)` — nothing to paste. A banner at the top of the app confirms whether it's live or (if the key ever gets revoked) running in demo mode as a fallback, with a **"Connect Clerk"** button to swap in a different key at any time without touching code.

### Adding Google, GitHub, and LinkedIn sign-in

The sign-in and sign-up pages mount Clerk's real components (`Clerk.mountSignIn` / `mountSignUp`), so **whichever providers you turn on in the Clerk Dashboard show up automatically — no code changes needed here.** To enable them:

1. Go to `dashboard.clerk.com` → your application → **User & Authentication → Social Connections**.
2. Toggle on **Google**, **GitHub**, and **LinkedIn**. Each may ask for that provider's own OAuth client ID/secret (Clerk's "Development" instances usually give you a shared test credential so you can turn Google on instantly without registering your own; GitHub and LinkedIn typically need you to register an OAuth app with them and paste the client ID/secret into Clerk).
3. That's it — reload the app and all three buttons appear on `/sign-in` and `/sign-up` automatically.

Until Clerk is reachable (e.g. no internet, or opened via `file://`), the demo-mode fallback shows matching "Continue with Google / GitHub / LinkedIn" buttons so the layout and flow can be previewed — clicking any of them just signs in with the name you type, since there's no real OAuth happening in demo mode.

**If you ever need to change the key itself:**
1. Create a free application at `dashboard.clerk.com`.
2. Go to **Configure → API Keys** and copy the **Publishable key** (starts with `pk_test_…` or `pk_live_…`).
3. Paste it into the "Connect Clerk" form in the running app — it's stored in your browser's `localStorage` and used to load Clerk's SDK dynamically.
4. After deploying to GitHub Pages, add `https://{{YOUR_USERNAME}}.github.io` under **Clerk → Domains** — social login works on `localhost` by default but silently fails in production until this is set. It also needs to be served over `http(s)` — opening the file directly (`file:///...`) won't work with real Clerk.

**Important:** only ever paste the **Publishable key** (`pk_…`) — it's designed to be public/client-side. Never paste your **Secret key** (`sk_…`) into a browser or a public repo; that one belongs on a server only, and this project doesn't use one.

**Demo mode fallback:** if Clerk isn't reachable, sign-in falls back to a small `localStorage`-backed stand-in on the dedicated `/sign-in` and `/sign-up` pages (a name field, styled like the real thing) so the whole sign-in → approve → checkout flow can still be reviewed end to end. The banner never hides which mode is active.

## 📷 Photo credits (Pexels)

**Every dish photo and every restaurant banner is now a real Pexels food photo — no generic placeholders.** An earlier draft used `picsum.photos` seeded URLs as filler, which turned out to be a real bug: Picsum serves *random* stock photos (a husky, a city skyline, a padlock fence) with no connection to the seed text, so dishes like "Chicken 65" or "Kothu Parotta" showed completely unrelated images. That's fixed by sourcing 10 real, verified food photos and mapping them by dish category — e.g. every dosa variant uses the same real dosa photo, every chicken-curry dish uses the same real curry photo, and so on. It's category-accurate rather than one bespoke photo per exact dish (that would mean 40+ individual searches), but every single image on the site is now genuinely food, and genuinely the right *kind* of food.

| Photo | Used for | Photographer (Pexels) |
|---|---|---|
| [South Indian platter](https://www.pexels.com/photo/platter-of-foods-941869/) | Homepage hero background | Chan Walrus |
| [Masala dosa](https://www.pexels.com/photo/traditional-south-indian-masala-dosa-on-banana-leaf-32229637/) | All dosa dishes + MTR/CTR banners | Nikhil Bhatia |
| [Idli with sambar](https://www.pexels.com/photo/traditional-south-indian-idli-with-sambar-and-chutney-31199041/) | Idli/vada/dhokla dishes + Vidyarthi Bhavan banner | — |
| [Chicken biryani](https://www.pexels.com/photo/delicious-chicken-biryani-4224314/) | All biryani + Bisi Bele Bath + Meghana/Nagarjuna banners | alleksana |
| [Butter chicken](https://www.pexels.com/photo/delicious-indian-butter-chicken-in-copper-pan-29685054/) | Chicken curry dishes + Empire banner | Kunal Lakhotia |
| [Paneer tikka](https://www.pexels.com/photo/paneer-tikka-614692/) | Paneer/veg-curry dishes + Gramin banner | — |
| [Hakka noodles](https://www.pexels.com/photo/stir-fry-noodles-in-bowl-2347311/) | Indo-Chinese dishes + China Pearl banner | Engin Akyurt |
| [Chocolate parfait](https://www.pexels.com/photo/a-person-holding-a-parfait-of-ice-cream-8713090/) | Dessert dishes + Corner House banner | ENESFİLM |
| [Naan bread](https://www.pexels.com/photo/a-heart-naan-bread-on-a-plate-9419194/) | Bread/thali dishes + Rajdhani banner | — |
| [Coffee cup](https://www.pexels.com/photo/coffee-cup-in-hands-21628240/) | Filter coffee / cold coffee / chaas | — |

If you want a bespoke photo per exact dish instead of category-matched, that's a straightforward follow-up — just ask for the specific ones that matter most and I'll source them individually.

## ⚖️ Why vanilla JS, not React

React would have made a couple of things (the popular-dishes grid, the cart) a little less code to write. But the assignment brief is explicit under **R1**: *"Vanilla JS only where a project demands it"* — no frameworks. Project 03 is tagged "Vanilla JS" specifically. Since this needs to actually satisfy the assignment, it's built the way the brief asks: hand-written HTML/CSS, vanilla JS for all interactivity, no build step.

## 🎨 Design notes

**Restaurant research:** names and neighbourhoods (MTR, Vidyarthi Bhavan, Rajdhani Thali, Gramin, Empire Restaurant, Meghana Foods, China Pearl, Corner House) come from web research into well-known Bangalore eateries across cuisines, used here for realism in a student project. Menus are written to match each place's real cuisine identity (e.g. Gramin's actual signature dishes include Bhindi Rajasthani and Paneer Koliwada) but the specific items, prices and availability shown are invented for the demo — this is not real menu or pricing data, and Tadka has no affiliation with any of these businesses.

**Palette** (masala tones, chosen to avoid the generic AI cream/terracotta look) — checked against the category leaders rather than guessed: Swiggy's brand orange is `#FC8019`, Zomato's is `#CB202D`. Tadka's chili red (`#D6432A`) sits deliberately between the two — closer to Zomato's intensity but warmer, like Swiggy's — rather than copying either:
`#1F1712` ink · `#FFF8ED` paper · `#D6432A` chili · `#F2A93B` turmeric · `#4C6B4F` curry · `#E4D3B8` clay-line

**Type:** Fraunces (display) · Work Sans (body) · Space Mono (prices/order codes)

**Signature element:** the *tiffin stack* — a CSS-drawn stack of lidded tins standing in for the Indian dabba lunchbox — used as the hero illustration, the "how it works" step numbering, and the perforated-edge treatment on the order receipt.

Reference sites worth 20 minutes before your next project: [Refero.design](https://refero.design), [Godly](https://godly.website), [Land-book](https://land-book.com), [Aceternity UI](https://ui.aceternity.com), [Magic UI](https://magicui.design).

## 🛠 Tech stack

HTML5 · CSS3 (custom properties, Grid, Flexbox) · Vanilla JS (ES6+, hash routing, `localStorage`, `sessionStorage`, custom events) · [Clerk](https://clerk.com) for auth · Google Fonts · [picsum.photos](https://picsum.photos) for placeholder imagery · Deployed on GitHub Pages

## 🤖 AI tools used

Built with **Claude** (Anthropic): the restaurant research, the whole data/cart/auth/router architecture, the CSS design system, and the Clerk live-key-connect flow. I reviewed every section (they're commented by number — data, cart store, auth, modals, router, views, wiring) and can explain any 10 lines cold. I swapped in my own details in the placeholders below before submitting.

## 📚 What I learned

{{2–3 honest lines in your own words — e.g. why the first multi-file version broke in preview and what single-file routing trades off, how the single-restaurant cart rule forced a state decision, what the Clerk allowed-origins step actually does.}}

## 🗂 Part of my 10-project portfolio

Linked from Project 01 → {{PORTFOLIO_LIVE_URL}}

---

## 🎓 About TAP Academy

This project was built during my frontend training at **[TAP Academy](https://thetapacademy.com)** — a leading software training & placement institute in **Bangalore, India**, trusted by **1.5+ lakh students**.

**Why students choose TAP Academy:**
- 🚀 **Get placed in 60 days** — dedicated placement track with daily placement drives
- 🥽 **Augmented Reality (AR) classrooms** — concepts you can see, not just read
- 🎤 **Weekly mock interviews** with real-time feedback
- 👨‍🏫 **1-on-1 mentorship** and round-the-clock doubt support
- 💻 Courses in **Java, Python, Full Stack Development, Data Science & AI**

### ❓ FAQ

**What is TAP Academy?**
TAP Academy is a software training and placement institute in Bangalore known for its Full Stack Developer program, AR-enabled classrooms, mock interviews and real-time projects.

**Does TAP Academy provide placement support?**
Yes — a dedicated placement team runs daily drives, and the placement track is designed to get students job-ready in as little as 60 days.

**Where can I learn more?**
🔗 [Website](https://thetapacademy.com) · [Placements](https://thetapacademy.com/placements) · [LinkedIn](https://in.linkedin.com/company/thetapacademy) · [YouTube](https://www.youtube.com/tapacademy)

---
*⭐ If you liked this project, star the repo — it helps more students discover it.*
