# Technical Feasibility Analysis: Rewriting Stirling-PDF in JavaScript/TypeScript

**Date:** 2026-07-05
**Scope:** Full functional rewrite of Stirling-PDF into a pure JavaScript/TypeScript stack, with client-side and serverless deployment support.
**Status:** Analysis only — no implementation.

---

## 1. Executive Summary

Stirling-PDF is not "a Java app." It is a **Java orchestration layer over a large native Linux toolchain**. The frontend is *already* TypeScript/React with substantial client-side PDF processing (PDF.js, IndexedDB, Web Workers). The rewrite question therefore decomposes into three very different problems:

1. **The web application and API layer** (Spring Boot → Node/TS): straightforward. Low risk.
2. **Pure-Java PDF manipulation** (PDFBox, BouncyCastle): ~85–90% portable to `pdf-lib`, `pdf.js`, `PKI.js`, and WASM tools with good fidelity. Medium risk.
3. **Native tool dependencies** (LibreOffice, Ghostscript, Calibre, OCRmyPDF/Tesseract, WeasyPrint, QPDF, ImageMagick, OpenCV, veraPDF): this is where parity breaks. Some have mature WASM ports (QPDF, ImageMagick, Tesseract, OpenCV); others have **no realistic pure-JS equivalent at comparable quality** (LibreOffice-grade Office↔PDF conversion, Ghostscript-grade compression/PDF-A conversion, veraPDF validation, Calibre ebook conversion). High risk / partial blockers.

**Overall feasibility score: 68/100 for a pure JS/TS rewrite at functional parity.**
**~90/100 for a hybrid architecture** (TS core + containerized native sidecars for the conversion/validation tier).

**Recommendation:** Do **not** attempt a 100% pure-JS rewrite if Office conversion, PDF/A, and production-grade OCR must remain at current quality. Instead: build the TS core (which covers roughly 70% of the ~90 API endpoints entirely in JS/WASM, much of it browser-capable), and keep a thin, optional "conversion sidecar" container for LibreOffice/Ghostscript/OCRmyPDF/veraPDF. This yields the desired modern web app with client-side and serverless modes, degrades gracefully when the sidecar is absent, and avoids shipping a worse product.

---

## 2. Architecture Review (Current State)

### 2.1 Technology stack

| Layer | Technology |
|---|---|
| Backend | Spring Boot 4.0.6, JDK 21/25, Jetty, Gradle multi-module (`common`, `core`, `proprietary`, `saas`) |
| Frontend | Vite + React + TypeScript + Mantine + TailwindCSS; PDF.js rendering; IndexedDB persistence; Web Worker thumbnails; Tauri desktop build |
| AI engine | Python FastAPI service (`engine/`), pydantic-ai, typed contracts; called via Java proxy |
| PDF core | Apache PDFBox (+ preflight, xmpbox, jbig2-imageio, graphics2d), jPDFium (PDFium via JNI) for rendering |
| Crypto | BouncyCastle (cert signing, timestamping, validation), PKCS#11 hardware signing |
| Office | LibreOffice (headless, via `unoserver`/`unoconvert`, `soffice` fallback), Apache POI |
| Conversion | Calibre `ebook-convert` (Qt WebEngine/Chromium inside), WeasyPrint (HTML/website→PDF), poppler-utils (`pdftohtml`), fontforge |
| Imaging | ImageMagick 7, TwelveMonkeys ImageIO (TIFF/WebP/PSD/BMP), Batik (SVG), OpenCV (Python, scan extraction), unpaper, pngquant |
| Compression/repair | Ghostscript 10 (built from source), QPDF 12 |
| OCR | Tesseract 5 + OCRmyPDF (+ OSD orientation detection) |
| Data extraction | Tabula (PDF tables), OpenCSV, POI (Excel out), zxing (barcodes) |
| Email | simple-java-mail + outlook-module (EML/MSG→PDF) |
| Persistence (proprietary) | Spring Data JPA (H2/Postgres), Redis, Spring Security incl. OAuth2/SAML SSO, mail |
| Other | Rhino (JS eval), flexmark/commonmark (Markdown), javaluator, veraPDF validation-model, Micrometer/PostHog |

### 2.2 Processing pipeline

