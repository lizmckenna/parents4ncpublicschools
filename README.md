# parents4ncpublicschools — skeleton template

A skeleton website for a state-level "Parents for [State] Public Schools" organizing campaign, forked from [Parents for Missouri Public Schools](https://parents4mopublicschools.org) for Down Home NC and any other state group that wants to clone the structure.

Built for **Down Home NC**. If you're an organizing group in another state, this template is yours to use too.

## What's in here

Static HTML/CSS/JS deployed on GitHub Pages. No CMS, no build step, no server (the forms are unwired — see "Wiring forms" below). Just files you edit and push.

- `index.html` — homepage with hero, message, signup form, launches banner, upcoming events, toolkit
- `ballot-language/` — the official ballot language page (replace with your state's text)
- `by-district/` — interactive per-district funding lookup (reads `data/districts.json`)
- `flyer/` — district-tailored printable half-letter flyer with QR code
- `launches/` — list of regional launches with RSVP cards
- `trainings/` — calendar of trainings (Amplifier, House Meeting, Know Your Neighbor, etc.)
- `amendment5/` — sign-up form for general commitments
- `house-meeting/` — house-meeting commitment form
- `remind-me/` — short form to opt into vote reminders
- `rsvp/` — generic RSVP page
- `parent-leaders/` — gallery of parent leaders with bios (placeholders shipped)
- `organize-nc-2026-CHANGE-ME/` — **internal** unlisted toolkit for trained organizers. Rename this folder to a slug only your team knows.
- `data/districts.json` — per-district revenue and budget-cut data (placeholder samples shipped)
- `brand/` — logo placeholder; replace with your own

## Customization checklist

In rough order:

### 1. Find/replace your state and ballot

- [ ] Find all `North Carolina` and `NC` → your state name and abbreviation
- [ ] Find all `Amendment X` → your actual amendment number
- [ ] Find all `[ELECTION DATE]` → your election date
- [ ] Find all `[REGISTRATION DEADLINE]` → your voter registration deadline
- [ ] Find all `[TREASURER NAME]` → your campaign treasurer
- [ ] Replace ballot text at `ballot-language/index.html` with the verbatim text from your Secretary of State's certification letter

### 2. Swap brand assets

- [ ] Replace `brand/pfmps.png`, `brand/logo-circle-256.png`, etc. with your logo. Keep the same filenames so the HTML doesn't break.
- [ ] (Optional) Change the brand palette in the `:root { --paper, --ink, --rose, --sun, --teal, --plum, --tangerine }` CSS variables at the top of each file. Keep variable names; just change hex values.

### 3. Drop in district data

The by-district lookup and the district-tailored flyer both read `data/districts.json`. See `data/README.md` for the exact schema. Three sample districts ship in the file as examples. You'll want:

- Per-student revenue breakdown (federal/local/state) — [NCES Education Finance Peer Tool](https://nces.ed.gov/edfin/search/search_intro.asp) has this for every public school district in the country.
- Estimated budget cut from the amendment — your state-level budget research org (e.g., Missouri uses [Missouri Budget Project's analysis](https://mobudget.org/)).

Once `districts.json` has your state's districts, the autocomplete in the homepage signup form and the by-district lookup will work. (For now, the homepage autocomplete uses a tiny hardcoded sample list in `index.html` — search for `NC_DISTRICTS`.)

### 4. Replace placeholder parent leaders

Edit `parent-leaders/index.html` — there's a `LEADERS` JS array near the bottom with 11 placeholders (Sample Leader A–K) and lorem ipsum bios. Replace `name`, `school`, and `bio` with your real folks. Drop photos into `parent-leaders/photos/<slug>.jpg` (square, ~600x600 JPEG, same filenames as the slugs in the array).

### 5. Wire up forms (currently unwired)

The signup, commitment, and RSVP forms on this site previously POSTed to a Cloudflare Worker → Airtable backend (Groundwork pilot). That's been stripped. You have two easy paths:

- **EveryAction / Mobilize embed:** drop their iframe/form snippet into the form mount points and delete the existing `<form>` HTML.
- **Netlify Forms / Google Forms / etc.:** swap the form `action` attribute to the endpoint of your choice. The JS that handles submit in each page expects a JSON POST and a `{ok: true}` JSON response.

Search for `YOUR-FORM-ENDPOINT.example.com` in the codebase to find the call sites.

### 6. Replace external links

- [ ] ActBlue donate link (`YOUR-ACTBLUE-PAGE`)
- [ ] Ballot certification PDF (`YOUR-STATE-SOS-BALLOT-LANGUAGE.example.com`)
- [ ] State budget analysis link (`YOUR-NC-BUDGET-ANALYSIS.example.com`)
- [ ] Newsletter / Buttondown link (if you set one up)

### 7. Internal organizer toolkit

The `organize-nc-2026-CHANGE-ME/` directory is the unlisted (noindexed) internal section for trained organizers. The toolkit cards currently link to **Missouri team's Google Docs** as placeholders — there's a yellow note on the page telling visitors to replace each one with your own NC toolkit. Also rename the folder slug from `organize-nc-2026-CHANGE-ME` to something only your team knows (the security is "by obscurity" — don't post the URL publicly).

### 8. Set up GitHub Pages

- In GitHub: Settings → Pages → Source = `main` branch, root.
- Custom domain: add a `CNAME` file at the repo root with your domain (e.g., `parents4ncpublicschools.org`), then point your DNS A records at `185.199.108.153`–`.111.153` and a CNAME for `www` at `<your-org>.github.io`.

### 9. Trainings page

Edit `trainings/index.html` and replace the sample `EVENTS` array with your real training calendar. Each entry needs `id`, `type`, `title`, `date`, `time`, `duration`, `location`.

### 10. Things you can probably delete

- `assets/NOon5-1pager.pdf` — Missouri's one-pager. Make your own.
- `previews/` — old email mockups, not used by the live site.
- `house-meeting/` — only if you don't run host-house-meeting commitments.
- `confirmation-email.md` — internal note about the Buttondown email setup.

## Want help?

This template is just the surface layer. The Missouri version also has a Cloudflare Worker + Airtable backend (Groundwork) that handles signups, routes prospects into organizer call queues, tracks the leader ladder, and powers the amplifier-conversation logger. That's a much bigger system; if you want to talk about cloning that side too, reach out.

— Liz McKenna ([elizabethmck@gmail.com](mailto:elizabethmck@gmail.com))
