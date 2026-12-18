# 🌿 Medi-Tips (`med-docs`) — Ayurvedic Prescription QR Guide

An elderly-friendly, multilingual (**Hindi**, **Gujarati**, and **English**) prescription QR code generator and patient instruction viewer.

## 🔗 Live Links (GitHub Pages)

- **Doctor QR Generator:** [https://radhivkansara1206-sys.github.io/med-docs/](https://radhivkansara1206-sys.github.io/med-docs/)
- **Patient Medicine Guide:** [https://radhivkansara1206-sys.github.io/med-docs/patient.html](https://radhivkansara1206-sys.github.io/med-docs/patient.html)

---

## 📁 Files

- `index.html` — Doctor's portal: enter prescription details once in **English**, automatically translate them into **Hindi**, **Gujarati**, and **English**, and generate/print a scannable QR sticker.
- `patient.html` — Patient's mobile-friendly view: large-print cards for **Morning** and **Evening** dosages, clear **Fanta vs. Plain Water** instructions based on diabetes (शुगर), a **What Not to Eat (परहेज़)** grid, a one-tap **हिंदी / ગુજરાતી / English** toggle, and a **Listen** button that reads instructions aloud.

---

## 🩺 How to Use (Step-by-Step)

### For the Doctor
1. Open the **Doctor QR Generator** on your phone or computer: [https://radhivkansara1206-sys.github.io/med-docs/](https://radhivkansara1206-sys.github.io/med-docs/)
2. **Save to Phone Home Screen (for instant anytime access):**
   - **Android (Chrome):** Tap the `⋮` menu → **Add to Home screen** (or **Install app**).
   - **iPhone (Safari):** Tap the **Share** icon → **Add to Home Screen**.
3. Select the **Default Language on Scan** (`हिंदी`, `ગુજરાતી`, or `English`).
3. Enter the medicine name, morning/evening capsule dosages, liquid instructions (non-diabetic vs. diabetic), and foods to avoid in **English**.
4. Click **Translate & Generate QR** to automatically translate the prescription into all three languages and update the QR code.
5. Click **Print QR Sticker** to print the QR code for the medicine bottle or prescription slip, or **Preview Patient Page** to test it.

### For the Patient
1. Scan the QR code with any phone camera.
2. Tap **हिंदी**, **ગુજરાતી**, or **English** at the top to switch languages anytime.
3. Tap **🔊 सुनें / સાંભળો / Listen** to hear the dosage and dietary instructions read aloud.

---

## 💻 Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/radhivkansara1206-sys/med-docs.git
   cd med-docs
   ```
2. Start a local static server:
   ```bash
   python -m http.server 8080
   ```
3. Open `http://localhost:8080/index.html` (Doctor) or `http://localhost:8080/patient.html` (Patient) in your browser.