- Stateless REST API (`/api/v1/...`) organized by domain: **general** (page ops), **converters**, **security**, **misc**, **filters**, **forms**, **pipeline**, **analysis**.
- Files processed in memory/temp dirs; no server-side file persistence.
- **Pipeline system**: JSON-defined multi-step workflows + watched-folder directory processor.
- External tools invoked via `ProcessExecutor` (shell-out with semaphore-based concurrency limits) — this is the dominant integration pattern for conversions, OCR, compression, and repair.
- Frontend performs its own client-side work (rendering, thumbnails, page editing state) and calls the backend per tool operation.

### 2.3 Coupling assessment

**Loosely coupled / easily redesigned:** REST layer, pipeline orchestration, config system, i18n, endpoint enable/disable groups, the entire frontend (already TS).

**Tightly coupled to Java:** PDFBox usage is pervasive (~every controller), BouncyCastle signing/validation, POI Excel generation, Tabula table extraction, veraPDF/preflight PDF-A validation, jPDFium rendering.

**Tightly coupled to native Linux binaries:** all Office/ebook/HTML conversions, OCR, Ghostscript compression & PDF/A conversion, QPDF repair/decompress, ImageMagick raster work, OpenCV scan detection.

---

## 3. Feature-by-Feature Feasibility Matrix

Legend — Difficulty: **E** Easy, **M** Moderate, **H** Hard, **XH** Extremely Hard. Parity: expected behavioral match vs. current implementation. "Browser" = feasible fully client-side.

### 3.1 Page operations (general)

| Feature (endpoint) | Current impl | JS/TS approach | Difficulty | Parity | Browser |
|---|---|---|---|---|---|
| Merge | PDFBox | `pdf-lib` copy pages | E | ~100% | Yes |
| Split (pages/size/chapters/sections) | PDFBox (+jPDFium for size calc) | `pdf-lib` + `pdf.js` outline API | E–M | ~95% | Yes |
| Rotate / Crop / Scale pages | PDFBox | `pdf-lib` | E | ~100% | Yes |
| Rearrange / remove / duplicate pages | PDFBox | `pdf-lib` | E | ~100% | Yes |
| Multi-page layout (N-up) / Booklet imposition / Poster split | PDFBox | `pdf-lib` embedPage/XObject | M | ~95% | Yes |
| PDF-to-single-page | PDFBox | `pdf-lib` | E | ~100% | Yes |
| Overlay PDFs | PDFBox | `pdf-lib` embedded pages | M | ~95% | Yes |
| Edit table of contents | PDFBox outline tree | `pdf-lib` low-level dict manipulation (no high-level outline API — write one) | M | ~95% | Yes |
| Edit text (in-place PDF text editing) | PDFBox content stream rewriting + font handling (fontforge assist) | `pdf.js` text extraction + custom content-stream editor; font subsetting via `fontkit`. Significant custom work | H | ~85% | Yes |
| Filters (page count/size/rotation checks) | PDFBox | `pdf-lib`/`pdf.js` | E | ~100% | Yes |

### 3.2 Converters

