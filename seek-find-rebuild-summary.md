# Seek & Find Financial: Website Rebuild Summary

**Client:** Seek & Find Financial (seekandfindfinancial.com), a Registered Investment Adviser in Valparaiso, Indiana. TIF client.
**Platform:** Webflow (live site and the planned rebuild).
**Session dates:** Oct 28, 2026 (work), Nov 4, 2026 (this summary).
**Deliverable so far:** `seek-find-site.zip`, a 10-page static HTML mockup (shared CSS/JS) for the Webflow rebuild.

---

## 1. Audit of the live site (key findings)

**Fix first**
- The top announcement bar (every page) and the homepage service cards link to the staging domain `seek-find.webflow.io`.
- The homepage meta, OG and Twitter descriptions start with the literal text "Meta Description:".
- The canonical URL on Contact uses no www while other pages use www.
- What We Do has two H1s.

**Content**
- Two homepage service cards share identical description copy.
- Possible contradiction: the homepage says "not contractors" but targets "the trades" and "blue-collar leaders".
- Typos: "$400 K+", a double space in the tech section, and "as  Seek & Find Financial solicitation" in the disclaimer (missing "a").
- The homepage "Our Approach" pillars have headings but no body text.
- The copyright reads "© 2025" with no company name.

**Technical**
- Some images load from other Webflow project IDs, so they could break if those projects are removed.
- The OG image is named `blog.png`, and inner pages have no og:image.
- Alt text is generic ("Page Banner All", "Menu Icon").
- The GoHighLevel form is served from `link.theideafarm.net`.

**Found later, raise with the client**
1. Privacy Policy section 2 ("How We Use Your Information") contains the Why Us client questions instead of data-use text. The correct text has to come from the client or their compliance contact.
2. Both legal pages list `dan@sffinancial.net`, which differs from the site domain. Confirm it's the public address (it's also used on the mockup's Contact page).
3. Blog post links are cut into the middle of words, for example an IRS link on "irs" inside "first" and a DOL link on "employee". It looks automated, so other posts likely have it too.
4. The newest market update is April 2025.
5. The blog has 100 posts, all on one page, with no categories, filters or pagination.

**Compliance:** as an RIA, claims such as "we always put your interests first", the crypto mentions, and any new copy should go through their compliance review (SEC Marketing Rule).

---

## 2. Design system (kept close to the live site)

| Token | Value | Note |
|---|---|---|
| Sage (accent) | `#889973` | from the live CSS |
| Sage light | `#94AE73` | live H1 accent |
| Button green | `#687656` | darkened for 4.5:1 contrast with white text (live `#889973` is about 3:1) |
| Ink | `#1F211C` | |
| Cream | `#F7F6F1` | |
| Mist | `#EFF2F6` | from the live site |

- **Fonts in the mockup:**
  - Fraunces stands in for Tabacbigglam (display).
  - Great Vibes stands in for Goodvibrations Script (accent words).
  - Body text is Inter, same as the live site.
  - Use the licensed fonts in Webflow if TIF has them.
- **Section labels:** small uppercase green text. The decorative line in front of them was removed at the user's request.

---

## 3. Decisions made in this session

- **Hero:** two versions, with a mockup-only "Hero: Video / Carousel" switch at the bottom left. It opens on Video.
  - The switch was removed, then **restored at the user's request**. Delete it before the Webflow build.
  - `#carousel-hero` in the URL opens the carousel version directly.
- **Video hero:** sample footage from Pexels ("People Shaking Hands in a Meeting", Kampus Production, free license, 7s, 720p, 2.2 MB).
  - It has a dark overlay, a pause button (WCAG), a poster image, and no autoplay for reduced-motion users.
  - Replace it with client footage, 15 to 30s. Avoid retiree imagery, since the client doesn't target retirees.
- **Carousel hero:** split layout with the headline on the left and 4 crossfading slides on the right. Each slide has a caption card and a labeled progress bar, and it pauses on hover or focus.
  - It sits beside the headline rather than full-bleed because most existing images are only 900px wide.
- **CTA band:** a muted grayscale photo (the "Our Approach" banner at 35% opacity) under a cream gradient wash.
- **Team:** a Root Financial-style carousel on the homepage plus a new Team page.
  - The six headshots came from the user's folder `Downloads/Headshots-selected/Edited-Team-Headshots`: Daniel Delaney, Evan Devine, Hayden Kaminski, Holly Rodgers, Michael Halloran and Zach Lloyd.
  - They were resized from about 2.3 MB PNGs (1122x1402) to 640x800 WebP files of 30 to 53 KB each.
  - A "Taking new clients" badge was left out because its status is unknown.
- **Removed at the user's request:**
  - The "Mockup only" note on the Contact form.
  - The section-label lines across the whole site.

---

## 4. Site structure (`seek-find-site/`)

