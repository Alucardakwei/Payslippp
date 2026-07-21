# Darkwa Memorial Clinic — Payslip Generator

A single-page, no-backend payslip generator. Fill in employee details, statutory
deductions (SSNIT, Income Tax/PAYE), preview the payslip live, and download it
as a PDF — all in the browser. No server, no database, no build step.

## Features

- Editable company info with a fixed clinic logo
- Employee roster (add/edit/remove staff) with per-employee SSNIT and Income Tax
- Custom earnings and deductions line items
- Auto-calculated SSNIT Employee (5.5%), SSNIT Employer (13%), and the
  Tier 1 / Tier 2 SSNIT breakdown
- Ghana Card and SSNIT number fields, SSNIT tier selector
- Portrait or landscape layout, for both on-screen preview and print/PDF
- "Download as PDF" for one employee, or "Download All Payslips (PDF)" for
  the whole roster in one file
- Everything runs client-side — no data leaves your browser

## Hosting on GitHub Pages

1. Create a new GitHub repository (public, so Pages is free) and push these files:
   ```bash
   git init
   git add .
   git commit -m "Initial payslip generator"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
2. On GitHub, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **"GitHub Actions"**.
4. That's it — pushing to `main` will automatically run the included workflow
   (`.github/workflows/pages.yml`) and deploy the site. Check the **Actions**
   tab for progress.
5. After it finishes, your site will be live at:
   `https://<your-username>.github.io/<your-repo>/`

No build tools, no `package.json`, no server required — it's a static
`index.html` file with everything (styling, logic, and the PDF export
libraries loaded from a CDN) built in.

## Running locally

Just open `index.html` directly in a browser, or serve it locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Notes

- PDF export uses [html2canvas](https://github.com/niklasvh/html2canvas) and
  [jsPDF](https://github.com/parallax/jsPDF), loaded from a public CDN — an
  internet connection is required for the Download PDF buttons to work.
- The clinic logo is embedded directly in `index.html` and can't be changed
  from the interface by design.
- Statutory rates (SSNIT 5.5%/13%, tier splits) are calculated off the Basic
  Salary line and are for Ghana-specific payroll. Update the JavaScript in
  `index.html` if your rates differ.

## License

MIT — see [LICENSE](LICENSE).
