# UcheXBuilds

**Make remote healthcare work clearer by design.**

UcheXBuilds is the parent brand for practical learning and workflow tools for remote healthcare administration. Its flagship product is the **Remote Healthcare Operations Hub**.

- Public website: https://www.uchexbuilds.site/
- Product Hub: https://hub.uchexbuilds.site/
- Contact: assist@uchexbuilds.site
- Marketing website repository: https://github.com/damilynch/uchexbuilds-site
- Product repository: https://github.com/damilynch/remote-healthcare-operations-hub

## Relationship between the website and the Hub

The marketing website explains the product, its audiences and how to get updates. The Hub is a separate application for professional learning, fictional workflow practice, practice readiness and team onboarding. Both sites link to one another.

## Technology and deployment

- Static HTML, CSS and vanilla JavaScript.
- No package manager or build step is required for the marketing website.
- The repository is structured for static hosting. Confirm the active Cloudflare project and deployment target before changing hosting settings.
- The live custom-domain deployment must be checked separately; a successful GitHub merge does not by itself prove that Cloudflare has published the latest version.

## Current website assets

- Official logo: `assets/images/uchexbuilds-logo.svg` and `assets/images/uchexbuilds-logo.png`
- Current social preview artwork: `assets/images/og-image.svg`
- Founder image: `assets/images/founder-small.jpg`
- Patient intake checklist download: `downloads/Patient-Intake-Checklist.pdf`

The requested 1200 × 630 PNG social-sharing asset and corresponding metadata update remain outstanding. Do not replace the official logo with an approximation.

## Before public launch

- [ ] Replace the visible founder-name and LinkedIn display placeholders with approved wording.
- [ ] Confirm the launch announcement and release date.
- [ ] Confirm the pricing/access wording before paid plans are announced.
- [ ] Verify the waitlist and checklist-email forms deliver to the intended mailbox and that the privacy notice accurately describes retention and use.
- [ ] Decide whether to enable Cloudflare Web Analytics and add the site token only after the active deployment configuration is confirmed.
- [ ] Review the privacy notice and terms against the actual services, data flows and applicable requirements.
- [ ] Add approved early-member feedback only with permission; do not publish fabricated testimonials.
- [ ] Verify the direct PDF download and every local link.
- [ ] Verify the live marketing website and Hub on desktop and mobile after deployment.

## Product and safety boundaries

The Hub is an educational and administrative workflow toolkit. It is not an EHR, patient portal, clinical decision tool, legal advice service, compliance certification or guarantee of reimbursement. All learning cases are fictional. Do not collect patient information, clinical records, payer credentials or EHR screenshots.

## Build

No build command is required. The intended static output is the repository root.
