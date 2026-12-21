
# Executive Card Studio

A zero-build, single-file web application for designing, previewing, bulk-generating, and exporting executive digital and print-ready business cards directly in the browser. Built with vanilla HTML, CSS, and JavaScript, it combines an interactive 3D card stage with multi-mode QR generation, vCard contact export, Google Wallet pass creation, Web NFC writing, a read-only recipient view with 1-tap contact actions, and a Mass Team Card Studio for Excel, CSV, and PDF imports.

**Live Demo:** https://ashutoshjoshi23.github.io/executive-card-studio/

## Overview

Executive Card Studio is designed as a privacy-first, client-side alternative to platform-locked mobile business cards. Everything runs locally in the browser without requiring user accounts, external databases, or build tooling. Card configurations can be saved in `localStorage`, shared via read-only compressed URL links (including progressive WebP photo & logo compression), bulk-provisioned for entire teams from spreadsheets or PDFs, exported via a unified `Export` dropdown at up to 4x resolution for commercial printing, or written directly onto physical NFC tags.

---

## Key Features

### 1. Profile & LinkedIn Sync
* **LinkedIn Profile Import:** Parses public profile metadata (name, headline, profile photo) via a multi-provider fallback chain (`Microlink`, `r.jina.ai`, `AllOrigins`) with automatic authwall detection and slug-to-name fallback.
* **Complete Executive Contact Fields:** Supports Full Name, Headline (up to 120 characters), Company/Organization, Location, Mobile Number, Email Address, and Website/Portfolio/Booking URL — each with individual visibility toggles.
* **Profile Photo Framing Engine:** Upload local images (downscaled cleanly to 1080px JPEG) or import remote image URLs. Includes live Zoom (`1.00x` to `2.40x`), Pan X/Y controls, dynamic Photo Box Size (`48px` to `164px`) with automatic typography scaling, 6 placement presets, and 4 frame styles (`Circle`, `Rounded`, `Right Angle`, `Bordered`).
* **Company Logo / Brand Mark:** Upload a transparent PNG, SVG, or image logo to display as a crisp brand chip across the card front, card back, and Google Wallet pass.

### 2. Interactive 3D Preview & Geometry
* **360-Degree Orbit Stage:** Smooth pointer-driven X/Y rotation, hover parallax tilt on desktop, tap-to-flip, automated 360-degree spin, and full keyboard navigation (`Enter`/`Space` to flip, `Arrow` keys to rotate).
* **6 Card Formats & Corner Styles:**
  * Portrait Rounded (`340x520`)
  * Portrait Right Angle / 90-Degree (`340x520`)
  * Square Rounded (`360x360`)
  * Square 90-Degree (`360x360`)
  * Circle Card (`380x380`)
  * Wide / Landscape Card (`440x280`)
* **12 Executive & Big-Photo Layouts:** LinkedIn Mobile, Photo Left Showcase, Photo Right Showcase, Full-Bleed Hero Banner, Big Portrait Spotlight, Classic Centered, Split Header, Minimalist Typographic, Left-Aligned Editorial, Modern Sidebar, Architectural Frame, and Executive Split Duo — plus a **Name-Only Showcase** mode with adjustable rotation (`0`, `-15`, `+15`, `-90`, `+90` degrees) and typographic scale.

### 3. Color System, Typography & Accents
* **Typography:** 6 paired Google Fonts (`Inter`, `Plus Jakarta Sans`, `Playfair Display`, `Space Grotesk`, `IBM Plex Mono`, `Cormorant Garamond`).
* **Color & Contrast Engine:** 12 curated corporate palettes plus independent Front/Back custom color pickers. Text, dividers, borders, and badges automatically adapt using WCAG relative luminance calculations.
* **Background Patterns:** 8 vector patterns (`Micro Dots`, `Architectural Grid`, `Fine Diagonal Lines`, `Topographic Contours`, `Geometric Mesh`, `Subtle Grain`, `Minimal Border`, `Solid Clean`) with adjustable opacity (`0%` to `40%`).
* **Vector Signature Pad:** Normalized `[0..1]` quadratic Bezier curve drawing canvas with undo/clear, adjustable stroke width, custom ink color, and automatic contrast correction (`>= 2.6` contrast ratio) against dark or light card backs.
* **12 Draggable Vector Badges:** Toggle industry badges (`Leadership`, `Engineering`, `Design`, `Strategy`, `Verified`, `Global`, `AI & Data`, `Cloud Security`, `Finance & VC`, `Speaker`, `Founder`, `Partnerships`) onto the card back in Minimal Icon or Executive Pill style, reposition directly via drag-and-drop or X/Y sliders, or apply quick alignment presets (`Corners`, `Top Row`, `Side Rails`, `Reset`) with automatic radial clamping on circular cards.

