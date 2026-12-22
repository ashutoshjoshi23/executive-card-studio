# Executive Card Studio

A zero-build, single-file web application for designing, previewing, bulk-generating, and exporting executive digital and print-ready business cards directly in the browser. Built with vanilla HTML, CSS, and JavaScript, it combines an interactive 3D card stage with multi-mode QR generation, vCard contact export, Google Wallet pass creation, Web NFC writing, short shareable links via Cloudflare Workers + KV (with offline `#card=` fallback), a read-only recipient view with 1-tap contact actions, and a Mass Team Card Studio for Excel, CSV, and PDF imports.

**Live Demo:** https://ashutoshjoshi23.github.io/executive-card-studio/
---

## Overview

Executive Card Studio is designed as a fast, privacy-friendly alternative to platform-locked mobile business cards. The entire studio runs in a single `index.html` file with zero build tooling or user accounts required. Configurations auto-save in `localStorage` and can be shared via ultra-short `?v=<id>` links powered by Cloudflare Workers + Workers KV (with automatic client-side `LZString` `#card=` fallback if offline), bulk-provisioned for entire teams from spreadsheets or PDFs, exported at up to 4x resolution for commercial printing, or written directly onto physical NFC tags.

---

## Key Features

### 1. Profile & LinkedIn Sync
- **LinkedIn Profile Import:** Parses public profile metadata (name, headline, profile photo) via a multi-provider fallback chain (Microlink, `r.jina.ai`, AllOrigins) with automatic authwall detection and slug-to-name fallback.
- **Complete Executive Contact Fields:** Supports Full Name, Headline (up to 120 characters), Company/Organization, Location, Mobile Number, Email Address, and Website/Portfolio/Booking URL — each with individual visibility toggles.
- **Profile Photo Framing Engine:** Upload local images (downscaled cleanly to 1080px JPEG) or import remote image URLs. Includes live Zoom (`1.00x` to `2.40x`), Pan X/Y controls, dynamic Photo Box Size (`48px` to `164px`) with automatic typography scaling, 6 placement presets, and 4 frame styles (Circle, Rounded, Right Angle, Bordered).
- **Company Logo / Brand Mark:** Upload a transparent PNG, SVG, or image logo to display as a crisp brand chip across the card front, card back, and Google Wallet pass.

### 2. Interactive 3D Preview & Geometry
- **360-Degree Orbit Stage:** Smooth pointer-driven X/Y rotation, hover parallax tilt on desktop, tap-to-flip, automated 360-degree spin, and full keyboard navigation (`Enter`/`Space` to flip, Arrow keys to rotate).
- **6 Card Formats & Corner Styles:**
  - Portrait Rounded (`340x520`)
  - Portrait Right Angle / 90-Degree (`340x520`)
  - Square Rounded (`360x360`)
  - Square 90-Degree (`360x360`)
  - Circle Card (`380x380`)
  - Wide / Landscape Card (`440x280`)
- **12 Executive & Big-Photo Layouts:** LinkedIn Mobile, Photo Left Showcase, Photo Right Showcase, Full-Bleed Hero Banner, Big Portrait Spotlight, Classic Centered, Split Header, Minimalist Typographic, Left-Aligned Editorial, Modern Sidebar, Architectural Frame, and Executive Split Duo — plus a **Name-Only Showcase** mode with adjustable rotation (`0`, `-15`, `+15`, `-90`, `+90` degrees) and typographic scale.

### 3. Color System, Typography & Accents
- **Typography:** 6 paired Google Fonts (`Inter`, `Plus Jakarta Sans`, `Playfair Display`, `Space Grotesk`, `IBM Plex Mono`, `Cormorant Garamond`).
- **Color & Contrast Engine:** 12 curated corporate palettes plus independent Front/Back custom color pickers. Text, dividers, borders, and badges automatically adapt using WCAG relative luminance calculations.
- **Background Patterns:** 8 vector patterns (Micro Dots, Architectural Grid, Fine Diagonal Lines, Topographic Contours, Geometric Mesh, Subtle Grain, Minimal Border, Solid Clean) with adjustable opacity (`0%` to `40%`).
- **Vector Signature Pad:** Normalized `[0..1]` quadratic Bezier curve drawing canvas with undo/clear, adjustable stroke width, custom ink color, and automatic contrast correction (`>= 2.6` contrast ratio) against dark or light card backs.
- **12 Draggable Vector Badges:** Toggle industry badges (Leadership, Engineering, Design, Strategy, Verified, Global, AI & Data, Cloud Security, Finance & VC, Speaker, Founder, Partnerships) onto the card back in Minimal Icon or Executive Pill style, reposition directly via drag-and-drop or X/Y sliders, or apply quick alignment presets (Corners, Top Row, Side Rails, Reset) with automatic radial clamping on circular cards.

### 4. Triple-Mode QR, Unified Export, Short Links, Wallet & Web NFC
- **QR Code Scan Action Modes:**
  - **LinkedIn URL:** Opens the LinkedIn profile directly.
  - **Instant Save Contact (vCard QR):** Encodes a compact `VCARD 3.0` payload (`CorrectLevel.L`) so standard smartphone cameras trigger a native "Add Contact" prompt without requiring any app.
  - **Website / Custom URL:** Opens a portfolio, booking link, or custom URL.
- **Unified Export Dropdown (Mobile & Desktop Friendly):**
  - **Front & Back PNG:** 4x Ultra HD rasterized exports with clipped corners/circles.
  - **Presentation Sheet PNG:** Side-by-side Front and Back showcase with soft drop shadows.
  - **Print-Ready Sheet (Crop Marks):** High-DPI white print sheet featuring L-shaped corner trim guides for commercial printing.
