# WCAG 2.2 AA Accessibility Audit Checklist & Sample VPAT/ACR Template

**Author:** Vishal Gulab Hole | Senior Quality Engineer & Accessibility Specialist (WCAG 2.1/2.2, NVDA, TalkBack, PDF/EPUB)  
**Focus Areas:** Global E-Commerce (Shopify Plus), Digital Publishing (EPUB/PDF), and Enterprise Web Applications  

---

## Overview

This repository provides a structured, production-tested **WCAG 2.2 Level AA Accessibility Testing Checklist**, **Assistive Technology Test Matrix**, **Sample Accessibility Defect Log**, and a **VPAT® 2.5 (WCAG Edition) / ACR Evaluation Template**. 

It is designed to help QA teams, developers, and product owners systematically validate compliance with **WCAG 2.1 & 2.2**, **Section 508**, **EN 301 549**, and the **European Accessibility Act (EAA)**.

---

## 1. Assistive Technology & Tooling Stack

| Layer | Tools & Assistive Technologies | Primary Validation Scope |
| :--- | :--- | :--- |
| **Desktop Screen Readers** | **NVDA** (Windows + Chrome/Firefox), VoiceOver (macOS + Safari) | Semantic landmarks, reading order, ARIA live regions, form labels, dynamic cart/checkout announcements |
| **Mobile Screen Readers** | **TalkBack** (Android + Chrome), VoiceOver (iOS + Safari) | Touch target sizes (WCAG 2.5.8), swipe navigation, mobile drawers, pinch-to-zoom (`user-scalable`) |
| **Automated & Semi-Automated** | **Axe DevTools**, **Microsoft Accessibility Insights**, WAVE, Lighthouse | Automated DOM rule checks, Tab Stops visualization, ARIA attribute syntax, color contrast ratios |
| **Keyboard-Only Navigation** | Native Keyboard (`Tab`, `Shift+Tab`, `Enter`, `Space`, `Esc`, Arrow keys) | Logical focus order, visible focus indicators, keyboard traps, modal focus management, skip links |
| **Document & Publishing QA** | Adobe Acrobat Pro PAC, Ace by DAISY, Kindle, Adobe Digital Editions | Tagged PDF reading order, alt text in figures/MathML, EPUB3 semantic navigation, table headers |

---

## 2. WCAG 2.2 Level A & AA Audit Checklist (Web & E-Commerce)

### Principle 1: Perceivable
- [ ] **1.1.1 Non-text Content (A):** All informative product images, banners, and icons have meaningful `alt` attributes; decorative images use `alt=""` or `aria-hidden="true"`.
- [ ] **1.2.1 – 1.2.5 Time-based Media (A/AA):** Product videos include accurate synchronized captions (`.vtt`/`.srt`) and transcripts/audio descriptions where required.
- [ ] **1.3.1 Info and Relationships (A):** Semantic HTML (`<header>`, `<nav>`, `<main>`, `<footer>`, `<h1>`–`<h6>`, `<ul>`, `<table>`) accurately reflects visual hierarchy. Form `<input>` elements are programmatically bound to `<label for="...">`.
- [ ] **1.3.2 Meaningful Sequence (A):** DOM reading order matches visual layout when CSS is disabled or navigated via NVDA/TalkBack.
- [ ] **1.3.4 Orientation (AA):** Content does not restrict view to portrait or landscape unless essential.
- [ ] **1.3.5 Identify Input Purpose (AA):** Checkout and account forms include valid HTML `autocomplete` attributes (`name`, `email`, `postal-code`, `cc-number`).
- [ ] **1.4.1 Use of Color (A):** Error states, required fields, and selected product variants (e.g., color swatches) do not rely solely on color—supplemented by text, icons, or borders.
- [ ] **1.4.3 Contrast (Minimum) (AA):** Standard text maintains at least a **4.5:1** contrast ratio; large text ($\ge 18\text{pt}$ or $14\text{pt}$ bold) maintains at least **3:1**.
- [ ] **1.4.4 Resize Text (AA):** Page remains readable and functional at **200% browser zoom** without clipped text or overlapping controls.
- [ ] **1.4.10 Reflow (AA):** Content reflows cleanly into a single column at **320px viewport width** (400% zoom on 1280px desktop) without horizontal scrolling.
- [ ] **1.4.11 Non-text Contrast (AA):** Form input borders, custom checkboxes/radios, focus rings, and informative icons maintain at least a **3:1** contrast ratio against adjacent colors.
- [ ] **1.4.12 Text Spacing (AA):** No loss of content or functionality when overriding line height ($1.5\times$), paragraph spacing ($2\times$), letter spacing ($0.12\times$), and word spacing ($0.16\times$).
- [ ] **1.4.13 Content on Hover or Focus (AA):** Tooltips, mega-menus, and mini-cart previews are dismissible (`Esc`), hoverable, and persistent until dismissed.

