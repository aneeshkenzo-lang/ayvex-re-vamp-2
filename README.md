# AYVEX — International Web Studio

Cinematic, high-converting multi-page studio website and interactive project brief experience for **AYVEX**, built with **Next.js (App Router)**, **TypeScript**, **Tailwind CSS**, **Three.js**, and **GSAP ScrollTrigger**.

## Pages Included

- `/` — Home (Full-screen 3D Hero, Region Selector, 4-Step Process, Services Overview, Concept Demos, Conversion CTA)
- `/services` — Detailed small-business service breakdown
- `/plans` — Transparent USD plans (`Starter`, `Business`, `Booking System`, `Monthly Maintenance`) & payment terms
- `/work` — Curated Concept Demos (`Home Baker Website`, `Bridal Makeup Artist Website`) with interactive Desktop/Mobile preview modal
- `/booking-system` — Automated booking flow, Interactive Owner Dashboard Preview, and 9:16 vertical reel slot
- `/about` — Studio philosophy, process, quality commitment, and founder introduction (Aneesh)
- `/contact` — Direct channels (WhatsApp, phone, email, Instagram), Chennai/IST studio info, and 8-item Accordion FAQ
- `/enquiry` — Conversational 11-question Interactive Project Brief with progress bar, per-answer editing, and URL-encoded WhatsApp handoff (`wa.me/917200942207`)

## Central Configuration

Edit all business details, external URLs, and replaceable placeholders in one file:

- `src/config/site.ts` (`SITE_CONFIG`):
  - `contact` — Phone, WhatsApp number, email, Instagram handle & URL
  - `indiaRegion.destinationUrl` — Editable placeholder for the Aneesh Leads India website
  - `schedulingUrl` — Editable placeholder for your scheduling link (falls back to a structured WhatsApp call request when empty)
  - `bookingVideo.url` — Replaceable 9:16 MP4/WebM video URL
  - `demoWebsites` — Concept demo images, highlights, and optional external URLs

## Local Development

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Build Check

```bash
npm run build
npm run start
```

## Deploying to Vercel via GitHub

1. **Create a new GitHub repository** (empty, without README/gitignore).
2. **Push this project to GitHub** from `c:\Users\Z\Desktop\ayvex final re vamp`:

   ```bash
   git init -b main
   git add .
   git commit -m "Initial AYVEX studio website"
   git remote add origin https://github.com/<YOUR_USERNAME>/<YOUR_REPO>.git
   git push -u origin main
   ```

3. **Import in Vercel**:
   - Go to [vercel.com/new](https://vercel.com/new) and select your GitHub repository.
   - Vercel automatically detects **Next.js** and uses `vercel.json` (`npm install` / `npm run build`).
   - Optionally add `NEXT_PUBLIC_SITE_URL` (e.g. `https://yourdomain.com`) in **Project Settings → Environment Variables** for Open Graph & sitemap URLs.
   - Click **Deploy**. Every future push to `main` automatically deploys to production, and pull requests receive preview URLs.