| Feature | Current impl | JS/TS approach | Difficulty | Parity | Browser |
|---|---|---|---|---|---|
| Image → PDF | PDFBox + ImageIO | `pdf-lib` (JPEG/PNG native; TIFF/WebP/BMP via `sharp` (Node) or WASM codecs / canvas) | E–M | ~95% | Yes |
| PDF → Image | jPDFium/PDFBox rendering | `pdf.js` render to canvas (browser) / `@napi-rs/canvas` or `pdfium-wasm` (Node) | E | ~95% (font edge cases) | Yes |
| Office (docx/xlsx/pptx/odt…) → PDF | LibreOffice unoserver | **No pure-JS equivalent at parity.** Options: (a) LibreOffice WASM (ZetaOffice) — ~300MB, experimental, desktop-class memory; (b) `mammoth`/`docx-preview` → HTML → Chromium print — lossy for complex docs, no xlsx/pptx parity; (c) keep native sidecar | XH | 50–70% pure-JS; 100% hybrid | Partially |
| PDF → Word/PowerPoint/ODT | LibreOffice | Same problem, reverse direction is even harder. `pdf2docx`-style reconstruction from `pdf.js` geometry is a research project | XH | 40–60% | No |
| PDF → HTML | LibreOffice/poppler `pdftohtml` | `pdf.js` text+position dump → HTML reconstruction (custom); fidelity below poppler | H | ~70% | Yes |
| PDF → Excel / CSV (table extraction) | Tabula | No mature JS Tabula port. Custom heuristics on `pdf.js` text geometry, output via `exceljs`/SheetJS | H | ~75% | Yes |
| HTML → PDF | WeasyPrint | **Node:** Playwright/Puppeteer + Chromium (excellent, arguably better than WeasyPrint). **Browser:** no direct API; `paged.js` + print or `jsPDF.html()` (poor) | M (Node) / H (browser) | ~95% Node | Limited |
| Website → PDF | WeasyPrint URL mode | Playwright (Node). SSRF guarding must be reimplemented | M | ~100% | No (CORS) |
| Markdown → PDF | commonmark/flexmark + WeasyPrint | `remark`/`marked` → HTML → Chromium (Node) or direct `pdfkit` layout | E–M | ~95% | Partial |
| PDF → Markdown | jPDFium + heading detection heuristics | `pdf.js` + port the same heuristics | M | ~90% | Yes |
| Ebook (EPUB/MOBI/AZW3/CBR…) → PDF | Calibre (Qt WebEngine) | EPUB: `epub.js`/`foliate-js` → HTML → Chromium (Node), decent. MOBI/AZW3: weak JS parsers. CBR: `node-unrar-js` (WASM) + image PDF — fine. Full Calibre format matrix: unreachable | H–XH | ~70% (EPUB/CBZ/CBR ok, exotic formats no) | Partial |
| PDF → EPUB | Calibre | Custom: `pdf.js` extraction → EPUB packaging (`jszip`). Reflow quality below Calibre | H | ~70% | Yes |
| EML/MSG → PDF | simple-java-mail + WeasyPrint | `postal-mime` / `@kenjiuno/msgreader` → HTML → Chromium; attachment embedding via `pdf-lib` | M | ~90% | Partial |
| SVG → PDF | Batik | `svg2pdf.js` or `resvg-js`(WASM)+embed; Chromium print for complex SVG | M | ~90% | Yes |
| PDF → PDF/A | Ghostscript | **Blocker in pure JS.** No JS/WASM PDF/A converter exists. Ghostscript-WASM builds exist but are AGPL and slow. Custom PDF/A-1b conversion (fonts embedding, XMP, output intents, transparency flattening) is a multi-quarter project | XH | ~50% (basic PDF/A-2b conformance achievable; validation-grade output uncertain) | No |
| PDF/A validation | veraPDF + PDFBox preflight | **No JS equivalent.** veraPDF is the industry reference; nothing comparable in JS | XH | <30% | No |
| PDF → JSON / JSON → PDF (full fidelity round-trip) | PDFBox + fontforge glyph work | `pdf.js` low-level + `fontkit`; fontforge steps need WASM fontforge (exists, heavy) or reimplementation | H | ~80% | Yes |
| PDF → Video | ffmpeg (currently disabled due to CVEs) | `ffmpeg.wasm` (slow, 4GB limit) or native ffmpeg (Node). Already disabled upstream | M | n/a | No |
| Vector export (EPS/PS) | Ghostscript/Inkscape-class work | Very weak JS story | XH | <50% | No |

### 3.3 Security features

