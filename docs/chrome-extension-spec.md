# Stirling Quick Upload — Chrome Extension Specification

Status: draft, pre-implementation
Purpose: reference spec for building the companion Chrome extension from scratch — a lightweight "Adobe Acrobat extension" alternative that reduces friction between browsing and Stirling PDF's web app, without requiring the user to manually download/re-upload files.

This document covers: goals, architecture, the full technical bypass mechanism for Stirling's onboarding gates (with exact source references), a prioritized feature roadmap, and open risks.

---

## 1. Goal

Users currently have to download a PDF, then separately upload it to a PDF tool to do anything beyond viewing. The extension removes that round-trip by getting the file (or the user) into Stirling's hosted web app (`stirling.com/app` or a self-hosted instance) as directly as possible, in as few clicks as possible.

Non-goals for v1: replacing Chrome's PDF viewer outright, building any server-side component, or bundling a PDF rendering engine into the extension. The extension is a thin client that leans entirely on Stirling's existing hosted app for actual PDF work.

---

## 2. Design principles

1. **Low overhead / low surface area.** Prefer mechanisms that reuse Stirling's own already-working UI (its native file dropzone, its own tool panels) over mechanisms that duplicate them inside the extension. Every piece of DOM-dependent logic we own is a maintenance liability against a frontend we don't control.
2. **Privacy by default, convenience by opt-in.** Never auto-upload a file the user hasn't explicitly asked to send anywhere. Default behavior should require one deliberate action (click an icon/button); more aggressive automatic behavior (e.g. auto-redirecting every PDF click straight to Stirling) is a user-enabled setting, not a default.
3. **Graceful degradation over silent failure.** Every automated step (bypassing onboarding, clicking a button, waiting for state) must have a bounded timeout and a safe fallback — worst case, the user lands on a normal Stirling page and can click through manually. Never hang, never loop forever, never leave the user stuck with no feedback.
4. **Locale-independence where possible.** Prefer storage keys, URL params, and technical signals (e.g. an auth-token appearing in `localStorage`) over matching translated UI text. Text-matching (e.g. an `aria-label`) is an acceptable *fallback*, not a primary mechanism, since Stirling is internationalized and labels vary by locale.
5. **Configurable target.** Never hardcode `stirling.com` as the only possible destination — support a self-hosted Stirling instance via an options page, since the underlying project is MIT-licensed and self-hosting is a first-class use case for this audience.

---

## 3. Architecture overview

```
┌─────────────────────────────────────────────────────────────┐
│ Extension                                                    │
│                                                               │
│  popup.html/js        → thin launcher: list of {label, icon, │
│                          tool-route} buttons, one shared      │
│                          "open Stirling at this route" call   │
│                                                               │
│  background.js        → service worker: opens/reuses a tab   │
│                          at the target URL; owns the file-    │
│                          injection bridge for the cases that  │
│                          need it (native-viewer button,       │
│                          convert-to-PDF capture)               │
│                                                               │
│  content-onboarding.js→ runs on stirling.com/*, document_start│
│                          seeds onboarding-bypass storage keys, │
│                          waits for guest-auth token, redirects │
│                          or clicks through as needed           │
│                                                               │
│  content-pdf-detect.js→ runs on *.pdf and PDF-serving pages,   │
│                          injects the "Open in Stirling"        │
│                          overlay button (Phase 2)               │
│                                                               │
│  options.html/js      → self-hosted domain config, opt-in     │
│                          "always open PDFs in Stirling" toggle │
└─────────────────────────────────────────────────────────────┘
                    │
                    ▼  (mostly: just open a URL)
┌─────────────────────────────────────────────────────────────┐
│ Stirling PDF web app (stirling.com/app or self-hosted)       │
│  — owns all actual file intake (native dropzone, file input), │
│    all tool UI, all processing. Extension does not reimplement│
│    any of this.                                                │
└─────────────────────────────────────────────────────────────┘
```

The extension owns exactly three things: **where to send the user** (URL construction), **getting past onboarding once there** (storage/query-param bypass), and **handing over bytes the extension already has that have no natural upload surface** (the injection bridge, used sparingly — see §6.5).

---

## 4. The onboarding bypass — technical deep dive

This section documents what was reverse-engineered directly from the Stirling PDF frontend source (`frontend/editor/src/`) during spec research. File paths and key names below are exact as of the time of writing; **re-verify against the live source before building**, since this is unofficial/internal app behavior, not a documented public API.

### 4.1 Two independent gates

Stirling's SaaS build has **two separate onboarding systems** that must both be handled. They are not wired together — bypassing one does not bypass the other.

**Gate A — the guest login/signup screen.**
File: `frontend/editor/src/saas/routes/Landing.tsx`, `frontend/editor/src/saas/hooks/useAutoAnonymousAuth.ts`.

Whether this screen appears depends on the route:

```ts
// useAutoAnonymousAuth.ts
shouldAutoAuthenticate = !isAuthRoute(path) && !isHomeRoute(path) && isToolRoute(path)
```