### 4. Triple-Mode QR, Unified Export, Wallet & Web NFC
* **QR Code Scan Action Modes:**
  * **LinkedIn URL:** Opens the LinkedIn profile directly.
  * **Instant Save Contact (vCard QR):** Encodes a compact `VCARD 3.0` payload (`CorrectLevel.L`) so standard smartphone cameras trigger a native "Add Contact" prompt without requiring any app.
  * **Website / Custom URL:** Opens a portfolio, booking link, or custom URL.
* **Unified `Export` Dropdown (Mobile & Desktop Friendly):**
  * **Front & Back PNG:** 4x Ultra HD rasterized exports with clipped corners/circles.
  * **Presentation Sheet PNG:** Side-by-side Front and Back showcase with soft drop shadows.
  * **Print-Ready Sheet (Crop Marks):** High-DPI white print sheet featuring L-shaped corner trim guides for commercial printing.
* **Google Wallet & vCard Integration:**
  * Exports a synced **Google Wallet Pass PNG** (ready for Google Wallet's photo pass import).
  * Generates an enterprise **Google Wallet `GenericObject` JSON** payload.
  * Downloads a `.vcf` (vCard 3.0) contact file with an embedded Base64 photo.
* **Web NFC Writer:** Uses the browser `NDEFReader` API (Chrome on Android over HTTPS) to write the active profile URL or full interactive share link directly onto physical NTAG213/215 NFC cards.
* **Read-Only Recipient View (`?view=1`) & Photo-Preserving Shareable Links:**
  * Shareable links serialize the card configuration via `LZString` into a `?view=1#card=...` URL, stripping disabled badges and applying **progressive WebP compression** (`200px → 160px → 128px → 96px → 72px`, with JPEG/PNG fallback) so uploaded profile photos and transparent company logos remain intact inside the URL.
  * Recipients opening a shared link see a clean, read-only 3D card stage without editor controls, complete with 1-tap quick action buttons:
    * **Save Contact (`.vcf`)**
    * **WhatsApp:** Opens a direct `wa.me` chat with a pre-filled greeting and automatic `+91` / international phone formatting.
    * **Call:** Launches the native phone dialer (`tel:`).
    * **Email:** Opens the default email client (`mailto:`) with a pre-filled subject.
    * **LinkedIn Profile**, **Visit Website**, **Save Wallet Pass PNG**, and **Create Your Own Card**.
  * Phone and Email action buttons automatically respect your privacy visibility toggles (`Show Mobile Number`, `Show Email Address`).
  * Opening a shared card safely preserves the viewer's own locally saved card in `localStorage` without overwriting it.
* **Dark & Light Studio UI:** Independent workspace theme toggle persisted in `localStorage`.

### 5. Mass Team Card Studio (Bulk Creation)
Designed for teams, events, and print shops — uses your active Studio design (layout, shape, colors, fonts, pattern, company logo, QR mode, signature, and badges) as the Master Template:

* **Excel, CSV & PDF Import:** Upload `.xlsx`, `.xls`, `.csv` spreadsheets or text-based `.pdf` directories/lists, or download a pre-formatted `Sample Excel (.xlsx)` template in one click.
* **Smart Column Auto-Mapper & Inline Editor:** Automatically maps spreadsheet columns (`Full Name`, `Headline`, `Company`, `Location`, `Phone`, `Email`, `Website`, `LinkedIn URL`, `Photo URL`) with manual dropdown overrides, inline table editing, and optional company inheritance.
* **Bulk Photo Auto-Match & Per-Person Live Cropper:**
  * Multi-upload local headshots and automatically match filenames against employee names, email usernames, phone numbers, or LinkedIn slugs.
  * Batch-import remote Photo URL links or apply one-click **Smart Headshot Framing** across all rows.
  * Interactive **Per-Person Photo Crop & Framing Drawer** with drag-to-pan viewport, Zoom (`1.00x–2.40x`), Pan X/Y sliders, Prev/Next stepping, single-row photo replacement, and **Apply Zoom/Pan to All Rows**.
* **Sequential Batch Export Pipeline** (with progress indicator, `3x Fast HD` / `4x Ultra Print` selector, and Cancel control):
  * **Share Links (`.csv`):** Instant spreadsheet export containing each employee's unique `?view=1#card=...` digital card URL.
  * **Master ZIP Bundle:** Generates a structured `.zip` containing `cards/<slug>-front.png`, `cards/<slug>-back.png`, `vcards/<slug>.vcf` (with baked cropped photos), and `share-links.csv`.
  * **Multi-Card Print Press Sheets:** Packs multiple cards onto high-resolution print sheets with corner crop marks plus **duplex-mirrored back sheets** aligned for double-sided commercial printing.

---

## Technical Highlights

* **Zero-Build Architecture:** Entire application resides in a single `index.html` file with no bundler, framework runtime, or backend dependencies.
* **Export Fidelity Pipeline:** Resolves common `html2canvas` rendering limitations by baking `object-fit` / zoom / pan avatar crops onto an offscreen canvas and rasterizing repeating SVG background patterns prior to DOM capture.
* **Shared-State Sanitization:** Validates incoming `#card=` URL payloads via `sanitizeImageSrc()` so only safe `https://`, `http://`, or Base64 image data URIs are rendered.
* **Sequential Bulk Queue:** Processes batch DOM-to-Canvas exports sequentially with micro-yields so large team exports remain responsive without exhausting browser memory.
* **Responsive Stage Scaling:** Dynamically calculates scale ratios via `cardStageScaler` so cards of any aspect ratio fit cleanly within mobile and desktop viewports while preserving crisp 3D transforms and mobile vertical scrolling.

---

## Tech Stack

| Component | Technology |
| :--- | :--- |
| **Core Application** | Vanilla HTML5, CSS3, ES6+ JavaScript |
| **QR Code Generation** | `qrcodejs` (1.0.0) |
| **DOM-to-Canvas Export** | `html2canvas` (1.4.1) |
| **URL State Compression** | `lz-string` (1.5.0) |
| **Excel & CSV Parsing** | SheetJS / `xlsx` (0.18.5) |
| **PDF Text Extraction** | `PDF.js` (3.11.174) |
| **Batch ZIP Packaging** | `JSZip` (3.10.1) |
| **Typography** | Google Fonts (`Inter`, `Plus Jakarta Sans`, `Playfair Display`, `Space Grotesk`, `IBM Plex Mono`, `Cormorant Garamond`) |
| **Hardware & Browser APIs** | Web NFC API (`NDEFReader`), Clipboard API, Canvas 2D API, FileReader API |

---

## Getting Started

### Run Locally
Because the project has no build step or package dependencies, you can run it directly:

```bash
git clone https://github.com/ashutoshjoshi23/executive-card-studio.git
cd executive-card-studio
```

Open `index.html` in a modern browser, or serve it via a local static server (recommended so Share Links use `http://localhost` instead of `file://`):

```bash
npx serve .
# or
python3 -m http.server 8080
```

### Deploy to GitHub Pages
1. Push `index.html` to the root of your GitHub repository.
2. Navigate to **Settings > Pages** in your repository.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Select your default branch (`main`) and folder (`/(root)`), then click **Save**.
5. Your studio will be live at `https://<your-username>.github.io/<repo-name>/`.

---

## Browser Notes & Known Limitations

* **Web NFC Support:** Writing to physical NFC tags requires Chrome on Android served over HTTPS (supported automatically on GitHub Pages) with NFC enabled on the device. Standard NTAG213/215/216 tags hold `144–888 bytes` (best suited for writing your active LinkedIn or Website URL); full inline `#card=` hash URLs require a hosted short URL.
* **Shareable Link Hosting:** Share links rely on `window.location.origin`. Running via `https://` (GitHub Pages/Netlify/Vercel) or `http://localhost` ensures recipients can open shared links on any device.
* **LinkedIn Public Fetching:** LinkedIn restricts automated requests behind login walls on certain profiles. When blocked, the studio falls back to parsing the profile name from the URL slug and allows full manual entry and photo upload.
* **PDF Bulk Import:** Client-side PDF parsing extracts selectable text directories and tables. Scanned/image-only PDFs are not OCR-parsed in the browser — convert those to Excel/CSV first for 100% accuracy.
* **Google Wallet Pass:** Live signed Google Wallet links (`pay.google.com/gp/v/save/<JWT>`) require server-side RSA signing with a Google Cloud Issuer private key. As a client-side tool, this studio generates a Google Wallet Pass PNG for manual photo-pass import alongside a ready-to-use `GenericObject` JSON schema for backend integration.

---

## License

This project is open source and available under the [MIT License](LICENSE).
