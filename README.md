# SellerSlip — Free Client-Side Shipping Label Cropper, PDF Toolkit & Seller Utilities

**[SellerSlip](https://sellerslip.com/)** is a free, zero-login web toolkit built for e-commerce sellers and everyday PDF/image workflows. Unlike server-based tools that upload customer invoices and shipping addresses to remote clouds, SellerSlip runs **100% locally inside your browser** using **Rust compiled to WebAssembly (WASM)** and client-side PDF/Canvas engines.

Every file you process stays strictly on your device—no sign-ups, no watermarks, no daily limits, and no server storage.

---

## Why SellerSlip? (Real Capabilities)

- **100% Browser-Based Privacy:** Customer names, phone numbers, GST invoices, and AWBs never leave your machine. Read more on the [SellerSlip Privacy Architecture](https://sellerslip.com/privacy).
- **High-Speed Rust + WebAssembly Core:** Runs PDF merging, coordinate parsing, sorting, and thermal layout generation inside a dedicated background Web Worker so the interface stays responsive even on heavy batches.
- **203 DPI Vector Thermal Output:** Preserves crisp native PDF vector barcodes and sharp text for `4×6` and `4×2` thermal label printers as well as A4 multi-label sheets with dashed cutting guides.
- **Duplicate AWB Guard & Smart Sorting:** Automatically detects repeated AWBs across multi-PDF batches (excluding duplicates by default with one-click review/override) and sorts manifests cleanly before dispatch.

---

## Marketplace Shipping Label Croppers (India Sellers)

Designed for Indian D2C brands and marketplace sellers handling **Meesho, Flipkart, Shopsy, Amazon, Valmo, Delhivery, Ekart, Shadowfax, Xpressbees, and Ecom Express** dispatches:

### 1. [Meesho Label Crop & SKU Sorter](https://sellerslip.com/meesho-label-cropper)
Automates high-volume Meesho label preparation directly from bulk PDF exports:
- **Invoice Handling Modes:** Keep **With Invoice** (tight dynamic cut right below content, thermal default), **Without Invoice** (cuts cleanly above the `TAX INVOICE` line), or **Split Pages** (separate label page + invoice page).
- **Layouts:** `Thermal Roll` (`4×6` / proportional thermal) plus **A4 6-per-Sheet (2×3)**, **4-per-Sheet (2×2)**, and **2-per-Sheet (1×2)** grids with dashed cut lines.
- **Multi-SKU & Multi-Qty Intelligence:** Sums quantity across multi-row order tables, highlights multi-quantity orders first inside SKU groups, and prints crisp top headers (`SKU | Size | Qty` or `MULTI-ITEM ORDER (X SKUs | Total: Y pcs)` + optional top-right page numbers).
- **Flexible Dispatch Sorting:** Sort by **SKU (A→Z / Z→A)**, **Courier** (Valmo, Delhivery, Shadowfax, Xpressbees, Ecom Express), **Multi-Qty First**, **Most Orders**, **Original**, or drag-and-drop custom SKU order.
- **Cross-Platform Auto-Detect:** Automatically recognizes Flipkart/Amazon labels if uploaded by mistake and processes them with matching crop coordinates.

### 2. [Flipkart & Shopsy Label Cropper](https://sellerslip.com/flipkart-label-cropper)
Built specifically for Flipkart and Shopsy A4 manifest PDFs as well as pre-cropped label files:
- **Precision Label Extraction:** Crops the exact Flipkart/Shopsy thermal label region (`4×6` thermal default) or formats onto **A4 4-per-Sheet** / **2-per-Sheet** layouts.
- **Already-Cropped Label Pass-Through:** Already cropped `4×6` Flipkart labels can be uploaded strictly for **SKU/Qty sorting, duplicate AWB filtering, header tagging, and pagination** without re-cropping content.
- **Multi-SKU & Qty Summing:** Extracts combined quantities and distinct SKUs from `SKU ID` + `QTY` tables and stamps `SKU` / `Qty` or `MULTI-ITEM ORDER` headers cleanly on top.

### 3. [Amazon EasyShip & FBA Label Cropper](https://sellerslip.com/amazon-label-cropper)
Streamlines two-page-per-order Amazon label PDFs:
- **Odd-Page Pre-Filter:** Automatically keeps label pages (odd pages `1, 3, 5…`) and drops alternating tax invoice pages before layout formatting.
- **Output Options:** Export to **4×6 Thermal Roll**, **A4 4-per-Sheet**, or **A4 2-per-Sheet**, with optional SKU headers and SKU/Qty/Duplicate sorting.

---

## E-Commerce Calculators (GST, Profit & Shipping)

Make pricing and courier decisions accurately with zero spreadsheets:

- **[Marketplace Profit & RTO Calculator](https://sellerslip.com/profit-calculator):** One-click presets for **Meesho (0% commission)**, **Flipkart**, and **Amazon** (with editable referral `%` and closing fee `₹`), **18% GST on marketplace fees**, interactive **RTO % (0–40%)** and **Customer Return % (0–30%)** sliders, net margin `%`, ROI `%`, and a live **100-Order Bank Profit Simulation**.
- **[GST Calculator (India)](https://sellerslip.com/gst-calculator):** Instant **GST Exclusive** and **GST Inclusive** computation across all five official Indian tax slabs (**0%, 5%, 12%, 18%, 28%**) with **CGST + SGST (50/50)** and **IGST** breakdown.
- **[Volumetric Weight Calculator](https://sellerslip.com/volumetric-calculator):** Calculate parcel volume (`cm³` and Litres), dimensional weight using both **5000 (Standard Courier)** and **4000 (Express Air Cargo)** divisors, and compare against dead weight to find chargeable courier weight.

---

## Universal PDF Utilities (Global Workspace Tools)

Fast, private document tools processed completely in your browser:

- **[Visual PDF & Shipping Label Cropper](https://sellerslip.com/shipping-cropper):** Drag-and-drop interactive crop box with 8 resize handles, 3×3 alignment grid, zoom controls (`70%–200%`), page navigation, and quick region presets. Export as **1:1 Exact Selection**, **4×6 Thermal Roll**, **A4 4-per-Sheet**, or **A4 2-per-Sheet**.
- **[Merge PDF Online](https://sellerslip.com/pdf-label-merge):** Combine unlimited PDFs in **File Order** mode (accelerated by Rust WebAssembly) or switch to **Reorder Pages** mode to visually rearrange thumbnails, rotate individual pages 90°, and delete unwanted pages before merging.
- **[Split & Extract PDF Pages](https://sellerslip.com/split-pdf):** Extract single pages, custom ranges (`1-3, 5-2`), open-ended ranges (`1-`, `-4`), or use one-click presets (**Page 1**, **First Half**, **Odd Pages**, **Even Pages**).
- **[Rotate PDF](https://sellerslip.com/rotate-pdf):** Rotate all PDF pages by **90° Clockwise**, **180° Flip**, or **90° Counter-Clockwise (270°)** with a live page preview.
- **[Multiple Pages Per Sheet (N-Up PDF)](https://sellerslip.com/pages-per-sheet):** Arrange **2**, **4**, or **6 PDF pages per A4 sheet** with clean dashed cutting lines.
- **[Images to PDF Converter](https://sellerslip.com/images-to-pdf):** Turn **JPG, PNG, and WebP** batches into a single PDF with drag-and-drop reordering, per-image 90° rotation, page size choices (**A4**, **4×6**, or **Fit Photo**), smart orientation, and margin presets (`0mm`, `5mm`, `10mm`).
- **[PDF to PNG / JPG Converter](https://sellerslip.com/pdf-to-images):** Render PDF pages cleanly in-browser at crisp `2×` resolution to lossless **PNG** or compact **JPEG**, with single-page save or **Download All as ZIP**.

---

## Image, Barcode & Packaging Generators

- **[Barcode Sticker Sheet Generator](https://sellerslip.com/barcode-generator):** Batch-create printable sticker sheets from SKU lists supporting **Code 128**, **EAN-13**, and **UPC-A** in **24 (3×8)**, **40 (4×10)**, or **65 (5×13)** labels per sheet.
- **[QR Code Generator](https://sellerslip.com/qr-generator):** Generate crisp `400px` PNG QR codes for **Website URLs**, **Plain Text**, or **UPI Payments (`upi://pay` with VPA, Store Name, and ₹ Amount)** with custom foreground/background colors.
- **[Thank You Card Maker](https://sellerslip.com/thank-you-card):** Design printable **4-cards-per-sheet** parcel inserts with ready-to-use message presets, 3 visual themes, discount coupon blocks, support details, and an embedded QR code.
- **[Image Compressor](https://sellerslip.com/image-compressor):** Batch-compress **JPEG, PNG, WebP, and AVIF** images using **Target File Size** mode (`20 KB`–`1 MB` presets or custom KB/MB) or **Quality %** mode with a never-bloat guard, automatic EXIF metadata stripping, and one-click **ZIP** download.
- **[Product Image Resizer](https://sellerslip.com/image-resizer):** Resize product photos to exact dimensions (`32–4096 px`) or preset **510×510**, **1000×1000**, and **1080×1080** squares using **Fit (with margins)** or interactive **Drag/Pan/Zoom Crop**, exported as high-quality JPEG (`95%`).

---

## Quick Directory Reference

| Category | Tool | Direct Link |
| :--- | :--- | :--- |
| **Marketplace Croppers** | Meesho Label Crop & Sort | [sellerslip.com/meesho-label-cropper](https://sellerslip.com/meesho-label-cropper) |
| **Marketplace Croppers** | Flipkart & Shopsy Label Cropper | [sellerslip.com/flipkart-label-cropper](https://sellerslip.com/flipkart-label-cropper) |
| **Marketplace Croppers** | Amazon EasyShip & FBA Cropper | [sellerslip.com/amazon-label-cropper](https://sellerslip.com/amazon-label-cropper) |
| **PDF Utilities** | Visual PDF Cropper | [sellerslip.com/shipping-cropper](https://sellerslip.com/shipping-cropper) |
| **PDF Utilities** | Merge PDF | [sellerslip.com/pdf-label-merge](https://sellerslip.com/pdf-label-merge) |
| **PDF Utilities** | Split PDF | [sellerslip.com/split-pdf](https://sellerslip.com/split-pdf) |
| **PDF Utilities** | Rotate PDF | [sellerslip.com/rotate-pdf](https://sellerslip.com/rotate-pdf) |
| **PDF Utilities** | Pages Per Sheet (N-Up) | [sellerslip.com/pages-per-sheet](https://sellerslip.com/pages-per-sheet) |
| **PDF Utilities** | Images to PDF | [sellerslip.com/images-to-pdf](https://sellerslip.com/images-to-pdf) |
| **PDF Utilities** | PDF to Images (PNG/JPG/ZIP) | [sellerslip.com/pdf-to-images](https://sellerslip.com/pdf-to-images) |
| **Calculators** | Profit & RTO Calculator | [sellerslip.com/profit-calculator](https://sellerslip.com/profit-calculator) |
| **Calculators** | GST Calculator | [sellerslip.com/gst-calculator](https://sellerslip.com/gst-calculator) |
| **Calculators** | Volumetric Weight Calculator | [sellerslip.com/volumetric-calculator](https://sellerslip.com/volumetric-calculator) |
| **Generators & Images** | Barcode Sheet Generator | [sellerslip.com/barcode-generator](https://sellerslip.com/barcode-generator) |
| **Generators & Images** | QR & UPI Code Generator | [sellerslip.com/qr-generator](https://sellerslip.com/qr-generator) |
| **Generators & Images** | Thank You Card Maker | [sellerslip.com/thank-you-card](https://sellerslip.com/thank-you-card) |
| **Generators & Images** | Image Compressor | [sellerslip.com/image-compressor](https://sellerslip.com/image-compressor) |
| **Generators & Images** | Product Image Resizer | [sellerslip.com/image-resizer](https://sellerslip.com/image-resizer) |

---

## Resources & Contact

- **Official Website:** [https://sellerslip.com/](https://sellerslip.com/)
- **About SellerSlip:** [https://sellerslip.com/about](https://sellerslip.com/about)
- **Support & Feedback:** [https://sellerslip.com/contact](https://sellerslip.com/contact)
- **Privacy & Terms:** [Privacy Policy](https://sellerslip.com/privacy) · [Terms of Service](https://sellerslip.com/terms) · [Disclaimer](https://sellerslip.com/disclaimer)
