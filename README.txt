FSMD Web App - Invoice / Quotation / Debit / Credit Generator
--------------------------------------------------------------
Files included:
- index.html  (single page app)
- logo.png    (company logo used inside pages)

How to deploy online:
1. Upload the contents of this folder to any static hosting (GitHub Pages, Netlify, Vercel, or your webserver).
2. Open index.html in browser. The app runs entirely client-side.
3. Click 'Download PDF' to generate a printable PDF (client-side using html2pdf.js).

Notes:
- QR code is generated client-side encoding: Seller, VAT, Invoice No, Date, Total, VAT.
- This app is static and does not send data to any server.
- For server-side integrations (storing invoices, signing QR, ZATCA full compliance), additional backend work is required.