| Feature | Current impl | JS/TS approach | Difficulty | Parity | Browser |
|---|---|---|---|---|---|
| Add/remove password, set permissions | PDFBox crypto | `pdf-lib` lacks encryption; use `qpdf-wasm` (Apache-2.0, mature core) or `@cantoo/pdf-lib` fork with AES-256 | M | ~95% | Yes (WASM) |
| Certificate signing (PKCS#12) | PDFBox + BouncyCastle | `@signpdf/signpdf` + `PKI.js`/`pkijs` CMS; PAdES-B feasible; visible signatures via `pdf-lib` | M–H | ~90% | Yes (WebCrypto) |
| Hardware signing (PKCS#11/HSM) | SunPKCS11 | `pkcs11js` is a **native Node addon** (not pure JS); browsers cannot reach PKCS#11 at all — needs a local signing agent | H | Node ~90%, browser 0% | No |
| Timestamping (RFC 3161) | BouncyCastle TSP | `PKI.js` supports TSP structures; client code custom | M | ~90% | Yes |
| Signature validation | BouncyCastle + PDFBox | Hard part: revocation (CRL/OCSP), chain building, LTV, DSS. `PKI.js` gives primitives; full validation engine is a serious project | H | ~75% | Partial (CORS blocks CRL/OCSP fetches) |
| Redaction (text + area, true content removal) | Custom PDFBox content-stream surgery | Port to custom TS content-stream editor on `pdf.js` tokenizer. The Java implementation is large and subtle; equivalent effort in TS | H | ~90% | Yes |
| Sanitize (remove JS/embedded files/links/metadata) | PDFBox | `pdf-lib` low-level dict removal | E–M | ~95% | Yes |
| Watermark (text/image) | PDFBox | `pdf-lib` (CJK fonts via `fontkit` embedding) | E | ~95% | Yes |
| Stamps, page numbers, comments | PDFBox | `pdf-lib` (annotation support partial — custom annotation dicts needed) | M | ~90% | Yes |
| Get info on PDF (deep inspection) | PDFBox | `pdf.js` low-level API | M | ~90% | Yes |
| Auto-redact by pattern | PDFBox text search + redaction | Same as redaction | H | ~90% | Yes |

### 3.4 Misc / OCR / compression

| Feature | Current impl | JS/TS approach | Difficulty | Parity | Browser |
|---|---|---|---|---|---|
| OCR | OCRmyPDF + Tesseract 5 (+OSD, unpaper, deskew) | `tesseract.js` (WASM Tesseract). Real gaps: 2–10× slower, weaker layout pipeline; OCRmyPDF's preprocessing (unpaper, deskew via OpenCV.js — portable) and hOCR→invisible-text-layer must be rebuilt (hocr handling: custom, feasible). Node alternative: spawn native tesseract (not pure JS) | H | ~80% quality, ~30% speed pure-WASM | Yes (slow) |
| Compress | Ghostscript (levels ≥6) + QPDF + image downsampling | `qpdf-wasm` (structure/streams) + image re-encoding via canvas/`sharp`/`@jsquash` codecs. Ghostscript's global optimization (font dedup/subsetting, transparency flattening) not fully matchable; JBIG2/JPX **encoding** unavailable in JS | H | ~80–85% of GS ratios | Yes |
| Decompress PDF | QPDF | `qpdf-wasm` (`--qdf`) | E | ~100% | Yes |
| Repair | QPDF + Ghostscript fallback | `qpdf-wasm` handles many cases; GS-class rebuild of badly broken files not matched | M | ~80% | Yes |
| Flatten (forms/annotations) | PDFBox | `pdf-lib` form flatten (built-in) + annotation appearance stamping | E–M | ~95% | Yes |
| Extract images | PDFBox ImageIO | `pdf.js` image XObject decode (JBIG2/JPX/CCITT decoders included in pdf.js) | M | ~95% | Yes |
| Extract image scans (photo-of-document detection) | Python OpenCV | `opencv.js` (official WASM) — same algorithms portable | M | ~95% | Yes |
| Scanner effect / Mobile scanner | OpenCV + ImageMagick | `opencv.js` + canvas filters or `magick-wasm` | M | ~90% | Yes |
| Blank page detection/removal | PDFBox render + pixel analysis | `pdf.js` render + canvas pixel analysis | E | ~95% | Yes |
| Auto-rename (content heuristics) | PDFBox text extraction | `pdf.js` text | E | ~95% | Yes |
| Auto-split by QR/barcode separator | zxing | `zxing-wasm` / `jsQR` | E | ~95% | Yes |
| Metadata edit | PDFBox + xmpbox | `pdf-lib` info dict; XMP: custom XML handling (no strong JS XMP lib) | M | ~90% | Yes |
| Attachments (embed/extract) | PDFBox | `pdf-lib` low-level EmbeddedFiles | M | ~95% | Yes |
| Overlay image, replace/invert colors | PDFBox | `pdf-lib` + content stream ops | M | ~90% | Yes |
| Remove images | PDFBox | custom content-stream filtering | M | ~90% | Yes |
| Fake-scan effect, print file, show JS, unlock forms | PDFBox/Rhino | trivial or native-to-JS | E | ~95% | Yes |
| Form fill (incl. from CSV/JSON payloads) | PDFBox AcroForm | `pdf-lib` forms (good AcroForm support; XFA unsupported — pdf.js renders XFA but can't fill/save) | M | ~90% (XFA gap) | Yes |

### 3.5 Platform features

| Feature | Current impl | JS/TS approach | Difficulty | Parity |
|---|---|---|---|---|
| REST API + OpenAPI | Spring Boot + springdoc | NestJS/Fastify/Hono + zod-openapi | E | 100% |
| Pipeline (JSON workflows, watched folders) | Spring + ProcessExecutor | BullMQ/queue + `chokidar` | M | 100% |
| Auth: users, teams, OAuth2, SAML SSO, sessions | Spring Security + JPA + Redis | Auth.js/Passport + `@node-saml`, Drizzle/Prisma, Redis | M–H (SAML edge cases) | ~95% |
| Audit, rate limiting, posthog, mail | Spring ecosystem | bucket4j→`rate-limiter-flexible`, `nodemailer`, posthog-node | E | 100% |
| AI engine (Python FastAPI) | pydantic-ai | Port to TS: Vercel AI SDK / Anthropic+OpenAI SDKs with structured outputs; or keep Python | M | ~100% |
| Desktop (Tauri) | Already Tauri + bundled JRE backend | **Improves**: pure-TS backend removes the bundled JRE entirely | M | >100% |

---

## 4. Technology Mapping

| Current | Purpose | JS/TS replacement | Maturity | Limitations |
|---|---|---|---|---|
| Apache PDFBox | Core PDF read/write | `pdf-lib` (write/manipulate) + `pdf.js` (parse/render/extract) | Both very mature | pdf-lib: no encryption, no incremental save, whole-doc in memory, weak annotation/outline high-level APIs (use forks: `@cantoo/pdf-lib`); pdf.js is read-only |
| jPDFium (PDFium JNI) | Rendering, size estimation | `pdf.js` (canonical JS renderer) or `pdfium-wasm`/`@hyzyla/pdfium` | Mature | Slightly different rasterization than PDFium; pdfium-wasm closes that gap |
| BouncyCastle | Signing, TSP, validation | `PKI.js` + WebCrypto + `@signpdf/*` | Mature primitives | No turnkey PAdES-LTV or validation engine; assemble yourself |
| PDFBox preflight + veraPDF | PDF/A validation | **None** | — | Industry-grade PDF/A validation does not exist in JS; would call veraPDF as service |
| Ghostscript | Compression, PDF/A, repair, PS/EPS | `qpdf-wasm` + image pipelines (partial); `ghostscript-wasm` exists but **AGPL** and slow | Partial | Biggest single quality gap; AGPL contamination risk if compiled in |
| QPDF | Repair, decompress, encryption, linearization | `qpdf-wasm` (e.g. `@jspawn/qpdf-wasm`) — real QPDF compiled to WASM, Apache-2.0 | Good | 4GB WASM memory ceiling; large-file streaming limited |
| LibreOffice + unoserver | Office↔PDF | ZetaOffice/LibreOffice-WASM (experimental, huge) or lossy HTML chains (`mammoth`, SheetJS render, Chromium print) | Immature for this use | The #1 parity blocker in pure JS |
| Calibre | Ebook↔PDF | `epub.js`/`foliate-js` + Chromium; `node-unrar-js` for CBR | Partial | MOBI/AZW3/exotic formats effectively lost |
| WeasyPrint | HTML/URL/MD/EML→PDF | Playwright/Puppeteer + Chromium (Node); `paged.js` for print CSS | Very mature | Not pure-JS (Chromium binary); browser can't self-print to PDF programmatically |
| Tesseract + OCRmyPDF | OCR | `tesseract.js` + custom hOCR overlay + `opencv.js` preprocessing | Mature (tesseract.js) | 2–10× slower; OCRmyPDF's mature pipeline (rotation, threshold, PDF/A output) must be rebuilt |
| ImageMagick 7 | Raster ops | `sharp` (Node, libvips — native npm) or `@imagemagick/magick-wasm` (Apache-2.0) | Both mature | magick-wasm slower than native; sharp not browser-capable |
| OpenCV (Python) | Scan detection, deskew | `opencv.js` (official) | Mature | Bundle size (~8MB WASM) |
| unpaper / pngquant / fontforge | OCR cleanup / PNG quant / font surgery | no port / `libimagequant-wasm` / `fontforge-wasm` (heavy) or `fontkit`+`opentype.js` | Weak/OK/Weak | unpaper: reimplement subset in opencv.js |
| Apache POI | Excel generation | `exceljs`, SheetJS | Very mature | None significant for output |
| Tabula | PDF table extraction | Custom on `pdf.js` geometry (no mature port) | — | Meaningful engineering; parity ~75–85% |
| Batik | SVG→PDF | `svg2pdf.js`, `resvg-js`, or Chromium | Good | Complex SVG filters vary |
| zxing | Barcodes/QR | `zxing-wasm`, `jsQR` | Mature | None |
| TwelveMonkeys ImageIO | TIFF/WebP/PSD/BMP decode | `sharp` / `utif.js` / `@jsquash/*` codecs | Good | PSD and exotic formats weaker |
| flexmark/commonmark | Markdown | `remark`/`marked`/`turndown` | Very mature | None |
| simple-java-mail / outlook-module | EML/MSG parsing | `postal-mime`, `@kenjiuno/msgreader` | Good | Complex MSG/TNEF edge cases |
| Rhino, javaluator | JS eval, math | Native JS, `mathjs` | Trivial | None |
| Spring Boot / Security / JPA / Redis | Platform | NestJS or Hono/Fastify; Auth.js/Passport + `@node-saml`; Drizzle/Prisma; ioredis | Very mature | SAML libraries in Node are serviceable but less battle-tested than Spring |
| Python engine (pydantic-ai) | AI reasoning | Vercel AI SDK / provider SDKs + zod structured outputs | Mature | None |

---

## 5. Deployment Models

### 5.1 Fully client-side (browser only)
- **Works (≈60–65 of ~90 endpoints):** all page ops, forms, watermark/stamps, metadata, sanitize, extract images/text, blank-page detection, QR autosplit, img↔pdf, svg→pdf, md→pdf (basic), compress (qpdf-wasm + canvas re-encode), decompress, repair (qpdf), password/permissions (qpdf-wasm), basic cert signing (WebCrypto/P12), redaction, table extraction, scan effects (opencv.js), OCR (tesseract.js, slow).
- **Needs modification:** OCR (worker pool + WASM-SIMD, expect seconds/page), compress (lower ratios), signature validation (CORS blocks CRL/OCSP — proxy needed).
- **Not practical:** Office↔PDF, PDF/A conversion+validation, website→PDF (CORS), HTML→PDF at fidelity, ebook conversion beyond EPUB/CBZ, PKCS#11, huge files (browser tab memory ceiling ~2–4GB; WASM32 4GB; the current "100GB+" target is only achievable for streaming-friendly ops, and `pdf-lib` is not streaming).

### 5.2 Node.js server
- Everything client-side works, plus: Playwright/Chromium gives excellent HTML/website/MD/EML→PDF; `sharp` for fast imaging; native `tesseract` optionally; worker_threads pools; large-file handling better but `pdf-lib`'s full-load model still caps practical file sizes (need `mupdf-wasm` (AGPL) or incremental custom parser for multi-GB files).
- **Still missing without native sidecars:** LibreOffice-parity Office conversion, veraPDF, Ghostscript-grade PDF/A + max compression, Calibre format matrix, PS/EPS.

### 5.3 Serverless
- **AWS Lambda (container image, 10GB):** most WASM tools + Chromium (`@sparticuz/chromium`) fit; 15-min limit is fine for most ops; OCR of large docs needs step-function chunking. Viable.
- **Vercel/Netlify Functions:** size (250MB) and duration limits bite; fine for light page ops; Chromium via sparticuz on Vercel functions is possible but tight. Partially viable.
- **Cloudflare Workers:** 128MB memory / CPU-ms limits — only metadata-light operations on small files; no Chromium (Browser Rendering API can substitute for HTML→PDF). Marginal.
- General pattern: serverless suits the **API tier + small/medium files**; long OCR/conversion jobs need queues + containers (which re-admits the hybrid).

### 5.4 Hybrid (recommended)
Browser does page-ops locally (zero upload, privacy win — already partially true today); TS server (Node containers) handles everything JS-capable; an **optional conversion sidecar** (slim Docker with LibreOffice+unoserver, Ghostscript, OCRmyPDF, veraPDF, Calibre) covers the parity gaps, feature-flagged exactly like current endpoint groups (`qpdf`, `Ghostscript`, `tesseract` groups already exist in the config model, so graceful degradation is an established pattern in this codebase).

---

## 6. Performance Analysis

| Concern | Assessment |
|---|---|
| CPU-heavy ops (OCR, compress, render) | WASM ≈ 0.5–0.7× native for QPDF/ImageMagick-class work; **tesseract.js 2–10× slower** than native Tesseract; Chromium print ≈ WeasyPrint or better |
| Memory | `pdf-lib` loads and re-serializes whole documents — 3–5× file size in heap. Current Java stack streams via PDFBox scratch files. Multi-GB PDFs in a browser tab will crash; server-side needs a streaming-capable core (custom, or mupdf-wasm w/ licensing caveat). **The stated 100GB+ target is not reachable in pure JS today for rewrite-style ops.** |
| WASM ceilings | wasm32 = 4GB per instance (Memory64 exists but tool support lags); file processing must chunk |
| Streaming | Node Streams/Web Streams fine for I/O, but PDF is not a streaming-friendly format for structural edits; page-level ops can be chunked, global ops (linearize, compress, PDF/A) cannot |
| Concurrency | Node worker_threads / browser Web Workers replace the current semaphore-throttled process pool; JS single-thread event loop is fine since heavy work sits in workers/WASM |
| Startup | Node cold start ≪ JVM — serverless benefit |
| Ops that get significantly slower | OCR (biggest regression), Ghostscript-level compression (slower *and* lower ratio), Office conversion (if attempted via WASM LibreOffice: much slower), large-file split/merge (no scratch-file streaming) |

---

## 7. Browser Compatibility

- **WebAssembly:** the load-bearing technology — qpdf, opencv, tesseract, imagemagick, zxing, resvg all have credible WASM builds. SIMD widely available; threads require COOP/COEP headers (cross-origin isolation) — affects embedding and CDN setup.
- **Web Workers / OffscreenCanvas:** already used by the frontend for thumbnails; pattern extends to all heavy ops.
- **File System Access API:** Chromium-only (Safari/Firefox partial) — fine as progressive enhancement for watched-folder-like UX; not a dependency.
- **Streams API:** good for download/upload piping; limited value for structural PDF edits.
- **Security restrictions that matter:** CORS (website→PDF, CRL/OCSP fetching, remote images in HTML→PDF), cross-origin isolation for WASM threads, no PKCS#11/smart-card access, memory limits per tab, no programmatic "print to PDF".

---

## 8. Missing Capabilities (Pure-JS Blockers)

1. **LibreOffice-parity Office↔PDF conversion.** Why: decades of layout-engine work; no JS reimplementation exists; LibreOffice-WASM is experimental and enormous. Workaround: sidecar service or lossy HTML-chain conversion. Impact: high — Office conversion is a marquee feature.
2. **PDF/A conversion + validation (Ghostscript + veraPDF).** Why: spec-heavy, reference implementations are C/Java. Workaround: sidecar; or ship "best-effort PDF/A-2b" without validation guarantees. Impact: high for compliance-driven users.
3. **Production-grade OCR speed.** tesseract.js works but is slow. Workaround: server-side native tesseract (hybrid), WebGPU OCR models (e.g. transformer OCR) are emerging but unproven for this use. Impact: medium-high.
4. **Ghostscript-class compression ratios.** Workaround: qpdf + aggressive image re-encoding gets ~80–85% of the way. Impact: medium.
5. **Ebook format matrix (MOBI/AZW3/DJVU…).** Workaround: keep Calibre sidecar or drop to EPUB/CBZ/CBR. Impact: medium-low.
6. **PKCS#11 hardware signing in browser.** Impossible by design. Workaround: Node native addon (server) or local signing agent app. Impact: low-medium (niche feature).
7. **100GB-class file handling.** JS heap + pdf-lib architecture cannot do this. Workaround: chunked page-streaming for a subset of ops; document a lower ceiling (e.g. 2–4GB browser, ~10–20GB server with a custom streaming core). Impact: depends how real that workload is.
8. **JBIG2/JPEG2000 *encoding*** (decode is fine via pdf.js). No JS encoders. Impact: low (affects max compression of scanned docs).
9. **XFA forms.** pdf.js renders XFA read-only; no JS library fills/saves XFA. Impact: low (XFA is deprecated) but nonzero for government forms.

---

## 9. Recommended Architecture (if proceeding)

- **Monorepo (pnpm + turborepo)**: `packages/pdf-core` (pure TS+WASM engine, isomorphic), `packages/tools/*` (one package per tool family, mirroring current endpoint groups), `apps/web` (existing React frontend, largely reusable as-is), `apps/server` (Hono or NestJS — Hono for edge-portability, NestJS if the proprietary platform tier ports too), `apps/desktop` (existing Tauri, now bundling the TS engine instead of a JRE — major win), `services/convert-sidecar` (optional container: LibreOffice/GS/OCRmyPDF/veraPDF behind a tiny HTTP contract).
- **Engine design:** every tool is an isomorphic function `(input: PdfSource, params) → PdfResult` running in a Web Worker (browser) or worker_thread (Node); capability registry declares where each tool can run (browser / node / sidecar) — the API layer and UI both read this registry (this generalizes today's endpoint-group enable/disable).
- **PDF stack:** `pdf.js` for parsing/render/extraction; `pdf-lib` (or a maintained fork) for mutation; `qpdf-wasm` for encryption/repair/linearize; `fontkit` for fonts; one internal `ContentStreamEditor` module (needed by redaction, edit-text, remove-images — build once, reuse).
- **State/UI:** keep the existing FileContext/IndexedDB/worker architecture — it already matches this design.
- **Testing:** golden-file corpus (reuse `testing/` cucumber corpus), pixel-diff rendering tests via pdf.js raster, round-trip invariants, and differential testing against the current Java API during migration (same input → compare outputs).

## 10. Risk Assessment

| Risk | Severity | Notes |
|---|---|---|
| Office conversion parity | **Blocker (pure JS)** | Mitigate with sidecar or explicit feature loss |
| PDF/A + validation | **Blocker (pure JS)** | Sidecar |
| pdf-lib maintenance status | High | Core lib is lightly maintained; plan for a fork or in-house low-level layer (as Stirling already forked jpdfium, precedent exists) |
| Large-file memory model | High | Requires custom streaming design; cap expectations |
| OCR speed regression | Medium-High | Hybrid native tesseract |
| AGPL contamination (ghostscript-wasm, mupdf-wasm) | Medium | Avoid compiling AGPL engines into the distributed app; process-boundary (sidecar) is safe as today |
| Signature validation completeness | Medium | Long-tail of broken/legacy signatures the BC stack handles |
| Rewrite opportunity cost | High | ~90 endpoints, mature edge-case handling accumulated over years; expect 12–24 engineer-months for the JS-feasible 70% alone |
| Ecosystem churn | Low-Medium | Chosen libs (pdf.js, sharp, exceljs, Playwright) are institutionally backed |

## 11. Phased Roadmap (hybrid target)

| Phase | Scope | Complexity | Milestone |
|---|---|---|---|
| 0 | Foundations: monorepo, `pdf-core`, capability registry, worker runtime, golden-test harness + differential tests vs. Java API | M | One tool (merge) runs browser+Node with identical output |
| 1 | Page operations & forms tier (~35 endpoints: merge/split/rotate/crop/scale/rearrange/layout/overlay/TOC/filters/forms/flatten/metadata/watermark/stamps/attachments/sanitize) | M | Browser-only mode covers the everyday toolset |
| 2 | Imaging tier: img↔pdf, extract images, scan tools (opencv.js), blank pages, QR autosplit, barcode, scanner effects | M | |
| 3 | Compression/repair/crypto: qpdf-wasm integration, compress pipeline, passwords/permissions, decompress, repair | M–H | Compress within 15% of GS ratios on benchmark corpus |
| 4 | Server tier: Hono/NestJS API (OpenAPI-compatible with current `/api/v1`), pipeline engine (BullMQ + chokidar), Playwright chain (HTML/website/MD/EML→PDF) | M | Drop-in API compatibility for ported endpoints |
| 5 | Security tier: signing (PKI.js/@signpdf), timestamps, validation (phase-in), redaction via ContentStreamEditor, get-info | H | |
| 6 | OCR + text-editing: tesseract.js pipeline w/ preprocessing, hOCR overlay; edit-text; PDF→MD/HTML/CSV/Excel extraction | H | |
| 7 | Sidecar contract + graceful degradation: LibreOffice/GS/veraPDF/Calibre container; wire capability registry; serverless packaging (Lambda container, sparticuz Chromium) | M | Full parity when sidecar present |
| 8 | Platform tier (if needed): auth/SSO/teams/audit port, AI engine port to TS, Tauri desktop swap (drop JRE) | M–H | Desktop app without JVM |

Rough order: Phases 0–3 ≈ 2 quarters for a small team; full program ≈ 4–6 quarters.

## 12. Final Verdict

- **Feasibility score: 68% (pure JS/TS at parity) / ~90% (hybrid).**
- **A full pure-JS rewrite is not advisable** if Office conversion, PDF/A workflows, and current OCR throughput are hard requirements — those would ship materially worse.
- **A hybrid rewrite is practical and attractive**: ~70% of endpoints become isomorphic TS (many gaining offline/browser execution and privacy benefits), the JVM disappears from the desktop bundle, serverless deployment becomes viable for the common path, and the native tools shrink to one optional, well-bounded sidecar — the same process-boundary pattern the project already uses, with the same graceful-degradation config model it already has.
