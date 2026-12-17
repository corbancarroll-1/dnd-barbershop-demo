# D and D Barbershop & Salon: demo site

Demo website concept for **D and D Barbershop & Salon**, 180 Town Center Blvd Unit 100, Jarrell, TX 76537 · (512) 545-2889 · 4.3★ (38).

Plain HTML, CSS and JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.

## Built in
- **Motion:** staggered scroll reveals and count-up numbers, all off under `prefers-reduced-motion`.
- **Accessibility:** semantic landmarks, skip link, keyboard menu (Escape closes), labelled forms with inline errors, AA contrast. axe-core scan: 0 violations.
- **Security:** strict Content-Security-Policy (no inline script/style, no third-party hosts), self-hosted fonts, headers in `_headers` (Netlify/Cloudflare) and `vercel.json`. Forms have a honeypot and client-side checks and send nothing (demo). Wire to a real endpoint and validate on the server before launch.

## Pain points it answers
- Google is confusing (other stylists listed at the same address, ownership changed): a **crew** section naming Jackie, Jay, Eddy, Cynthia and Damian so people can ask by name.
- No prices or service list online; the only list is painted on the window: a full **chair menu**.
- Kid-friendly cuts are the top review theme: 'Fresh cuts for the whole family.'
- Hours conflict: Google says 7 days (Sun 10–3:30), the door sign says Mon–Sat 9–5, Sunday closed. Flagged on the page.

## Look
Anybody (variable width, ultra-condensed to extended) + Karla. Black, barber red and gold, spinning barber-pole status, pausable service marquee.

## To confirm (marked * on the site)
- Correct hours (Google vs door sign).
- Prices.
- Barber bios (written from reviews).
- Whether all 5 still work there.
