# Filera — Test Forms Repository

This repository contains a curated collection of sample HTML forms used to test **Filera**, an AI-powered form-filling assistant. The forms range from simple to highly complex and are designed to validate how accurately and reliably Filera can detect, interpret, and auto-fill different types of form fields.

This repository does not contain the Filera application itself. It serves as a dedicated testing ground — a set of static forms built with HTML, CSS, and JavaScript — used to evaluate and stress-test the underlying auto-fill engine.

---

## Table of Contents

- [About the Project](#about-the-project)
- [Purpose of This Repository](#purpose-of-this-repository)
- [Test Forms Included](#test-forms-included)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [How Testing Works](#how-testing-works)
- [Roadmap](#roadmap)
- [Contact](#contact)

---

## About the Project

**Filera** is an AI assistant designed to automatically fill out forms for users — from simple sign-up forms to complex, multi-step government documents. To make sure Filera works reliably across real-world scenarios, this repository holds a growing set of **realistic and edge-case test forms**.

Each form here is intentionally designed to test a specific challenge: basic fields, multi-step flows, messy/inconsistent field naming, government document formats, and more.

---

## Purpose of This Repository

- ✅ Validate Filera's ability to detect and fill different field types (text, dropdowns, checkboxes, radio buttons, file uploads, etc.)
- ✅ Test performance on **multi-step forms**
- ✅ Test robustness against **messy/poorly labeled forms**
- ✅ Simulate **real government form formats** (NDA, e-PAN, Aadhaar update, Income Certificate, etc.)
- ✅ Stress-test Filera with a highly complex "ultimate" form combining multiple challenges at once

---

## Test Forms Included

| File | Description |
|---|---|
| `index.html` | Main test form *(renamed from NEET application form)* |
| `form1_basic.html` | Basic form with standard, well-labeled fields |
| `form2_multistep.html` | Multi-step form to test flow/navigation handling |
| `form3_challenge.html` | Form with tricky/challenging field structures |
| `form4_messy.html` | Poorly structured, messy/inconsistent form fields |
| `form6_nda.html` | Simulated NDA (National Defence Academy) application form |
| `form7_epan.html` | Simulated e-PAN application form |
| `form8_adhaar_update.html` | Simulated Aadhaar update form |
| `form9_income_certificate.html` | Simulated Income Certificate application form |
| `form10_mahtari.html` | Simulated Mahtari Vandana Yojana form |
| `form11_ultimate.html` | "Ultimate" stress-test form combining multiple complexities |

> Form numbering has a few gaps (e.g. no `form5`) — these were likely earlier iterations that were merged, replaced, or removed during testing.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Structure | HTML5 |
| Styling | CSS3 |
| Functionality | JavaScript (Vanilla JS) |

> All forms are static and lightweight — no frameworks or build tools required. They run directly in the browser and are meant to be fed into Filera for auto-fill testing.

---

## Getting Started

### Prerequisites

- Any modern browser (Chrome, Firefox, Edge)
- *(Optional)* [VS Code Live Server extension](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) for local testing

### Running Locally

1. Clone this repository to your local machine.
2. Open any form's `.html` file directly in your browser, or serve the folder using a local development server (e.g. VS Code's Live Server extension) for a smoother testing experience.
3. Point Filera's extension or tool at the running form to begin auto-fill testing.

---

## Project Structure

```
filera-test-forms/
├── index.html                       # Main test form (formerly NEET form)
├── form1_basic.html                  # Basic form
├── form2_multistep.html               # Multi-step form
├── form3_challenge.html                # Challenging field structures
├── form4_messy.html                     # Messy/inconsistent form
├── form6_nda.html                        # NDA application form (simulated)
├── form7_epan.html                        # e-PAN application form (simulated)
├── form8_adhaar_update.html                # Aadhaar update form (simulated)
├── form9_income_certificate.html             # Income Certificate form (simulated)
├── form10_mahtari.html                        # Mahtari Vandana Yojana form (simulated)
├── form11_ultimate.html                        # Ultimate stress-test form
└── README.md
```

---

## How Testing Works

1. Open a test form (locally or via a hosted link)
2. Run **Filera** against the form (as an extension, script, or connected tool)
3. Observe how accurately Filera detects each field and fills it with appropriate data
4. Note any failures — missed fields, wrong data types, broken multi-step navigation, etc.
5. Use findings to improve Filera's field-detection and auto-fill logic
6. Add new test forms here whenever a new edge case or real-world form format needs coverage

---

## Roadmap

- [ ] Add more real-world government form replicas
- [ ] Add forms with file upload and signature fields
- [ ] Add forms with CAPTCHA-like elements (for detection testing, not bypassing)
- [ ] Add automated test scripts to run Filera against all forms and log accuracy
- [ ] Document expected vs. actual fill results per form

---

## Contact

**Maintainer:** Krishna Bhardwaj
**GitHub:** [@krishnabhardwaj8303-sys](https://github.com/krishnabhardwaj8303-sys)
**Related Project:** Filera — AI Form-Filling Assistant

---

<p align="center">Built to make Filera smarter, one test form at a time 🧪</p>
