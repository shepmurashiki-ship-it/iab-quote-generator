# iAB Course Quotation Tool

Internal quoting tool for the Insurance Academy of Botswana (iAB). Staff use it to generate professional course quotations for individual students and companies, and download each quote as a one-page A4 portrait PDF.

## Features

- Individual Student and Company / Organisation quote types
- Four iAB courses with per-course student counts
- Distance / Online (P2,250) and In-class (P4,800) delivery pricing
- Automatic quote numbering: `iAByyyymmdd###` with a daily sequence
- Dynamic payment terms and payment-reference guidance
- Structured banking details (FNB and Standard Chartered)
- One-page A4 PDF download named after the quote number
- Premium white / black / metallic gold iAB brand styling

## Deployment (GitHub Pages)

The entire application is one self-contained `index.html` — no build step, no backend, no database.

1. Push this folder to the repository root.
2. In the repository: **Settings → Pages → Source: Deploy from a branch → Branch: `main` / root**.
3. The tool is live at `https://<username>.github.io/iab-quoting-tool/`.

## Usage

1. Select the client type and complete the client details.
2. Choose the delivery method and select one or more courses with student counts.
3. Click **Generate Quote** to preview, then **Download PDF**.
4. **Reset Form** clears the form and preview.

## Privacy

Quotation information is processed locally in the browser and is not uploaded to an external server. See [PRIVACY.md](PRIVACY.md).

---

Insurance Academy of Botswana · Lot 102, Unit 1, Light Industrial Commerce Park, Gaborone, Botswana · WhatsApp: +267 78 135 922