```
index.html            Home (video/carousel hero, services, approach, process, tech, who, team carousel, CTA)
what-we-do.html       Service detail blocks (#wealth, #tax), why clients choose us, who we work best with
why-us.html           2018 story + Matthew 7:7, client questions, fiduciary standard, founder, built for owners
team.html             NEW: founder feature, 6-person grid, bio pop-ups (native <dialog>)
resources.html        Two market updates + three popular guides
blog.html             Featured post, 5 topic filters, 100 real titles, 9 per page + Load more
blog-post.html        Article template (real post: "Why Business Owners Need Personal Wealth Outside the Company")
contact.html          Phone/email/location cards, 3 steps, placeholder form (does not submit)
terms-of-service.html SMS program terms (verbatim from the live site)
privacy-policy.html   Verbatim from the live site; section 2 flagged
assets/styles.css     Shared styles
assets/main.js        Menu, reveals, hero carousel, video controls, hero switcher, team arrows, blog filter, bio dialog
assets/img/team/*.webp
```

**QA passed on all 10 pages:**
- No broken internal links.
- No horizontal overflow at 1366px or 390px.
- One H1 per page.
- No script errors.
- The blog filter, Load more, the team bio dialog (including Esc to close) and the hero switcher all work.

---

## 5. Placeholders to fill

- Job titles and bios for everyone except Daniel Delaney (shown in yellow on the Team page).
- The blog article author byline.
- The real GoHighLevel form embed on Contact.
- Blog categories are my keyword-based proposal (Retirement Plans, Exit Planning, Tax Strategy, Business Finance, Wealth Management). The client should approve them.
- New copy I wrote that isn't on the live site, for compliance review:
  - the "How it works" 3 steps
  - the pillar body text
  - the Who card headings
  - the "2 core services" badge
  - the Team page intro text

---

## 6. Webflow build notes

- **CMS collections:**
  - Team Members: name, title, credentials, photo, bio, and a "taking clients" toggle.
  - Blog Posts, with a category field.
  - Market Updates.
- **Components:**
  - The header, with its announcement bar.
  - The footer, with the disclaimer accordion.
  - The inner-page hero, with the background image as a property.
  - The CTA band.
- **Video hero:** use the native Background Video element (MP4 under 30 MB). Put the overlay on a div inside it. Restyle the built-in pause button.
- **Carousel hero:** use the native Slider.
  - Settings: Fade, about 1000ms, autoplay with a 6000ms delay, infinite, arrows hidden.
  - The slow zoom on each photo needs a small CSS embed.
  - Labeled progress bars need custom footer script. Plain dots don't need any code.
- **Team carousel:** a horizontal flex Collection List with overflow scroll.
  - Scroll-snap needs two lines of embedded CSS.
  - The arrows and counter need the short script from `main.js`.
  - Without the script it still works by swiping and trackpad scrolling, just with no arrows.
- **Blog filter:** a small script or Finsweet CMS Filter attributes.
- **Bio pop-ups:** a Webflow interaction with a modal.
- **Before launch:**
  - Remove the hero switcher. If going with video, also remove the unused carousel code.
  - Use the WebP headshots, not the original PNGs.
  - Fix the staging links, the meta description and the canonical URL.

---

## 7. Open items / next steps

1. Get the client's choice between the video and carousel hero.
2. Collect the team titles, credentials and bios, plus the corrected Privacy Policy section 2.
3. Confirm the public email address and approve the blog categories.
4. Optional: save the WebP headshots to the user's computer for upload.
5. Start the Webflow build: CMS collections first, then components, then the pages.

---

## 8. Exit planning update (Nov 4, 2026)

Applied from "Seek & Find - Website Copy Update (Exit Planning) - DRAFT 2026-11-04".

- **New page `exit-planning.html`:** hero, who it's for, triggers + questions, three legs, three gaps, Discover/Prepare/Decide (#process), what buyers pay for, common mistakes, why us, even if you never sell, house pull quote, CTA, page disclosure.
- **Nav and footer (all 11 pages):** "Exit Planning" added between What We Do and Why Us. Nav gap tightened at 1021-1180px so it stays on one line.
- **Home:** 5th carousel slide + "Exit" tab, stat badge now 3, "Three disciplines" with card 03, step 2 copy, 5th "Who" card. Team carousel: Daniel = Founder, other titles flagged.
- **What We Do:** new title/meta, hero and intro copy for three services, third jump button, section 03 (#exit).
- **Why Us:** CEPA paragraph in the founder bio, new "Straight talk" section, "Exit planning" in the services list.
- **Verify markers:** every [VERIFY] item from the copy doc shows as a yellow "Verify:" note in place. No statistics were added.
- **Fix:** Contact form fields overflowed at about 1100px wide (pre-existing). Fixed.
- **House analogy:** shown as an unattributed pull quote, since the wording is edited from Dan's memo.
