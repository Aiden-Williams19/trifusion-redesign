# TriFusion Technology — Website Redesign

A complete redesign of [trifusion.org](https://trifusion.org) — a modern, high-converting, premium corporate website for TriFusion Technology (TFT).

## 🌐 Live Preview

Open `index.html` in any modern browser — no build step required for the static version.

For the full React/Vite version, see setup instructions below.

---

## 📄 Pages Included

| Page | Route |
|---|---|
| Home | `/` |
| About | `/about` |
| Products (overview) | `/products` |
| Lighting Solutions | `/products/lighting` |
| Vehicle Safety Systems | `/products/vehicle-safety` |
| Communications | `/products/communications` |
| Air Conditioning | `/products/air-conditioning` |
| Power Supply Solutions | `/products/power-supply` |
| Security | `/products/security` |
| Services | `/services` |
| Partners | `/partners` |
| Contact | `/contact` |

---

## 🎨 Design Highlights

- **Design Language**: Premium industrial / corporate — dark-first with light mode toggle
- **Typography**: Syne (headings) + DM Sans (body) — distinctive, editorial feel
- **Colour Palette**: Deep charcoal background · Amber/gold accent (`#e8a020`) · Muted greys
- **Animations**: Scroll-triggered fade-up reveals, hover lift effects, smooth page transitions
- **Responsive**: Mobile-first, fully responsive across all breakpoints

---

## 🔐 Security Features

- **XSS Protection**: All form inputs sanitized via `SANITIZE()` helper (HTML entity encoding)
- **Honeypot Field**: Hidden form field catches spam bots silently
- **Rate Limiting**: Client-side rate limit (3 submissions per 60 seconds)
- **Input Validation**: Required fields, length checks, email regex validation
- **Security Meta Headers**: `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`
- **External Links**: All partner links use `rel="noopener noreferrer"`
- **No Sensitive Data in Frontend**: API keys / credentials belong in `.env` (backend only)

### For Production Backend (Node.js/Express recommended)

```bash
npm install express nodemailer helmet cors express-rate-limit validator
```

Key backend security additions:
- `helmet()` — sets all security headers (CSP, HSTS, etc.)
- `express-rate-limit` — server-side rate limiting
- `validator` — server-side input sanitization
- CSRF token middleware (e.g. `csurf`)
- Environment variables via `.env` for SMTP credentials

---

## ⚙️ Tech Stack (Static Version — Delivered)

| Layer | Technology |
|---|---|
| Markup | Semantic HTML5 |
| Styling | CSS Custom Properties + CSS Grid/Flexbox |
| Typography | Google Fonts (Syne + DM Sans) |
| Animations | CSS keyframes + Intersection Observer API |
| Routing | Vanilla JS SPA pattern |
| Theme | CSS variables + localStorage |

## ⚙️ Tech Stack (React/Vite Upgrade Path)

```
Frontend:    React 18 + Vite
Styling:     Tailwind CSS
Animations:  Framer Motion
Icons:       Lucide React
Router:      React Router v6
Forms:       React Hook Form + Zod validation
Email:       Nodemailer (backend) / EmailJS (frontend)
```

---

## 🚀 Running Locally (Static)

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/trifusion-redesign.git
cd trifusion-redesign

# Option 1: Open directly
open index.html

# Option 2: Serve with a local server (recommended)
npx serve .
# or
python3 -m http.server 3000
```

---

## 🚀 React/Vite Setup (Full Stack Upgrade)

```bash
# Create Vite project
npm create vite@latest trifusion-react -- --template react
cd trifusion-react

# Install dependencies
npm install
npm install tailwindcss @tailwindcss/vite framer-motion lucide-react react-router-dom

# Configure Tailwind (vite.config.js)
# Add @tailwindcss/vite plugin

# Run dev server
npm run dev

# Build for production
npm run build
```

### Folder Structure (React Version)

```
src/
├── components/
│   ├── layout/
│   │   ├── Navbar.jsx
│   │   ├── Footer.jsx
│   │   └── MobileMenu.jsx
│   ├── ui/
│   │   ├── Button.jsx
│   │   ├── ProductCard.jsx
│   │   ├── ServiceCard.jsx
│   │   ├── PartnerCard.jsx
│   │   ├── StatStrip.jsx
│   │   └── ContactForm.jsx
│   └── sections/
│       ├── Hero.jsx
│       ├── ProductsGrid.jsx
│       ├── IndustriesStrip.jsx
│       ├── AboutTeaser.jsx
│       └── CtaBlock.jsx
├── pages/
│   ├── Home.jsx
│   ├── About.jsx
│   ├── Products.jsx
│   ├── ProductDetail.jsx
│   ├── Services.jsx
│   ├── Partners.jsx
│   └── Contact.jsx
├── data/
│   ├── products.js
│   ├── services.js
│   └── partners.js
├── utils/
│   ├── sanitize.js
│   ├── validation.js
│   └── rateLimit.js
├── hooks/
│   └── useScrollAnimation.js
└── assets/
    └── (images, icons)
```

---

## 📧 Email Integration (Production)

Create a `.env` file (never commit this):

```env
SMTP_HOST=smtp.yourprovider.com
SMTP_PORT=587
SMTP_USER=your@email.com
SMTP_PASS=your_password
CONTACT_TO=info@trifusion.org
```

Backend endpoint example (`/api/contact`):

```js
const nodemailer = require('nodemailer');
const { body, validationResult } = require('express-validator');

router.post('/contact',
  body('name').trim().isLength({ min: 2, max: 100 }).escape(),
  body('email').isEmail().normalizeEmail(),
  body('subject').trim().isLength({ min: 3, max: 150 }).escape(),
  body('message').trim().isLength({ min: 10, max: 2000 }).escape(),
  async (req, res) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) return res.status(400).json({ errors: errors.array() });
    // Send via nodemailer...
  }
);
```

---

## 📦 Deployment

### Netlify (Recommended for Static)
```bash
npx netlify deploy --prod --dir .
```

### Vercel
```bash
npx vercel --prod
```

### Add `_headers` file for production security headers:
```
/*
  X-Frame-Options: DENY
  X-Content-Type-Options: nosniff
  Referrer-Policy: strict-origin-when-cross-origin
  Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src https://fonts.gstatic.com;
  Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
  Permissions-Policy: camera=(), microphone=(), geolocation=()
```

---

## 📞 Contact Information (DO NOT MODIFY)

| Field | Value |
|---|---|
| Address | Centurion, Gauteng, South Africa |
| Email | info@trifusion.org |
| SA Tel | +27 83 332 4219 |
| International | +260 96 446 7257 |
| Registration | TriFusion Technology (PTY) Ltd · Reg. No. 2020/039731/07 |

---

## ✅ Checklist

- [x] All original pages recreated
- [x] All contact info preserved exactly
- [x] Dark/light mode
- [x] Mobile responsive
- [x] Scroll animations
- [x] Contact form with validation
- [x] XSS sanitization
- [x] Honeypot anti-spam
- [x] Rate limiting
- [x] SEO meta tags
- [x] Open Graph tags
- [x] Semantic HTML
- [x] Accessible (ARIA labels, roles)
- [x] External links secured (noopener noreferrer)
- [x] Security meta headers

---

*Built as a premium redesign of trifusion.org — preserving all business information while elevating design, UX, and security.*
