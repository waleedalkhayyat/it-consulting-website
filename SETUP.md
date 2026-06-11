# Apex IT Consulting — Website Setup Guide

Everything here is no-code. You'll: (1) put the site online free, (2) connect your
domain, (3) switch on the payment buttons, (4) make the contact form work, (5) personalize text.

---

## 1. Put the site online (free) — GitHub Pages

You don't need any software. Do it from github.com in your browser.

1. Sign in at **github.com** (create a free account if you don't have one).
2. Click the **+** (top right) → **New repository**.
   - Repository name: `it-consulting-website` (any name is fine)
   - Visibility: **Public** (required for free GitHub Pages)
   - Click **Create repository**.
3. On the new repo page, click **uploading an existing file**.
4. Drag in **`index.html`** and **`.nojekyll`** from this download. Click **Commit changes**.
5. Go to **Settings** (top tab) → **Pages** (left menu).
   - Under "Build and deployment" → Source: **Deploy from a branch**
   - Branch: **main** / folder: **/(root)** → **Save**.
6. Wait ~1 minute, refresh. GitHub shows your live URL:
   **`https://YOUR-GITHUB-USERNAME.github.io/it-consulting-website/`**

That URL is already live and free. Next, point your own domain at it.

> Tip: `.nojekyll` is an empty file that tells GitHub to serve the site as-is. If your
> computer hides it, just create a new empty file named `.nojekyll` during upload.

---

## 2. Connect your custom domain

In your GitHub repo: **Settings → Pages → Custom domain** → type your domain
(e.g. `yourdomain.com`) → **Save**. GitHub creates a `CNAME` file for you and will
issue **free HTTPS** once DNS is verified (tick "Enforce HTTPS").

Then add these records at your domain registrar (where you bought the domain):

**If you use the root/apex domain (`yourdomain.com`)** — add 4 A records:

| Type | Host/Name | Value |
|------|-----------|-------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |

**If you use `www.yourdomain.com`** — add 1 CNAME record instead:

| Type | Host/Name | Value |
|------|-----------|-------|
| CNAME | www | YOUR-GITHUB-USERNAME.github.io |

DNS can take 10 minutes to a few hours to take effect. After that your site loads at
your domain with a padlock (HTTPS). Send me your domain + GitHub username and I'll give
you the exact values to copy.

---

## 3. Turn on the payment buttons

The two buttons in the **Pay** section currently show a "setup needed" message. Replace
their links with your real payment links once your merchant accounts are approved.

In `index.html`, find the two lines marked `EDIT: replace href`:

```html
<a href="#" ... data-placeholder="card">Pay by card / Apple Pay →</a>
<a href="#" ... data-placeholder="crypto">Pay with crypto →</a>
```

Replace `href="#"` with your real link, and delete `data-placeholder="card"` (or
`"crypto"`) from that line. Example:

```html
<a href="https://pay.myfatoorah.com/your-link" class="btn btn-primary" style="width:100%">Pay by card / Apple Pay →</a>
```

### A) Card, debit & Apple Pay  →  your bank account

Stripe is **not** available to Bahrain-based businesses, so use a Gulf gateway:

**Recommended: MyFatoorah** (`myfatoorah.com`)
- Built for the GCC. Accepts Visa, Mastercard, **Benefit**, KNET and **Apple Pay**.
- Has a dashboard to **create a payment link or invoice and email it** to a client.
- Settles to your Bahraini bank account.

**Alternative: Tap Payments** (`tap.company`) — also Bahrain-ready, "Tap Links" no-code
payment links, Apple Pay supported.

To sign up you'll need: your **CPR**, **Commercial Registration (CR)** in most cases,
and your **bank account** details (for settlement). Approval is done by the provider.

Once approved → create a payment link in their dashboard → paste it into the card button.

### B) Crypto  →  your Binance account / wallet

**Easiest no-code: NOWPayments** (`nowpayments.io`)
- No monthly fee (~0.5% per payment), 300+ coins incl. USDT/BTC/ETH.
- Create a payment link or invoice; funds settle to **your own wallet** — and you can
  set a **Binance deposit address** so it lands in Binance.
- Paste the payment link into the crypto button.

**Binance Pay** (in your Binance app) — if you want funds directly in your Binance
balance, apply for a Binance Pay merchant/"Pay" setup and use its payment request link.

> Card payments cannot auto-convert into crypto in one charge — that's why customers
> pick a rail (card **or** crypto). This is normal and expected.

---

## 4. Make the contact form send emails (free)

The form uses **Formspree** (free tier, no backend):
1. Sign up at **formspree.io** with the email you want messages sent to.
2. Create a form → copy its endpoint (looks like `https://formspree.io/f/abcdwxyz`).
3. In `index.html`, find `action="https://formspree.io/f/YOUR_FORM_ID"` and replace
   `YOUR_FORM_ID` with your real ID.

(Prefer no form? Replace the form with a simple `mailto:` link or your WhatsApp link.)

---

## 5. Personalize the content — quick checklist

Open `index.html` and search for `EDIT:` — every spot you should change is marked. At minimum:
- [ ] Brand name "Apex IT Consulting" (appears in nav, footer, page title)
- [ ] Hero headline & intro text
- [ ] Services (6 cards) — keep, edit or remove
- [ ] Pricing — package names, prices (currently BHD examples) and features
- [ ] About bio
- [ ] Contact email, phone/WhatsApp, hours
- [ ] Payment button links (section 3 above)
- [ ] Formspree form ID (section 4 above)

After editing, re-upload `index.html` to the repo (Add file → Upload files → commit).
Changes go live in under a minute.

---

## 6. What it costs

| Item | Cost |
|------|------|
| Domain | what you already pay your registrar |
| Hosting (GitHub Pages) | **free**, includes HTTPS |
| Contact form (Formspree free) | **free** (up to ~50 submissions/month) |
| Card / Apple Pay processing | ~2.5–3% + small fixed fee **per transaction** (no monthly fee on basic plans) |
| Crypto (NOWPayments) | ~0.5% per transaction, no monthly fee |

There's no truly "free" way to accept card payments anywhere — processors always take a
per-transaction cut. Hosting and the form are genuinely free.
