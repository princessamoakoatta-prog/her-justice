# HER JUSTICE — Human-Verified Pro Bono Legal Aid

**HER JUSTICE** is a multilingual, privacy-first legal aid web platform that connects women in India with verified pro bono advocates. Built around a human-in-the-loop architecture, AI assists with regional-language translation, urgency triage, and statutory grounding (Retrieval-Augmented Generation), while every final legal recommendation is reviewed and delivered by an enrolled human lawyer.

---

## Core Features

- **Multilingual Voice & Text Intake (`English`, `हिन्दी`, `ગુજરાતી`)**: Women can speak via live Web Speech API voice dictation or type naturally in Gujarati, Hindi, or English without needing legal terminology.
- **Human-in-the-Loop AI Triage & Statutory Grounding**: Automatically classifies inquiries across key legal domains, detects urgency, and grounds the summary in Indian statutes before asking the user to confirm:
  - **Domestic Violence & Residence Rights**: Protection of Women from Domestic Violence Act (PWDVA), 2005 (Sections 17, 18–20).
  - **Inheritance & Ancestral Property**: Hindu Succession (Amendment) Act, 2005 (Section 6 — equal coparcenary birthright for daughters).
  - **Child Custody & Maintenance**: Bharatiya Nagarik Suraksha Sanhita (BNSS) Section 144 & Guardians and Wards Act, 1890.
  - **Free Legal Aid Entitlement**: Legal Services Authorities Act, 1987 (Section 12 — 100% free legal aid via NALSA/DLSA).
- **Zero-Login Anonymity & 1-Tap Quick Hide Safety Exit**: No account, registration, or phone number is required. Tapping **Quick Hide / Exit** (or pressing `Esc`) immediately wipes the active session and replaces the screen with a neutral weather and recipe decoy page.
- **Bi-Directional Anonymized Case Matching**: Generates an anonymous Case ID (e.g., `HJ-GJ-4821`), matches the user with a state-panel pro bono advocate, and opens a confidential two-way chat thread synchronized live with the Advocate Portal.
- **Pro Bono Advocate & Law Student Volunteer Portal**: Grounded in Bar Council of India Rules and the Advocates Act, the portal lets advocates review incoming anonymized cases, send human-verified legal guidance, and log pro bono hours (+1.5 hrs for initial advice, +0.5 hrs for follow-ups).
- **Verified Women's Legal Rights Library & 24/7 Helplines**: Plain-language legal guides in English, Hindi, and Gujarati alongside direct access to India's emergency and legal aid helplines (`181` Women Helpline, `15100` NALSA Legal Aid, `112` Emergency).

---

## Project Structure

```text
her-justice/
├── index.html                    # Accessible application shell, landing view, dashboard & decoy screen
├── styles.css                    # Editorial design system, responsive layout & high-contrast theming
├── app.js                        # Trilingual i18n dictionary, Web Speech dictation, triage engine & live portal sync
├── HER_JUSTICE_Presentation.pptx # Project presentation deck
└── README.md                     # Project documentation
```

---

## Getting Started

Because **HER JUSTICE** is built with zero external build dependencies (vanilla HTML5, CSS3, and ES6+ JavaScript), you can run it directly in any modern browser:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/princessamoakoatta-prog/her-justice.git
   cd her-justice
   ```
2. **Run locally:**
   - Open `index.html` directly in your browser, or
   - Serve over a local HTTP server (recommended for Web Speech API microphone permissions):
     ```bash
     python3 -m http.server 8000
     ```
     Then open `http://localhost:8000` in Chrome or Edge.

---

## End-to-End Demo Walkthrough

1. **Select a Language**: Switch the interface between **English**, **हिन्दी**, and **ગુજરાતી** in the top header.
2. **Submit an Inquiry**: Click **Open Legal Aid Dashboard →**, select a state/city, and either click **Speak Your Problem**, type a situation, or choose one of the sample scenario chips (*Domestic Violence / Home Rights*, *Inheritance & Property*, or *Child Custody & Support*).
3. **Confirm AI Triage Summary**: Review the detected issue category, urgency badge, and RAG-grounded Indian statutory context, then click **Yes, Connect Me to a Lawyer**.
4. **Respond as a Verified Advocate**: Switch to the **Lawyer & Volunteer Portal** tab at the top of the dashboard to see your newly created anonymized Case ID at the top of the triage queue. Click **Accept & Send Verified Advice**, submit guidance, and watch your pro bono hours increment while the verified reply appears live in the client chat thread.
5. **Test Quick Hide**: Press `Esc` or click **Quick Hide / Exit** in the top safety bar to test the instant decoy screen.

---

## UN Sustainable Development Goals (SDGs) Alignment

- **SDG 5**: Gender Equality
- **SDG 16**: Peace, Justice and Strong Institutions (Access to Justice)
- **SDG 10**: Reduced Inequalities
- **SDG 4**: Quality Education (Legal Literacy)

---

## Attribution

- **Creator**: Princess Amoako-Atta Brako
- **Institution**: Faculty of Law, Marwadi University, Rajkot, Gujarat, India
