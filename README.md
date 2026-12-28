# VietQR Invoice & Quote Pro — Live Interactive Demo

Create clean Vietnamese & English invoices and quotations with instant **NAPAS VietQR** payment codes and **1-click A4 PDF export** — 100% client-side in the browser with zero backend required.

**[Launch Live Demo](https://nguyenkhoa1711.github.io/vietqr-invoice-demo/)** | **[Get Full Source Code ($39 on Gumroad)](https://minhkhoa622.gumroad.com/l/vietqr-invoice-pro)**

---

## Notice: Compiled Static Demo Repository

This repository hosts **only the compiled static demo** for GitHub Pages (`index.html`, `assets/`, `.nojekyll`).

If you want the complete, clean **React 19 + TypeScript + Vite** source repository (including modular components, typed utilities, `vitest` unit tests, and a single-seat commercial license for client or SaaS projects):

**[Get Full Source Code ($39 on Gumroad)](https://minhkhoa622.gumroad.com/l/vietqr-invoice-pro)**

---

## Key Features Demonstrated

- **Instant NAPAS VietQR Generation (`compact2`)**: Automatically generates scannable VietQR payment codes via `img.vietqr.io`, normalizing Vietnamese diacritics (`đ`/`Đ` and accented characters) to clean ASCII and optionally pre-filling exact VND amounts.
- **15 Major Vietnamese Banks Built-In**: Pre-configured with official 6-digit NAPAS BINs and SWIFT codes for MB Bank, Vietcombank, BIDV, Techcombank, VietinBank, ACB, TPBank, VPBank, Sacombank, Agribank, HDBank, VIB, SHB, OCB, and MSB.
- **Dual Document Modes**: Switch seamlessly between **Invoice** (*Hóa đơn thanh toán*) and **Quotation** (*Bảng báo giá*).
- **Bilingual UI (Vietnamese / English)**: Instant VI / EN language toggle for labels, dates, payment instructions, and validation messages.
- **Multi-Currency Support (VND & USD)**: Proper locale formatting (`vi-VN` whole đồng / `en-US` 2-decimal USD), percentage discounts, VAT/tax calculations, and overflow-safe totals.
- **1-Click A4 PDF Export**: Dedicated `@media print` stylesheet strips the editor UI and renders a crisp, print-ready A4 document sheet.
- **JSON Backup & Restore + Auto-Save**: Auto-saves drafts to `localStorage` and supports downloading/importing `.json` backups with strict schema validation.
- **Zero Backend & Zero Server Cost**: Deployable on any static host (GitHub Pages, Cloudflare Pages, Netlify, Vercel, or S3) with complete client-side privacy.

---

## Tech Stack (Full Source Package)

- **React 19** + **TypeScript 5.8**
- **Vite 6** (static production bundle)
- **Lucide React** icons
- **Vitest** unit test suite covering VietQR URL generation, diacritic normalization, invoice calculations, and safe JSON import validation

---

## Get the Full Source Code

- **Live Demo**: https://nguyenkhoa1711.github.io/vietqr-invoice-demo/
- **Full Source Code ($39, single-seat commercial license)**: https://minhkhoa622.gumroad.com/l/vietqr-invoice-pro