- On the **bare home route** (`/app`), auto-auth is *not* triggered — the user sees the Login/Signup screen with a "Skip →" button (`handleAnonymousSignIn` in `saas/routes/Login.tsx`, which calls `signInAnonymously()` from `saas/auth/supabase.ts`).
- On any **tool route** (`/app/merge`, `/app/compress`, `/app/convert`, etc. — the full map is `frontend/editor/src/core/utils/urlMapping.ts`'s `URL_TO_TOOL_MAP`), the app silently calls `signInAnonymously()` in the background with **no UI shown at all**.

**Implication:** always land the first navigation on a tool route, never the bare `/app` root, to avoid the manual "Skip" click entirely.

**Gate B — the onboarding modal(s).** Two independent sub-systems live under this gate:

- **`SaasOnboardingModal`** (the free-editor/usage/team/desktop-install slide sequence — this is what actually renders in the SaaS build). Gated in `frontend/editor/src/saas/components/OnboardingBootstrap.tsx`:
  ```ts
  const STORAGE_KEY = "saas_onboarding_seen"; // localStorage, plain "true"/absent
  const hasSeenOnboarding = localStorage.getItem(STORAGE_KEY) === "true";
  if (user && !hasSeenOnboarding && !loading && !showModal) setShowModal(true);
  ```
  Pre-setting `localStorage.setItem("saas_onboarding_seen", "true")` before this component's effect runs suppresses it entirely — this is the **primary, load-bearing bypass**.

- **The core `Onboarding.tsx` orchestrator** (a separate tour/slide system: license notice, first-login password change, MFA setup, analytics consent, admin/whatsnew tours). File: `frontend/editor/src/core/components/onboarding/Onboarding.tsx`:
  ```ts
  if (bypassOnboarding) return null; // line ~422, hard top-level short-circuit
  ```
  `bypassOnboarding` comes from `frontend/editor/src/core/components/onboarding/useBypassOnboarding.ts`, which reads the **`?bypassOnboarding=true` query parameter**, persists it to `sessionStorage` (`onboarding::bypass-all`), and calls `markOnboardingCompleted()` (which sets `localStorage["onboarding::completed"] = "true"`, from `frontend/editor/src/core/components/onboarding/orchestrator/onboardingStorage.ts`).

  A related, non-authoritative side effect: `OnboardingBootstrap.tsx` also unconditionally stamps four flags into `frontend/editor/src/core/services/preferencesService.ts`'s `localStorage["stirlingpdf_preferences"]` object (`toolPanelModePromptSeen`, `hasSelectedToolPanelMode`, `hasSeenIntroOnboarding`, `hasCompletedOnboarding`, all `true`) to keep *other* trigger paths in the core orchestrator from firing. This is defense-in-depth, not the primary mechanism — don't rely on it alone, and don't blindly overwrite the object (it also stores unrelated prefs like `theme`/`logoVariant`; read-modify-write).

### 4.2 Full bypass recipe

1. Navigate to a **tool route**, not the bare root: `https://<stirling-host>/app/<tool-slug>?bypassOnboarding=true` (any slug from `URL_TO_TOOL_MAP` works — `merge` is a safe default).
2. Inject a content script at **`document_start`** (must run before the app's own JS reads these keys) that sets:
   - `localStorage["saas_onboarding_seen"] = "true"`
   - `localStorage["stirlingpdf_preferences"]` merged (not overwritten) with `{toolPanelModePromptSeen: true, hasSelectedToolPanelMode: true, hasSeenIntroOnboarding: true, hasCompletedOnboarding: true}`
3. The `?bypassOnboarding=true` query param handles Gate B's core-orchestrator side independently of step 2 — keep it even though it's partially redundant with step 2; it's the direct, code-level suppression, not an inferred side effect.
4. The tool route itself (step 1) handles Gate A automatically — no click needed.
5. **If you want to land on the full tool picker** rather than staying scoped to one tool, you need a second step once auth completes, because the bare home route only shows the app directly if a session already exists (see §4.1 Gate A). Two options, both viable, pick based on context:
   - **Redirect to `/app/?bypassOnboarding=true`** once authenticated — clean, locale-independent, but a full page reload (loses any in-page state). Best used *before* any file has been loaded into the tool panel.
   - **Click the "Back to all tools" control** in-page (`[aria-label="Back to all tools"]`) — no reload, preserves in-memory file state, but depends on a translated `aria-label` and DOM structure. Best used *after* a file is already loaded and must be preserved.

### 4.3 Detecting "authentication actually completed"

Don't redirect/click immediately — the anonymous sign-in is asynchronous. Detect completion via the Supabase session token landing in storage, rather than waiting on any UI element (locale-independent, doesn't depend on the app's render timing):

```
Object.keys(localStorage).some(k => k.startsWith("sb-") && k.endsWith("-auth-token"))
```

Verified against a live session: the actual key was `sb-auth-auth-token` (project ref `auth`) — the wildcard match is what makes this portable across environments/self-hosted instances with different Supabase project refs, rather than hardcoding the ref. The stored value is a JSON blob including `user.is_anonymous: true` (confirms it's the guest session, not a real account) and standard `access_token`/`refresh_token`/`expires_in` fields.

Poll for this key (bounded, e.g. 150ms interval / 15s timeout) before doing the redirect-to-home or click-through-to-home step. If the timeout elapses, don't redirect — leave the user on the tool page rather than risking a redirect into a still-unauthenticated home route (which would show the Login screen again).

### 4.4 Fragility and fallback notes

- Everything in §4 is unofficial, internal app behavior discovered by reading source, not a documented/stable API. **It can change without notice on any Stirling deploy.** Treat every step as best-effort with a bounded timeout, never a blocking assumption.
- The `aria-label="Back to all tools"` selector is translation-dependent — confirm the target locale before relying on it, or avoid it in favor of the redirect-based approach (§4.2 step 5, option 1) where locale independence matters more than avoiding a reload.
- If Gate A or Gate B's mechanism changes upstream, the safe failure mode is: the user sees the normal Login/onboarding screens and has to click through manually (a few extra clicks) — not a broken/blank page. Design the extension so this is what happens when detection times out, never a hard error.

---

## 5. Feature list, prioritized build order

### Phase 1 — MVP core loop
1. Manifest V3 skeleton (`action` with no popup-blocking default, no icon required for internal testing)
2. Background service worker: build target URL from a configurable base domain + tool slug + `bypassOnboarding=true`; open or reuse a tab (avoid duplicate-tab proliferation on repeated clicks)
3. Content script: onboarding-bypass flag seeding at `document_start` (§4.2 step 2)
4. Content script: auth-token detection (§4.3) → redirect-to-home-when-appropriate (§4.2 step 5, redirect variant)
5. Popup UI: static config-driven list of tool shortcuts + one generic "Upload a PDF" entry, all routed through the same shared launcher logic
6. Fallback behavior: bounded timeouts everywhere, no infinite waits, safe degrade to "user clicks through manually" (§4.4)

### Phase 2 — Native PDF viewer integration
7. Content script matching `*.pdf` / PDF-serving pages: inject an "Open in Stirling" overlay button on top of Chrome's built-in viewer
8. Background: on click, `fetch(tab.url)` to get bytes (works for http(s); local `file://` needs the user to grant "Allow access to file URLs" — surface this as a one-time setup prompt, not a silent failure)
9. File-injection bridge: base64-encode bytes across the messaging boundary, wait for the target tool's dropzone to exist (bounded `MutationObserver`), then synthetic-drop or set `input.files` — used *only* for bytes the extension already has with no natural upload surface, per design principle §2.1

### Phase 3 — Convert-to-PDF capture
10. `chrome.debugger` + `Page.printToPDF` path (high fidelity, shows a "being debugged" banner) or `html2canvas`-style capture (lower fidelity, no banner) — pick one as default, consider exposing both
11. Feed the resulting PDF blob through the same injection bridge as step 9

### Phase 4 — Discoverability & trust
12. Right-click context menu entry ("Open with Stirling") on PDF links / PDF pages
13. Options page: configurable Stirling host (self-hosted support — required, not optional, given the MIT-licensed self-host use case), opt-in "always open PDFs directly in Stirling" toggle (the auto-redirect behavior explicitly kept opt-in per design principle §2.2)
14. Store-listing / first-run permissions explanation, since this extension reads tab URLs and injects scripts — important for both Chrome Web Store review and user trust as an unofficial extension
15. Optional keyboard shortcut (`chrome.commands`)

### Phase 5 — Hardening
16. Manual QA checklist to catch upstream Stirling frontend drift (no owned backend to unit-test against; periodic manual re-verification of §4's key names/routes against the live app)
17. Visible (non-silent) user feedback when the bypass sequence times out or fails, instead of just falling through quietly

---

## 6. Open risks / decisions still needed

1. **Maintenance risk against Stirling frontend changes.** Everything in §4 is derived from reading source, not a stable contract. Revisit this doc whenever Stirling ships a frontend update, before assuming the extension still works.
2. **Chrome Web Store review posture.** An extension that reads tab URLs and can auto-forward PDF content to a third-party site (even opt-in) will draw scrutiny — plan the permissions story and listing copy early, not as an afterthought.
3. **Self-host domain handling.** Decide early whether v1 ships hardcoded to `stirling.com` with self-host support deferred to Phase 4, or whether the options page needs to exist from Phase 1 — affects how much of the URL-building logic needs to be parameterized from day one (cheap to do now, costlier to retrofit).
4. **Auto-redirect default.** Confirmed decision from spec discussion: default OFF, opt-in only, for privacy/trust reasons (see design principle §2.2). Record here so it isn't re-litigated mid-implementation.
5. **File size limits on the injection bridge.** Base64-encoding bytes across `chrome.scripting.executeScript` args is fine for typical PDFs but will degrade for very large scans — not a blocker for v1, but worth a documented ceiling once Phase 2/3 are built.
