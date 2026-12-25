# FolioFlow v2.0.0 — Desktop PDF Workstation & Batch Automation

**FolioFlow** is a fast, native Windows PDF workstation and batch automation suite built for **Accounting, Legal, HR, and Office teams**.

---

## ✨ Key Features

### 1. PDF Studio
- **Page Manager:** Visually inspect thumbnails, drag-and-drop reorder, rotate, delete, or extract specific pages.
- **Merge (PDF + Images):** Combine PDFs, JPG, PNG, and WebP files with automatic A4 / US Letter normalization and PDF bookmarks.
- **Split PDF:** Split by page ranges, every *N* pages, or maximum file size (MB).
- **Smart Compress:** Optimize embedded images and strip hidden bloat while preserving readability.

### 2. Batch Automation Suite
- **OCR & Table to Excel (`.xlsx` / `.csv` / `.txt`):**
  - Hybrid engine reads digital PDFs at **100% accuracy** and runs local **English + Vietnamese (`eng+vie`) OCR** on scanned PDFs & photos.
  - Visual Table Region picker, manual Column Dividers, **Live Editable Excel Grid**, 1-click Copy TSV, and native `.xlsx` export with real numeric currency cells (`=SUM()` ready!) while protecting leading-zero Tax IDs & phone numbers.
- **Smart Batch Rename + 1-Click Undo:** Extract invoice numbers, dates, or client names from digital **or scanned** PDFs via Visual Zone Picker, Keyword Anchor, or Regex — with live Before → After preview and 1-click Undo.
- **Batch Stamp, Watermark & Bates Numbering:** Apply transparent vector or HiDPI Unicode/Vietnamese stamps (`CONFIDENTIAL`, `BẢO MẬT — SAO Y BẢN CHÍNH`) and continuous Bates numbering (`INV-0001`, `CASE-0001`) across hundreds of files.
- **Sign & Digital Signature (PKCS#7):**
  - **Saved & Default Signatures Library:** Draw on a spacious retina signature pad or upload transparent company seals, save named templates, and set a Default signature for instant 1-click signing.
  - **Cryptographic PKCS#7 SHA-256 (`adbe.pkcs7.detached`):** Sign PDFs using **Windows Certificate Store / USB Tokens** or `.pfx` / `.p12` certificates — verifiable in Adobe Acrobat.
- **Batch Protect & Unlock:** Encrypt hundreds of PDFs with **PDF 2.0 AES-256** passwords and granular print/copy/edit restrictions, or batch-unlock protected PDFs.

### 3. 1-Click Automation Workflows
- Chain multiple steps (`Merge → Stamp & Bates → Sign & Seal → Compress → AES-256 Protect → Smart Rename`) into reusable 1-click pipelines for Accounting, Legal, Tax, and HR teams.

### 4. Ergonomic Interface & Enterprise Auto-Updater
- Bilingual **English & Vietnamese** (`EN / VI`) UI, **Light / Dark / System** themes, **85%–130% UI font scaling** (`Ctrl +` / `Ctrl -` / `Ctrl 0`), live `mm`/`in` sizing, and 1-click **Open File** after export.
- **Official CDN Auto-Updater:** Checks for new releases automatically on startup (zero API rate limits), shows bilingual Release Notes, verifies **SHA-256** integrity, and lets users postpone reminders for **3 days, 7 days, 1 month, or 6 months**.

---

## 📥 Download & Installation (Windows 10 / 11 x64)

Download the latest release from the **[Releases](../../releases)** page:

| Package | Description |
| :--- | :--- |
| **`FolioFlow_2.0.0_x64-setup.exe`** | Recommended standard Windows installer (quick setup, Start Menu shortcut). |
| **`FolioFlow_2.0.0_x64_en-US.msi`** | Enterprise MSI package for IT / Group Policy (GPO) deployment. |
| **`FolioFlow_2.0.0_Portable.exe`** | Standalone single-file executable — run directly without installing. |

> **Windows SmartScreen Note:** If Windows Defender SmartScreen displays *"Windows protected your PC"* on a freshly downloaded release, click **More info** → **Run anyway**. You can verify file integrity anytime against `SHA256SUMS_v2.0.0.txt`.

---

## 🔑 License Activation (Free & Pro)

- **Free Tier:** Full PDF Studio, full live previews, and batch processing up to **5 files per run**.
- **FolioFlow Pro:** Unlimited batch processing across all tools. Flexible plans: **1 Month · 3 Months · 6 Months · 1 Year · Lifetime · SME Team**.
- **How to Activate:**
  1. Open **Settings → License & Plan** (or click **Upgrade to Pro**).
  2. Click **Copy HWID** to send your Machine ID (`FFL-XXXX-XXXX-XXXX-XXXX`).
  3. Paste your license key (`FFLOW-...`) or click **Import `.lic` File** (IT teams can also drop `auto_activate.lic` into the FolioFlow folder for zero-touch activation).