- **Short Shareable Links (Cloudflare Workers + KV) with Offline Fallback:**
  - Generates clean, NFC-friendly ~58-character links (`?v=<id>`) storing full HD WebP photos, logos, signatures, and card metadata in Cloudflare Workers KV.
  - Automatically falls back to self-contained `LZString` `?view=1#card=...` URLs (with progressive WebP compression) if the shortener API is unavailable.
  - Features a **Zero-Flash Loading Skeleton** on `?v=` links so recipients never see a flash of the default template before the shared card loads.
- **Read-Only Recipient View & 1-Tap Contact Actions:**
  - Recipients opening a shared link see a clean, read-only 3D card stage without editor controls, complete with 1-tap quick action buttons:
    - **Save Contact (`.vcf`)**
    - **WhatsApp:** Opens a direct `wa.me` chat with a pre-filled greeting and automatic `+91` / international phone formatting.
    - **Call (`tel:`)** & **Email (`mailto:`)** with pre-filled subject (respecting your privacy visibility toggles).
    - **LinkedIn Profile**, **Visit Website**, **Save Wallet Pass PNG**, and **Create Your Own Card**.
  - Opening a shared card preserves the viewer's own locally saved card in `localStorage` without overwriting it.
- **Google Wallet & vCard Integration:**
  - Exports a synced Google Wallet Pass PNG (ready for Google Wallet's photo pass import).
  - Generates an enterprise Google Wallet `GenericObject` JSON payload.
  - Downloads a `.vcf` (`vCard 3.0`) contact file with an embedded Base64 photo.
- **Web NFC Writer:** Uses the browser `NDEFReader` API (Chrome on Android over HTTPS) to write your short digital card link or active profile URL directly onto physical NTAG213/215/216 NFC cards.
- **Dark & Light Studio UI:** Independent workspace theme toggle persisted in `localStorage`.

### 5. Mass Team Card Studio (Bulk Creation)
Designed for teams, events, and print shops — uses your active Studio design (layout, shape, colors, fonts, pattern, company logo, QR mode, signature, and badges) as the Master Template:
- **Excel, CSV & PDF Import:** Upload `.xlsx`, `.xls`, `.csv` spreadsheets or text-based `.pdf` directories/lists, or download a pre-formatted Sample Excel (`.xlsx`) template in one click.
- **Smart Column Auto-Mapper & Inline Editor:** Automatically maps spreadsheet columns with manual dropdown overrides, inline table editing, and optional company inheritance.
- **Bulk Photo Auto-Match & Per-Person Live Cropper:** Multi-upload local headshots (auto-matched by name, email, phone, or LinkedIn slug), fetch remote Photo URLs, or fine-tune each person's zoom/pan in an interactive crop drawer.
- **Sequential Batch Export Pipeline** (`3x Fast HD` / `4x Ultra Print`, with progress bar & Cancel control):
  - **Share Links (`.csv`):** Spreadsheet containing every member's short digital card URL.
  - **Master ZIP Bundle:** `cards/<slug>-front.png`, `cards/<slug>-back.png`, `vcards/<slug>.vcf`, and `share-links.csv`.
  - **Multi-Card Print Press Sheets:** Packs multiple cards onto high-resolution print sheets with corner crop marks plus duplex-mirrored back sheets aligned for double-sided commercial printing.

---

## Technical Highlights

- **Zero-Build Single-File Frontend:** Entire frontend resides in a single `index.html` file with no bundler or framework runtime.
- **Edge Shortener Micro-API:** Optional lightweight Cloudflare Worker + Workers KV backend (`POST /s`, `GET /s/:id`, `GET /:id` redirect) with full CORS support.
- **Export Fidelity Pipeline:** Bakes `object-fit` / zoom / pan avatar crops onto an offscreen canvas and rasterizes repeating SVG background patterns prior to `html2canvas` DOM capture.
- **Mobile Viewport Stage Scaling:** Viewport-clamped `updateStageScale()` with absolute-positioned 3D perspective container keeps wide (`440px`) and circular (`380px`) cards centered cleanly on small mobile screens without left/right overflow.
- **Shared-State Sanitization:** Validates incoming payloads via `sanitizeImageSrc()` so only safe `https://`, `http://`, or Base64 image data URIs are rendered.

---

## Tech Stack

| Component | Technology |
| :--- | :--- |
| **Core Frontend** | Vanilla HTML5, CSS3, ES6+ JavaScript |
| **Short Link Edge Backend** | Cloudflare Workers + Cloudflare Workers KV |
| **QR Code Generation** | `qrcodejs` (`1.0.0`) |
| **DOM-to-Canvas Export** | `html2canvas` (`1.4.1`) |
| **URL State Compression** | `lz-string` (`1.5.0`) |
| **Excel & CSV Parsing** | SheetJS / `xlsx` (`0.18.5`) |
| **PDF Text Extraction** | PDF.js (`3.11.174`) |
| **Batch ZIP Packaging** | JSZip (`3.10.1`) |
| **Typography** | Google Fonts (`Inter`, `Plus Jakarta Sans`, `Playfair Display`, `Space Grotesk`, `IBM Plex Mono`, `Cormorant Garamond`) |
| **Hardware & Browser APIs** | Web NFC API (`NDEFReader`), Clipboard API, Canvas 2D API, `FileReader` API |

---

## Getting Started

### Run Locally
```bash
git clone https://github.com/ashutoshjoshi23/executive-card-studio.git
cd executive-card-studio
npx serve .
# or: python3 -m http.server 8080
