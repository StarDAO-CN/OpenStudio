# Open Studio website (openstudio.nz)

Single-file static site: `index.html` (HTML, CSS and JS inline, no build step). Deployed with GitHub Pages; `CNAME` holds `openstudio.nz`.

## Project rules
- Style: dark, minimal DeepSeek-style look. White text, transparent glass buttons, Inter font. Header has only the wordmark "Open Studio NZ" (no logo mark beside it, changed 16 Dec; NZ in light blue) plus Home, Book a Session, Gallery (Pricing moved to the footer links on 17 Dec; it is still the `#pricing` tab). Logo files: `assets/logo.svg` (lockup, outlined text), `assets/logo-mark.svg`, PNG icons and `og-image.png` in the repo root. No browser-tab favicon (removed on request 16 Dec). Page background is a looping, muted wallpaper video (`media/bg.mp4`, 1280 wide, ~1 MB, no audio, plus `media/bg-poster.jpg`) in a fixed `.bg-video` layer under a 78% dark overlay; it stays paused on the poster for reduced-motion users. Keep the overlay dark enough for 4.5:1 text contrast.
- Book a Session is two steps: 1 About You (`#profile`, formerly Comfort Profile; includes the 5-course picker, same for all age groups), 2 Plan a Session (`#booking`) with price tickets. Plain-Language Guide (`#easyread`) is a footer link only.
- Prices are fixed and exclude GST: Small Group Class $28/hr (was Pod); Full 4-Part Course $99 (new, 16 Dec); 8-week term pack $224 (greyed out, coming soon); Half-Day Block $85 (3 hrs); 1-on-1 Flexi $55/hr or $99 (2 hrs); Complex Support $69/hr or $129 (2 hrs). If a price changes, update the Pricing tab, the ticket and dropdown options, the FAQ, the JSON-LD and the Plain-Language Guide in one pass.
- Summer holiday sprint (21 Dec 2026 to 26 Jan 2027, set by `SPRINT_START`/`SPRINT_END` in `index.html`): 5 tutor-led courses x 4 weekly parts (AI Movie Makers, Game Makers, Comic & Character Lab, Worldbuilding & Story Quest, Sound & Soundtrack Studio), booked one part at a time at $28. Greyed out as "Coming soon": Half-Day Block, 1-on-1 Flexi, 1-on-1 Complex Support, Gaming Buddies group. The 8-week term pack ($224) is greyed out too. A full 4-part course is $99 (needs a one-off price and link in Stripe).
- Tone and delivery: casual wording. Classes are tutor-led small groups for now (say "tutor", not "mentor"). 1-on-1 prices stay listed.
- Payments: Stripe Payment Links (no keys, no server). URLs live in `PAY_LINKS` in `index.html` (live and test sets); `?demo=1` switches to test links. Only Group Class, Term and Half-Day have links; 1-on-1 is invoiced by hand. Never commit secret keys.
- Contact: book@openstudio.nz. Domain: openstudio.nz (no www).
- Business is a sole trader: never write "Ltd". Do not claim that Individualised Funding hosts (Manawanui, Your Way | Kia Roha) work with or approve Open Studio.
- Do NOT claim: Police-vetting, compliant tax invoices, Carer Support or any subsidy alignment.
- Exactly one `<h1>` (the hero headline). Keep accessibility: keyboard-usable controls, visible focus, contrast of at least 4.5:1, reduced-motion support.
- Keep this repo public-site-only: never commit client, family or tutor data, or the hub spreadsheet.

## Open items
- Gallery page (`#gallery`, header tab): 6 original sample comic characters (`assets/gallery/*.svg`, listed in `SAMPLE_ART`), labelled "Sample character · Open Studio". They are not student work. Replace them with real, consented student work (first name and city only for under-18s) when available.
- Gallery: the `GALLERY` list in `index.html` drives the home carousel. The 6 placeholder tiles are filtered out (hidden 17 Dec), so the whole gallery card is hidden until a real image or video is added. Replace a tile with `{type:'image'|'video', src:'media/…', alt, title, by, place}` once there is real work and written consent (first name and city only for under-18s). Video: MP4, muted, about 15s, with a poster.
- Privacy, safeguarding and cancellation pages are not written yet; the footer no longer mentions them (removed 17 Dec) but they are still needed before taking bookings from new families.
- Main intro-chat buttons use mailto links; swap to the Google Calendar booking page link once it exists.
