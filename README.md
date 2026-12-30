# Team Alum Bookstore

Digital publishing storefront for *Prompt Engineering Blueprint*, built with static HTML/CSS/JavaScript, Supabase Auth + PostgreSQL RLS, and Vercel.

**Live Demo:** [https://teamalum-bookstore.vercel.app](https://teamalum-bookstore.vercel.app)

---

## Screenshot

![Prompt Engineering Blueprint Book Cover](book-cover.png)

---

## Features

- **Zero-Build Multi-View Storefront (`index.html`)**: Single-file HTML storefront switching `<section class="page" data-index="N">` views with no bundler or framework.
- **Supabase Auth & Database**: Google OAuth and email/password authentication with PostgreSQL Row Level Security and RPC gating.
- **Admin Subscription Panel (`/admin` → `admin-subscriptions.html`)**: Dashboard, purchase request fulfillment, code generation, subscription management, device bindings, chapter content editor, user list, newsletter, and archive views.
- **Local Verification Scripts**: Includes `scripts/check-scripts.js`, `scripts/check-ids.js`, and JSON validation.

## Tech Stack

- **Frontend:** Vanilla HTML5, CSS3, JavaScript (ES modules via `esm.sh`)
- **Backend / Database:** Supabase Auth & PostgreSQL (RLS + RPC functions)
- **Local Dev Server:** Node.js `http` (`server.js`, zero npm dependencies)
- **Hosting:** Vercel

## System Architecture

```mermaid
flowchart LR
    BUYER[Buyer Browser: index.html] -->|RPC & Auth| SB[(Supabase Postgres + RLS)]
    ADMIN[Admin Browser: admin-subscriptions.html] -->|Manage Codes & Chapters| SB
```

## Getting Started

1. **Configure environment / Supabase:** Follow `DEPLOYMENT_GUIDE.md` and `SCHEMA.md` (use `.env.example` as reference; never commit real secrets or `service_role` keys).
2. **Run locally:**
   ```bash
   npm start
   ```
3. **Run verification checks:**
   ```bash
   npm run check
   ```

## What I Learned

_To be added by Sudarshan Hadmode._

## Credits

- **Sudarshan Hadmode**
- **Soham Takale** — Co-Founder, Team Alum Publishing *(existing repo mention preserved unchanged pending Phase 3 review)*

## License

License choice pending confirmation (see Phase 3 review — separate consideration for code vs. book content).
