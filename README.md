# Cayto Group – Nonprofit Bookkeeping Landing Page

Standalone ad landing page for nonprofits.caytogroup.com (Google Ads).

- `index.html` – the whole page (no build step)
- `assets/` – logo and favicon
- Ad paths `/bookkeeping/nonprofits`, `/accounting/nonprofits`, `/fund-accounting/nonprofits` all serve `index.html` (Cloudflare Pages fallback); an inline script swaps the headline to match the ad. Asset paths are absolute (`/assets/...`) so they load on those paths.
- Quote form: posts to FormSubmit (formsubmit.co/ajax/mhenzgen@caytogroup.com). The first submission sends an activation email that must be confirmed once.
- Booking: Calendly popup (calendly.com/mikehenzgen/caytogroup), loaded only when someone clicks "Book a 20-min call"
- Offer banner: "No catch-up fees + your first month free" (no countdown)
- Tracking: Google Tag Manager GTM-PQDLF7J3 (GA4 G-LX2PTQW9TX). dataLayer events:
  - `calendly_booking` - call booked (fires the Google Ads conversion)
  - `form_submit` - quote form sent successfully
  - `phone_click` - tap/click on any phone link
  - `calendly_open` - booking popup opened (not a conversion)

Deploy: Cloudflare Pages, no build command, output directory `/`.
