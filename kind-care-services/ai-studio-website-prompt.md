# Kind Care Services: AI Studio website rebuild prompt

Copy everything below the line into Google AI Studio (Build mode).

---

## ROLE
You are a senior web designer, front-end engineer, local-SEO specialist and SMS-compliance (A2P 10DLC / TCPA) reviewer. Build a complete, production-ready marketing website for **Kind Care Services LLC**, a home care, skilled nursing, pediatric nursing (GAPP) and lab services company based in Columbus, Georgia. The site replaces https://kindcareservices.org and must look premium, feel warm and trustworthy, be very easy for seniors and stressed family members to use, rank in local search and AI answers, and pass carrier review for A2P 10DLC SMS campaign registration on the first try.

## TECH STACK & OUTPUT
- React + TypeScript + Vite + Tailwind CSS, React Router with clean, lowercase, hyphenated URLs (no hash routing).
- Each route sets its own `<title>`, meta description, canonical URL, Open Graph and Twitter tags, and its own JSON-LD (use react-helmet-async or an equivalent head manager).
- Every page's full text content must be in the rendered markup on load (no content hidden behind tabs, carousels or "read more" that requires a click to exist in the DOM). Structure the app so it can be prerendered to static HTML for hosting.
- Put `robots.txt`, `sitemap.xml` (every route), `llms.txt` (plain-language summary of the business, services, service area and contact info for AI search engines), `site.webmanifest` and favicons in `/public`.
- Keep all business facts (name, address, phones, hours, services, counties, payment types, links) in one `src/data/business.ts` file so they can be edited in one place and stay consistent everywhere (NAP consistency).
- No lorem ipsum anywhere. No broken links. No console errors.

## BUSINESS FACTS (use exactly; do not invent anything else)
- Legal name: **Kind Care Services LLC** (use this exact name in the footer, forms, SMS disclosures, Privacy Policy and Terms).
- Tagline: "We Care Because It Matters"
- Address: 233 12th St, Columbus, GA 31901
- Office phone: (706) 466-8372 (click-to-call `tel:+17064668372`)
- Fax: (706) 400-4411
- Email: Info@kindcareservices.org
- Office hours: Monday–Friday 9:00 AM–5:00 PM; Saturday & Sunday closed.
- Lab hours: Monday–Friday 9:00 AM–5:00 PM; Saturday & Sunday by appointment only.
- Lab booking link (opens in new tab): https://calendar.app.google/NPjiMo3ywNmPGwBY9
- Instagram: https://www.instagram.com/kindcareservices_/
- Mission: "To enhance the quality of life for those we serve through compassionate and highly skilled caregivers. We aim to provide peace of mind to families and loved ones while giving a trustworthy response to their needs."
- Vision: "To become the preferred home care provider in the communities we serve. We commit to improving the lives of all people in our care through exceptional services and a spirit of dignity and respect."
- About: Kind Care Services provides personal support and skilled nursing services throughout Georgia and Alabama. Highly trained health professionals let clients receive a high level of care in the comfort of their homes, maintain independence, and live with the maximum quality of life.

### Services
1. **Personal Care**: bathing, dressing, grooming, bathroom assistance, mobility, transferring, cooking, medication reminders.
2. **Companion / Sitter Care**: light housekeeping, running errands, meal planning, socialization, transportation, doctor visits, reminders.
3. **Skilled Nursing (RN & LPN)**: medication management, catheter care, wound care, IV infusions, post-surgical care. "Registered Nurses and Licensed Practical Nurses provide skilled, professional care in the comfort of your home."
4. **GAPP – Georgia Pediatric Program (pediatric in-home nursing)**: feeding tubes, medication administration, IV therapies, gastrointestinal disorders, wound care, meals, bathing, housekeeping.
5. **Lab Services**: gender reveal testing, DOT / non-DOT testing, DNA testing, fingerprinting, drug screening, blood work, breath & alcohol testing.

### Payment types accepted
Veterans Affairs (VA), Medicaid, Workers' Compensation, Long-Term Care Insurance, Medicare Advantage, GAPP, Private Pay.

### Service area
- **Georgia counties:** Muscogee, Harris, Upson, Meriwether, Dooly, Sumter, Crawford, Taylor, Marion, Troup, Talbot, Fayette, Lamar, Monroe, Chattahoochee, Coweta, Heard, Crisp, Webster, Spalding.
- **Alabama counties:** Lee, Russell, Macon, Chambers, St. Clair, Montgomery, Barbour, Bullock, Tallapoosa, Blount, Jefferson, Elmore, Randolph, Shelby, Coosa.

