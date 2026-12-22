# 📄 DocWallet

An offline-first, privacy-focused **Document Wallet** app built with **Flutter**. Keep all your important IDs, college records, bills, and certificates organized, locked behind a PIN, and ready to share as clean PDFs anytime.

---

## ✨ Features

* **🔒 4-Digit PIN Lock & Auto-Lock Timer:** Keep your vault private with configurable inactivity auto-lock.
* **🚨 Emergency Info (ICE) Card:** Store blood group, allergies, emergency contact, and insurance details—accessible right from the lock screen.
* **🗂️ Workspaces:** Separate your documents cleanly into **Personal**, **Family**, and **Business** workspaces (move or clone anytime).
* **✅ Smart Document Kits & Checklists:** Pre-built and custom kits (e.g., *Job Onboarding*, *Passport / Visa*, *College Admission*) to track missing docs and export a single merged Kit PDF.
* **⏰ Expiry Tracking:** Get alerted when documents are expired or expiring within 30 days.
* **🛡️ Built-in Redaction & Watermarking:** Black out sensitive numbers directly on images and add custom PDF watermarks (e.g., *For Bank KYC Only*) before sharing.
* **📑 Flexible PDF Export:**
  * Multi-page scanning & merging into one PDF
  * **2-in-1 ID Mode** (front & back on a single A4 page)
  * **Compact PDF Mode** (<200KB target for college & exam portals)
* **🎨 Professional UI & Themes:** Navy/Slate Material 3 theme, Light/Dark mode, List/Grid views, and 6 selectable accent colors (*Navy, Indigo, Teal, Emerald, Deep Purple, Rose*).
* **💾 Password-Protected Backups:** Export and restore your entire vault as an encrypted JSON backup.

---

## 🛠️ Tech Stack

* **Framework:** Flutter (Dart)
* **State & Storage:** `shared_preferences`
* **Scanning & Media:** `image_picker`
* **PDF Generation & Sharing:** `pdf`, `share_plus`

---

## 🚀 Getting Started

1. Clone this repository:
   ```bash
   git clone [https://github.com/pararavishankar/doc_wallet.git](https://github.com/pararavishankar/doc_wallet.git)
   cd doc_wallet
