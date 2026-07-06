# Career Pathway Pro — Admin Portal

A hi-fi, interactive implementation of **Admin Portal Wireframes.dc.html** (the UCLWDB / Putnam
County staff command center), built on the Career Pathway Pro design system.

The source `.dc.html` was a low-fidelity structural wireframe. This is the styled, clickable
build of every screen in it — real color palette, Sora/Inter type, Lucide icons, sample data,
and working interactions (routing, RBAC, modals, drawers, live validation, animated states).

## Share with your team (single file → GitHub Pages)

`admin-portal/dist/index.html` is a **single self-contained file** — all CSS and JS inlined —
so there are no assets to wire up. To host it for your team:

1. Create a new GitHub repo (e.g. `cpp-admin-prototype`). Make it **public** — GitHub Pages on a
   private repo needs a paid plan, and this prototype only has sample data.
2. Upload `dist/index.html` to the repo root — **Add file → Upload files**, drag it in, Commit.
   (Keep the name `index.html` so the Pages URL is clean.)
3. **Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save.**
4. Wait ~1 minute. Your shareable link is `https://<your-username>.github.io/<repo>/`.

Your team just needs a browser and internet (the file pulls Google Fonts + Lucide icons from a
CDN). Nothing is saved server-side — it's an in-memory prototype, so each visitor starts fresh
and their clicks never affect anyone else.

To regenerate this file after editing the source, run: `python3 admin-portal/build-standalone.py`

## Run it

No build step, no dependencies to install. Either:

```bash
# Option A — the bundled static server
python3 admin-portal/serve.py         # → http://127.0.0.1:4599

# Option B — just open the file
open admin-portal/index.html
```

Lucide icons and the Sora/Inter webfonts load from CDN, so an internet connection gives the
full look; offline, the layout and behavior still work (icons/fonts fall back).

## What's implemented (maps 1:1 to the wireframe)

| Wireframe | Screen | Notable interactions |
|-----------|--------|----------------------|
| 1a–1d | Staff auth & access flow | Sign in → portal; "Have an invite?" runs invite → password (live strength meter) → MFA (QR + OTP) |
| 1e | Dashboard — metrics-forward | KPI tiles with progress bars, actionable queue, gaps chart |
| 1f | Dashboard — triage-forward | Metrics/Triage toggle switches layout live |
| 1g | Participant Directory | Search + status-chip filters, clickable rows |
| 1h | Participant profile | Demographics, career track, privacy support box, **ROI node turns red & blocks export when unsigned** |
| 1i | Referral Handling Queue | Row select opens inline routing panel + notes |
| 1j | Consent validation modal | Export stays disabled until **both** checks pass; on approve, referral flips to Completed + barrier-data-wiped toast |
| 1k | Training Program Catalog | Row → editor panel (edit), New program (create), Deactivate, URL/required-field validation |
| 1l | AJC Locations & Services | Add tag, toggle Live/Offline, add location |
| 1m | O*NET Taxonomy Sync | "Run manual sync" animates the progress bar, bumps the version, and stamps a fresh timestamp |
| 1n | Compliance & Reporting Hub | Output checkboxes, format select, export → "generating…" → "ready · N datasets" |
| 1o | User Management | Invite modal (email validation) adds a pending row; Resend / Revoke; bulk actions |

**RBAC:** the top-bar role switcher (Super Admin / Program Admin / Case Manager / Reporting
Analyst) is a demo control. Changing it re-gates the sidebar (unavailable modules dim) and lands
the role on its default screen — Analyst → Reporting, Program Admin → Programs, etc.

**Account menu:** clicking the identity at the bottom-left of the sidebar opens the account
dropdown — grounded in the spec's Staff Authentication & Access Flow:
- **Account details** — name, email, role, workspace, footprint, password-expiry
- **Change password** — enforces the documented pattern (12+ chars · 1 upper · 1 number · 1 special) with a live strength meter; passwords expire every 90 days
- **Two-factor & recovery codes** — Google Authenticator status + backup recovery codes (regenerate / download); required for Super Admin & Program Admin, optional for Case Managers per V1
- **Log out** — tears down the session and returns to the sign-in screen

## Structure

```
admin-portal/
├── index.html            # entry point — links tokens.css, app.css, data.js, app.js
├── serve.py              # tiny static server (sandbox-safe)
└── assets/
    ├── tokens.css        # CPP design-system tokens (colors, type, spacing, radii, shadows)
    ├── app.css           # hi-fi component + layout styles built on the tokens
    ├── data.js           # sample UCLWDB data (participants, referrals, programs, users, KPIs)
    └── app.js            # no-build SPA: state, hash-free router, all 15 views, event handling
```

## Design-system fidelity

Colors, type scale, spacing, radii, and shadows are ported verbatim from the CPP design system
(`career-pathway-pro-design-system-94b9f8`). Conventions honored: **one red primary action per
view**, blue for identity/active-nav, pill buttons/badges, 16px rounded cards with soft cool
shadows, uppercase slate eyebrow labels, Sora display + Inter body, Lucide (stroke-2) icons.

## Notes / next steps

- Data is in-memory (edits reset on reload) — this is a prototype, not wired to a backend.
- Natural follow-ons the wireframe itself suggests: a mobile version of the referral queue,
  empty/error states for the directory, and the Case Manager's restricted sidebar (already
  demoable via the role switcher). 