### Principle 2: Operable
- [ ] **2.1.1 Keyboard (A):** All interactive elements (mega-menus, variant selectors, quantity steppers, sliders, accordion FAQs, checkout buttons) are operable using keyboard alone.
- [ ] **2.1.2 No Keyboard Trap (A):** Focus can move into and out of modals, cookie banners, and embedded payment iframes using standard keys (`Tab` / `Esc`).
- [ ] **2.4.1 Bypass Blocks (A):** A visible-on-focus **"Skip to main content"** link is the first focusable element on every page.
- [ ] **2.4.2 Page Titled (A):** Every storefront, collection, product, and checkout step has a unique, descriptive `<title>`.
- [ ] **2.4.3 Focus Order (A):** Tab order follows a logical top-to-bottom, left-to-right flow; opening a modal moves focus inside the modal, and closing returns focus to the trigger button.
- [ ] **2.4.4 Link Purpose (In Context) (A):** Avoid generic `"Click here"` or `"Read more"` links without descriptive `aria-label` or screen-reader-only text (`sr-only`).
- [ ] **2.4.7 Focus Visible (AA):** Every focusable element displays a clear, high-contrast visual focus indicator (`:focus-visible`).
- [ ] **2.4.11 Focus Not Obscured (Minimum) (AA — WCAG 2.2):** Focused elements are not completely hidden behind sticky headers, floating chat widgets, or cookie consent bars.
- [ ] **2.5.3 Label in Name (A):** For controls with visible text labels, the accessible name (`aria-label`) contains the exact visible text string (critical for voice control users).
- [ ] **2.5.7 Dragging Movements (AA — WCAG 2.2):** Any drag-and-drop functionality (e.g., price range sliders, carousels) provides a single-pointer alternative (text inputs or Next/Previous buttons).
- [ ] **2.5.8 Target Size (Minimum) (AA — WCAG 2.2):** Interactive targets (pagination buttons, size selectors, close icons) measure at least **$24 \times 24\text{ CSS pixels}$** or have sufficient spacing from adjacent targets.

### Principle 3: Understandable
- [ ] **3.1.1 Language of Page (A):** HTML root element declares the primary storefront language (e.g., `<html lang="en">`, `<html lang="de">`).
- [ ] **3.1.2 Language of Parts (AA):** Multilingual passages or language-switcher options declare `lang` attributes accurately.
- [ ] **3.2.1 On Focus & 3.2.2 On Input (A):** Changing currency/language dropdowns or radio buttons does not unexpectedly trigger page reloads or context shifts without user confirmation.
- [ ] **3.2.6 Consistent Help (A — WCAG 2.2):** Help links, customer support contact details, and chat triggers appear in the same relative location across pages.
- [ ] **3.3.1 Error Identification (A):** Form validation errors clearly identify the field in error in text and announce via `aria-live="assertive"` or `role="alert"`.
- [ ] **3.3.2 Labels or Instructions (A):** Persistent visible labels and format hints (e.g., `DD/MM/YYYY`) remain visible when users type into fields.
- [ ] **3.3.3 Error Suggestion (AA):** Validation messages provide actionable correction guidance (e.g., *"Enter a valid 6-digit postal code"*).
- [ ] **3.3.7 Redundant Entry (A — WCAG 2.2):** Information entered earlier in a multi-step checkout (e.g., shipping address) is auto-populated or selectable for billing address without re-typing.
- [ ] **3.3.8 Accessible Authentication (Minimum) (AA — WCAG 2.2):** Login and account verification do not rely solely on cognitive function tests (e.g., memorizing passwords without paste support or solving distorted CAPTCHAs); password managers (`paste` enabled) and WebAuthn/OTP alternatives are supported.

### Principle 4: Robust
- [ ] **4.1.2 Name, Role, Value (A):** Custom UI widgets (accordions, tabs, custom dropdowns, cart drawers) expose accurate ARIA roles (`role="dialog"`, `aria-expanded`, `aria-selected`, `aria-controls`).
- [ ] **4.1.3 Status Messages (AA):** Dynamic updates—such as *"Item added to cart"*, *"Promo code applied"*, or search result counts—are announced by NVDA/TalkBack using `role="status"` or `aria-live="polite"` without stealing keyboard focus.

---

## 3. Sample Accessibility Defect Log (Real-World E-Commerce & Publishing Examples)

