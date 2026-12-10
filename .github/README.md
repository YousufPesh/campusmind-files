# campusmind-files

PDFs served from the CampusMind website at **https://www.campusmind.ai/files/&lt;file-name&gt;.pdf**.

This repo is a Webflow Cloud static app attached to the CampusMind Webflow site and mounted at `/files`. Every push to `main` deploys automatically, usually within a minute or two. It doesn't publish the Webflow site and doesn't touch any pages.

## Add or replace a PDF

1. Name the file in lowercase with hyphens and no spaces, for example `retention-agent-pricing.pdf`.
2. On GitHub, open this repo and click **Add file → Upload files**. Drop the PDF into the top folder, not into `.github`.
3. Click **Commit changes**.
4. After the deploy finishes, the PDF opens at `https://www.campusmind.ai/files/<file-name>.pdf`.

To replace a PDF, upload a new file with **exactly the same name**. The link stays the same, so links already in emails, decks and QR codes keep working.

Deleting or renaming a file breaks its link.

## Good to know

- Every file in the top folder is public at `/files/`. Don't upload drafts or internal files.
- `.github/` and `webflow.json` are never published.
- `index.html` sends anyone who opens `/files/` on its own to the Resources page.
- Accessible versions get the main name. Print versions end in `-print`.

## Current files

| Link | What it is |
|---|---|
| /files/pdf-accessibility-guide.pdf | PDF Accessibility Guide |
| /files/accessibility-agent-brochure.pdf | Accessibility Agent brochure |
| /files/virtual-teaching-assistant-brochure.pdf | Virtual Teaching Assistant brochure |
| /files/accessibility-agent-pricing.pdf | Accessibility Agent pricing brochure |
| /files/retention-agent-pricing.pdf | Retention Agent pricing brochure |
| /files/recruitment-agent-pricing.pdf | Recruitment Agent pricing brochure |
| /files/virtual-teaching-assistant-pricing.pdf | Virtual Teaching Assistant pricing brochure |
| /files/ai-studio-pricing.pdf | AI Studio pricing brochure |
| /files/campus-chat-plus-pricing.pdf | Campus Chat Plus pricing brochure |
| /files/data-bridge-pricing.pdf | Data Bridge pricing brochure |
| /files/montgomery-county-customer-story.pdf | Montgomery County, MD customer story (Accessibility) |
| /files/customer-stories/ | Customer stories web page (Texas Roadhouse, Tulane, Portillo's, Arxium). A page, not a PDF, so it opens in the browser when the QR code on the Naperville forum slides is scanned |
| /files/campusmind-vpat-508.pdf | VPAT, Revised Section 508 edition (VPAT 2.4, Nov 24, 2026) |
| /files/campusmind-vpat-wcag.pdf | VPAT, WCAG edition (VPAT 2.5, Nov 30, 2026) |
| /files/campusmind-hecvat.pdf | HECVAT 4.1.6 (Nov 24, 2026), PDF only |
| /files/royal-cyber-mutual-nda.docx | Royal Cyber Mutual NDA, US template (Aug 2026). Word file so the other party can fill it in |
| /files/accessibility-agent-trial-access-request.docx | Accessibility trial: Trial Access Request form. Word file so the institution can fill it in |
| /files/accessibility-agent-pilot-questionnaire.docx | Accessibility pilot: Pilot Requirements Questionnaire. Word file so the institution can fill it in |

Each pricing brochure also has a print version at the same name ending in `-print.pdf`, for example `/files/retention-agent-pricing-print.pdf`.