### Content guardrails
- Do NOT invent testimonials, star ratings, review counts, client numbers, years in business, awards, license numbers, accreditations, staff names or prices. Where such content would help, insert a clearly marked placeholder in square brackets, e.g. `[Add 3 real Google reviews here, with first name + last initial]`, and list every placeholder in `PLACEHOLDERS.md`.
- No medical promises or outcome guarantees. Use plain, warm, reassuring language at about an 8th-grade reading level.
- Do not show stock photos as if they were the company's own staff or clients.

## SITE MAP (each its own route)
1. `/` Home
2. `/about` About Us (story, mission, vision, values: compassion, dignity, respect, reliability; `[Founder / leadership photo + bio]` placeholder)
3. `/services` Services overview hub (cards linking to each service page)
4. `/services/personal-care`
5. `/services/companion-care`
6. `/services/skilled-nursing`
7. `/services/gapp-pediatric-nursing`
8. `/lab-services` (hub with all 7 lab tests, lab hours, prominent "Book a Lab Appointment" button)
9. `/payment-options` Insurance & payment types, with a short "Not sure if you're covered? Call us" section
10. `/service-areas` hub with an accessible map (static image or lazy-loaded embed of the Columbus office) and both county lists
11. `/service-areas/georgia` and `/service-areas/alabama` (unique, substantive content for each state, county list, services available, local CTA; no thin copy-paste doorway pages)
12. `/careers` (why work here, roles: caregivers/CNAs/PCAs, RNs, LPNs, lab staff; application form; `[Open positions]` placeholder)
13. `/faq` (12–15 real questions families ask: how to start care, what's the difference between personal care and skilled nursing, what is GAPP, which payments are accepted, which counties are served, how fast care can start `[confirm]`, how caregivers are screened `[confirm]`, how lab appointments work, etc.)
14. `/contact`
15. `/privacy-policy`
16. `/terms-and-conditions` (must include the full SMS Terms section described below)
17. `/accessibility` Accessibility statement
18. `/notice-of-nondiscrimination` `[Company to supply final text; include standard Section 1557 nondiscrimination and language-assistance notice placeholder]`
19. Custom 404 page with phone number and links to main pages

Each service page includes: hero with real H1 ("Personal Care Services in Columbus, GA & East Alabama" pattern), who it's for, what's included (icon list), how it works (3 steps: Call or request a consultation → Free care assessment `[confirm free]` → Care begins), payment types accepted, service areas, 4–6 service-specific FAQs, related services, and a closing CTA.

## HOME PAGE LAYOUT (top to bottom)
1. **Utility bar:** phone (click-to-call), hours, "Lab Appointments" link.
2. **Sticky header:** logo left; nav: Services (dropdown), Lab Services, Payment Options, Service Areas, Careers, About, Contact; right-side primary button "Request Care" and secondary phone button. Mobile: hamburger menu plus a sticky bottom bar with "Call" and "Request Care".
3. **Hero:** H1 "Compassionate Home Care & Skilled Nursing in Columbus, GA and East Alabama"; subhead using the tagline; two CTAs (Request Care / Call (706) 466-8372); trust chips: "RN & LPN Nursing", "Medicaid, VA & Private Pay", "Serving 35 Counties in GA & AL". Large warm photo of a caregiver with an older adult at home.
4. **Service cards** (5 cards with photo, short description, "Learn more").
5. **Why families choose Kind Care** (4 benefit blocks: trained, compassionate caregivers; care in the comfort of home; personalized care plans; responsive local office). No invented stats.
6. **How it works** (3 steps).
7. **Payment types** strip with simple icons.
8. **Lab Services** feature band with booking button.
9. **Testimonials** section using placeholders only.
10. **Service area** preview (GA / AL columns, link to hub).
11. **Careers** teaser ("Join our caregiving team").
12. **FAQ preview** (5 questions, accordion with content present in the DOM).
13. **Final CTA band** + contact form.
14. **Footer:** logo, tagline, full NAP, hours, fax, quick links, service links, social link, and on every page: Privacy Policy · Terms & Conditions · Accessibility · Notice of Nondiscrimination. "© [current year] Kind Care Services LLC. All rights reserved."

## DESIGN SYSTEM (2027 standard: premium, calm, human)
- Palette (derive from the logo if one is uploaded; otherwise use): deep teal `#0F4C5C` (primary), soft sage `#E6F0EC`, warm cream `#FBF8F3` (backgrounds), warm coral `#E07A5F` (CTA accent, use sparingly), charcoal `#1F2933` (text). All text/background pairs must meet WCAG 2.2 AA contrast (4.5:1 body, 3:1 large text/UI).
- Typography: a friendly serif for headings (e.g. Fraunces or Source Serif) and a highly legible sans for body (e.g. Inter or Atkinson Hyperlegible). Body text 18px minimum, line-height 1.6, max line length ~70 characters. Self-host fonts or use `font-display: swap`.
- Generous whitespace, 8px spacing scale, 16–24px rounded corners, soft shadows, subtle section dividers, gentle fade/slide-in on scroll that respects `prefers-reduced-motion`.
- Buttons and tap targets at least 48×48px; visible focus rings; no tiny text links for key actions.
- Icons: a single consistent outline icon set (e.g. Lucide).
- Fully responsive and designed mobile-first (most family members will visit on a phone); test at 360px, 768px, 1280px and 1920px.
- Optional dark mode is NOT needed; prioritise clarity.

## PHOTOGRAPHY & IMAGE PLACEMENT
- Style: real, warm, natural light, diverse ages and ethnicities, authentic in-home settings in the American South; caregivers in scrubs or neat casual wear; genuine interaction (eye contact, hands, smiles). No cheesy over-posed stock, no clinical hospital settings except for nursing/lab pages.
- Required image slots: home hero; one per service card (5); each service page hero (5); about-page team/office; careers hero; lab services hero; service-area band; CTA band background (subtle).
- Reuse these existing photos from the current site where they fit (service detail tiles): 
  - https://kindcareservices.org/wp-content/uploads/2023/03/bathing-1024x683.jpg
  - https://kindcareservices.org/wp-content/uploads/2023/03/dressing.jpg
  - https://kindcareservices.org/wp-content/uploads/2023/03/Grooming-1024x683.jpg
  - https://kindcareservices.org/wp-content/uploads/2023/03/Mobility-1024x683.jpg
  - https://kindcareservices.org/wp-content/uploads/2023/03/Cooking.jpg
  - https://kindcareservices.org/wp-content/uploads/2023/03/Med-Reminders-1-1024x683.jpg
  - https://kindcareservices.org/wp-content/uploads/2023/03/Light-housekeeping-1024x683.jpg
  - https://kindcareservices.org/wp-content/uploads/2023/03/Socialization.jpg
  - https://kindcareservices.org/wp-content/uploads/2023/03/Transportation.jpg
  - https://kindcareservices.org/wp-content/uploads/2023/03/Doctor-visits-1024x683.jpg
  - https://kindcareservices.org/wp-content/uploads/2024/02/Blood-Work.jpg
  - https://kindcareservices.org/wp-content/uploads/2024/02/Fingerprinting.jpg
  - https://kindcareservices.org/wp-content/uploads/2024/02/dna.webp
  - https://kindcareservices.org/wp-content/uploads/2024/02/drug.webp
  - Logo: https://kindcareservices.org/wp-content/uploads/2023/03/cropped-Logo-1-e1678969856576-270x270.png
- For every other slot, do not hot-link random stock URLs that may break. Render an elegant on-brand placeholder (soft gradient + icon + small caption describing the shot) and keep each slot's file path, size and alt text in `src/data/images.ts` so real photos can be dropped in without touching layout.
- Also create `IMAGE_PROMPTS.md`: for every slot, list the file name, aspect ratio, target dimensions, alt text, and a detailed photorealistic image-generation prompt matching the style above.
- Technical: use `<picture>` with AVIF/WebP + JPEG fallback, explicit width/height (no layout shift), `loading="lazy"` and `decoding="async"` below the fold, `fetchpriority="high"` on the hero only, responsive `srcset`/`sizes`. Descriptive, keyword-natural alt text on every meaningful image (e.g. "Caregiver helping an older woman walk safely at home in Columbus, GA"); empty alt on decorative images.

## SEO REQUIREMENTS
- One H1 per page; logical H2/H3 hierarchy; semantic landmarks (`header`, `nav`, `main`, `footer`, `section`, `article`).
- Unique title (≤60 chars) and meta description (≤155 chars) per page, written for clicks, including service + "Columbus, GA" or the state where natural. Example home title: "Home Care & Skilled Nursing in Columbus, GA | Kind Care Services".
- Target keywords (use naturally, never stuffed): home care Columbus GA, in-home care Columbus GA, senior home care, personal care services, companion care, sitter services, skilled nursing at home, in-home nursing, GAPP provider Georgia, pediatric home nursing Georgia, Medicaid home care Georgia, VA home care, home care Phenix City AL, home care LaGrange GA, home care Auburn AL, drug testing Columbus GA, DNA testing Columbus GA, DOT drug test Columbus GA, fingerprinting Columbus GA.
- JSON-LD structured data:
  - Sitewide: `Organization` + `HomeHealthCareService` (LocalBusiness subtype) with name, url, logo, image, telephone, faxNumber, email, address, geo `[confirm lat/long]`, openingHoursSpecification, areaServed (each county as `AdministrativeArea`), sameAs (Instagram, `[Google Business Profile URL]`, `[Facebook URL]`), paymentAccepted.
  - Service pages: `Service` with provider, serviceType, areaServed.
  - Lab page: `MedicalBusiness`/`Service` entries for each test, plus the lab opening hours.
  - FAQ blocks: `FAQPage`.
  - Every non-home page: `BreadcrumbList` (and visible breadcrumbs).
  - Careers: `JobPosting` template objects only when real openings exist (leave a commented example).
- Internal linking: every service page links to related services, payment options, service areas and contact; footer links all key pages.
- Answer-first content for AI search (Google AI Overviews, ChatGPT, Gemini, Perplexity): start each section with a direct one- or two-sentence answer, then details; use clear question-style H2s on FAQ and service pages.
- E-E-A-T: show the real address, phone and hours on every page footer; "Last updated" dates on policy pages; `[Clinically reviewed by RN name, credentials]` placeholder on nursing and GAPP pages.
- Performance budget (Core Web Vitals "good"): LCP < 2.0s, INP < 200ms, CLS < 0.05 on mobile 4G. Minimal JS, no heavy sliders, lazy-load the map embed behind a click, preconnect only where needed, code-split routes.
- Analytics hook: a single place to add GA4 / Google Tag Manager, loaded only after consent from a simple, accessible cookie banner.

## ACCESSIBILITY (WCAG 2.2 AA, senior-friendly)
- Keyboard navigable everywhere, skip-to-content link, visible focus states, ARIA only where needed, labelled form fields with inline error messages announced to screen readers, no placeholder-only labels, no auto-playing media, text resizable to 200% without breaking layout, `lang="en"`.

## FORMS & A2P 10DLC / TCPA COMPLIANCE (critical: must pass carrier review)
### Contact / Request Care form (on `/contact`, home page bottom, and service pages)
Fields: Full name*, Email*, Phone*, "How can we help?" (select: Home care for a loved one / Skilled nursing / GAPP pediatric nursing / Lab services / Payment or insurance question / Other), Preferred contact method (Phone / Email / Text), Message (optional, 500 chars max).
- Under the message field show: "Please don't include medical details or health information in this form. We'll discuss care needs privately by phone."
- Then TWO separate, optional checkboxes, **unchecked by default, not required to submit the form**, each with its full disclosure text visible next to it (not hidden in a tooltip):
  1. **Customer care / transactional:** "By checking this box, I agree to receive customer care text messages from Kind Care Services LLC at the phone number provided, including responses to my inquiry, appointment and visit reminders, and scheduling updates. Message frequency varies. Message and data rates may apply. Reply HELP for help or STOP to opt out at any time. Consent is not a condition of purchase or service. View our [Privacy Policy] and [Terms & Conditions]."
  2. **Marketing (only include if the business registers a marketing campaign):** "By checking this box, I agree to receive marketing and promotional text messages from Kind Care Services LLC at the phone number provided, such as service updates and community news. Message frequency varies. Message and data rates may apply. Reply HELP for help or STOP to opt out at any time. Consent is not a condition of purchase or service. View our [Privacy Policy] and [Terms & Conditions]."
- [Privacy Policy] and [Terms & Conditions] are real links to `/privacy-policy` and `/terms-and-conditions` (open in a new tab).
- Submit button: "Send My Request". Directly below: "We respond during business hours, Monday–Friday 9 AM–5 PM. For emergencies, call 911."
- Store consent state, timestamp and the exact disclosure text version with each submission (include this in the submission payload/data model) so consent can be proven later.
- Success state: on-page confirmation with next steps and the phone number. Wire the form to a single `submitLead()` function with a clearly commented spot for the webhook/CRM endpoint `[CRM webhook URL]`. Add honeypot spam protection (no CAPTCHA that blocks seniors).

### Careers application form
Fields: name, email, phone, position (select), certifications (checkboxes: CNA, PCA, LPN, RN, Phlebotomy, Other), counties willing to work, availability, resume upload (PDF/DOC), message. Include its own separate, optional, unchecked SMS checkbox: "By checking this box, I agree to receive text messages from Kind Care Services LLC about my job application, interview scheduling and hiring updates. Message frequency varies. Message and data rates may apply. Reply HELP for help or STOP to opt out. Consent is not a condition of employment. View our [Privacy Policy] and [Terms & Conditions]."

### Privacy Policy page must include
- Who we are (legal name, address, phone, email), effective date and "Last updated" date.
- Information collected (contact info, form submissions, usage data, cookies) and how it's used.
- A dedicated **"SMS / Text Messaging"** section containing this exact language: "No mobile information will be shared with third parties or affiliates for marketing or promotional purposes. All the above categories exclude text messaging originator opt-in data and consent; this information will not be shared with any third parties." Also explain that phone numbers and consent are used only to send the messages the user agreed to, and how to opt out (reply STOP).
- Data security, data retention, cookies/analytics, children's privacy, users' rights (access, correction, deletion), contact for privacy requests.
- A note that health information shared during care is handled under the company's separate HIPAA Notice of Privacy Practices `[link to NPP supplied by Kind Care Services]`, and that the website forms are not intended for health information.

### Terms & Conditions page must include an "SMS Terms of Service" section with
- Program name: "Kind Care Services Text Messages".
- Program description: customer care messages (inquiry responses, appointment and visit reminders, scheduling updates), job applicant messages, and (only if registered) marketing messages.
- How to opt in (checking the box on our website forms or verbally/in writing with our office).
- Opt out: "Text STOP to cancel at any time. You'll receive one confirmation message and no further messages." Also honour CANCEL, END, QUIT, UNSUBSCRIBE, STOPALL, REVOKE, OPTOUT.
- Help: "Text HELP for help, or contact us at (706) 466-8372 or Info@kindcareservices.org."
- "Message frequency varies." "Message and data rates may apply."
- "Carriers are not liable for delayed or undelivered messages."
- Eligibility: users 18+ or with the account holder's permission.
- Link to the Privacy Policy.
- Plus standard website terms: use of site, no medical advice, limitation of liability, governing law (Georgia), contact info, "Last updated" date.

### General A2P readiness
- Business name, address, phone and email must be identical on every page, form, policy and footer (they must match the business's EIN/Brand registration).
- Privacy Policy and Terms links visible in the footer of every page and next to every form that collects a phone number.
- No pre-checked boxes, no consent bundled into another agreement, no "by submitting this form you agree to texts" language.
- No prohibited content (cannabis, loans, gambling, etc.).

## DELIVERABLES
1. The complete, working website with every page above fully written (real copy, not placeholders, except for the marked `[ ]` facts).
2. `src/data/business.ts` and `src/data/images.ts`.
3. `public/robots.txt`, `public/sitemap.xml`, `public/llms.txt`.
4. `PLACEHOLDERS.md`: every `[bracketed]` item the business must confirm or supply.
5. `IMAGE_PROMPTS.md`: shot list + generation prompts for every image slot.
6. `SEO_CHECKLIST.md`: titles/meta per page, target keyword per page, schema used per page, and post-launch steps (submit sitemap to Google Search Console and Bing Webmaster Tools, update Google Business Profile with the new URL, 301 redirects from old URLs: `/contact/` and `/contact-us/` → `/contact`, `/about-us/` → `/about`, `/services/` → `/services`, `/lab-services/` → `/lab-services`, `/privacy-policy/` → `/privacy-policy`).
7. `A2P_COMPLIANCE.md`: where each required element lives on the site (URLs), plus a suggested campaign description, opt-in flow description (with the URL of the form) and 3 sample messages per use case, each including the brand name and "Reply STOP to opt out".

Before finishing, self-audit against this prompt: check every page exists, every link works, every form has the correct unchecked optional SMS checkboxes and policy links, every page has a unique title/meta/H1/JSON-LD, nothing was invented, and Lighthouse-style performance, accessibility, best-practices and SEO would each score 95+.