| Bug ID | Module / Component | WCAG Criterion | Severity | Assistive Tech / Tool | Issue Description & User Impact | Recommended Remediation |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **A11Y-01** | Slide-Out Cart Drawer | **2.1.2** No Keyboard Trap / **2.4.3** Focus Order | **Critical** | Keyboard + NVDA | Clicking "Add to Cart" opens the slide-out drawer visually, but keyboard focus remains behind the backdrop overlay on the main product page. Screen reader users cannot reach the "Checkout" button. | Move programmatic focus to the drawer heading (`tabindex="-1"`) on open, trap `Tab` focus inside the drawer while open, and restore focus to the trigger on `Esc`. |
| **A11Y-02** | Checkout Payment Form | **3.3.1** Error Identification / **4.1.3** Status Messages | **High** | NVDA + Chrome | Submitting an invalid card expiry highlights the border in red and displays inline text, but NVDA remains silent and focus stays on the Submit button. | Associate the error message via `aria-describedby`, set `aria-invalid="true"` on the input, and move focus to the first invalid field on submit. |
| **A11Y-03** | Sticky Cookie Consent Banner | **2.4.11** Focus Not Obscured (AA) | **Medium** | Keyboard (1280x720) | When tabbing backward (`Shift+Tab`) through footer links, the sticky bottom cookie banner completely covers the focused footer links. | Add `scroll-padding-bottom` matching the sticky banner height or place the cookie modal in the initial focus order before page content. |
| **A11Y-04** | Product Variant Swatches | **4.1.2** Name, Role, Value / **1.4.1** Use of Color | **High** | TalkBack + Axe DevTools | Color swatches are coded as clickable `<div>` elements with background colors only. Screen readers announce "clickable" with no color name or selected state. | Implement swatches as native `<input type="radio">` or `<button aria-pressed="true/false">` with descriptive visible/accessible names (e.g., *"Color: Midnight Blue"*). |
| **A11Y-05** | Digital EPUB3 / PDF Publication | **1.3.1** Info and Relationships | **High** | Adobe Acrobat PAC / NVDA | Multi-column scientific tables in archival PDF/EPUB assets lack `<TH>` header tags and `scope` attributes, causing NVDA to read cells linearly without column context. | Tag header rows with `<TH scope="col">` and row headers with `<TH scope="row">` in source XML/InDesign export and verify reading order in PAC. |

---

## 4. Sample VPAT® 2.5 (WCAG 2.2 Edition) — Conformance Summary Template

**Product Name:** Global Digital Storefront & Subscription Portal (v4.2)  
**Evaluation Methods Used:** Manual Keyboard Testing, NVDA 2024.x (Firefox/Chrome), TalkBack (Android), Axe DevTools, Microsoft Accessibility Insights, Color Contrast Analyzer.  

| Criteria | Conformance Level | Remarks and Explanations |
| :--- | :--- | :--- |
| **1.1.1 Non-text Content (Level A)** | **Supports** | All product imagery, promotional graphics, and functional icons include descriptive `alt` text or appropriate ARIA labels. |
| **1.3.1 Info and Relationships (Level A)** | **Partially Supports** | Semantic headings, lists, and form labels are implemented across core flows. *Exception:* Promotional comparison tables on landing pages lack `scope` attributes on row headers (tracked under `A11Y-05`). |
| **1.4.3 Contrast (Minimum) (Level AA)** | **Supports** | All body text, pricing, and navigation elements meet or exceed the 4.5:1 contrast threshold. |
| **2.1.1 Keyboard (Level A)** | **Supports** | All storefront navigation, filtering, cart updates, and checkout steps are fully operable via keyboard interface. |
| **2.4.11 Focus Not Obscured (Level AA)** | **Partially Supports** | Focus remains visible across main content. *Exception:* Sticky promotional footer occasionally overlaps focused links at 200% zoom (`A11Y-03`). |
| **2.5.8 Target Size (Minimum) (Level AA)** | **Supports** | All interactive buttons, pagination controls, and mobile menu triggers meet the $24 \times 24\text{ px}$ minimum target size or spacing requirement. |
| **3.3.7 Redundant Entry (Level A)** | **Supports** | Checkout provides a *"Same as shipping address"* option and retains previously entered user details within the active session. |
| **3.3.8 Accessible Authentication (Level AA)** | **Supports** | Password fields allow paste functionality for password managers and support email OTP login without cognitive puzzles. |
| **4.1.2 Name, Role, Value (Level A)** | **Supports** | Custom accordions, modal dialogs, and navigation menus expose accurate ARIA roles, states, and properties. |

---

## How to Use This Repository
1. Clone or reference this checklist during **Sprint QA**, **UAT**, and **Pre-Release Accessibility Sign-Offs**.
2. Pair automated scans (**Axe DevTools** / **Accessibility Insights**) with **manual keyboard + NVDA/TalkBack** passes—automated tools catch ~30–40% of WCAG issues, while manual assistive technology testing catches the remaining ~60–70%.

---

**Connect with me:** [LinkedIn](https://www.linkedin.com/in/vishal-hole-109993135) | [GitHub](https://github.com/hole1990)