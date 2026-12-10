# Sparsh K. Enterprises - studio website

Static site (8 pages) modelled on the reference site (soundchapelstudio.com), built with plain HTML, CSS and JavaScript. No build step: open `index.html` in a browser.

## Files

- `index.html` - page structure and copy
- `css/style.css` - all styles (colour tokens at the top under `:root`)
- `js/main.js` - mobile menu, hero waveform, stat counters, highlights slider
- `assets/images/` - put the client's photos, posters and logos here

## Content sources

- Copy, project lists, founder details and phone number come from `Sparsh K Enterprise Portfolio.pdf` (in this folder).
- Client row (Netflix, Amazon Prime, Doordarshan, YouTube, Zee, BOL) was supplied by the client; the "Also ..." line lists the other platforms named in the portfolio.
- Showreel: https://vimeo.com/157687614 (embedded on About and Work).
- Brand spelling follows the logo file ("Sparsh K. Enterprises"); the portfolio PDF writes "Sparsh K Enterprise".

## Still to fill in

1. **Email address and street address** - `hello@example.com` and "Studio address line 1, Andheri West, Mumbai" in every footer and on the contact page.
2. **Social links** - the `href="#"` values for Facebook, YouTube and LinkedIn (Instagram is live).
3. **Poster images** - "Known for" on the home page has one real poster (Motu Patlu); the other three use typographic placeholders (`.art-text`). Drop a 3:4 image into `assets/images/` and set it as the `background-image` to replace one.
4. **Client logos** - `assets/images/logos/` holds logo files fetched from Wikimedia Commons (official marks as published there). ALT Balaji and WoW Kidz are still text. Confirm with the client that they have permission to show each partner's logo, and swap any file for one the client supplies.
5. **Form endpoint** - see Forms below.
6. **Map** - the contact page map points at Andheri West; update the query once the address is known.

## Sections (same order as the reference)

Header, hero with photo strip, Known for, About intro, Stats, Why choose us, Services, Trusted by clients, Our studios (Studio 1 and 2), Gear, Highlights slider (replaces the reference site's testimonials, since no client reviews were supplied), Contact CTA, Footer.

## Pages

- `index.html` - Home
- `about.html` - About (story, values, team, clients, stats)
- `services.html` - Services (index of 6, nine detail sections, how we work)
- `work.html` - Our work: showreel, client row, project list by platform from the portfolio PDF
- `gallery.html` - Gallery with category filters and lightbox
- `contact.html` - Contact form, details, map, FAQ
- `studio-1.html`, `studio-2.html` - Studio pages with specs, gear, photos and booking form

Inner pages load `css/pages.css` and `js/pages.js` in addition to the shared files. The header and footer are repeated in every file, so a nav change must be made in all eight pages.

## Forms

The contact and booking forms post to the URL in their `action` attribute. Replace `https://FORM_ENDPOINT_NOT_SET` with a Formspree or Web3Forms endpoint (one line per form) and submissions will be emailed. Until then the page shows a "not connected" notice instead of sending.
# studio
