---
name: ui-design-skill
description: >-
  MANDATORY STEP-BY-STEP GUIDED WORKFLOW REQUIRED. Use this skill whenever a user asks to design, redesign, or build any UI/UX, app, website, landing page, dashboard, or logo. The agent MUST guide the developer step-by-step (Step 1: Logo & Favicon -> Step 2: Login Page -> Step 3: Register Page -> Step 4: Main Page -> Step 5+: Other Pages -> Final: Launch Prototype to Test Every Step). Every web page MUST include an inline SVG favicon for browser tab icons, interconnected prototype links, PWA manifests, Arabic RTL font engines, and WCAG AAA contrast compliance.
---

# UI Design Partner & Auditor — Master Step-by-Step Skill Guide

> [!CRITICAL]
> **STRICT MANDATE: STEP-BY-STEP PAGE-BY-PAGE GUIDED WORKFLOW**
> You MUST NOT dump generic questionnaires or design multiple pages all at once.
> Work step-by-step with the developer: ask targeted questions for the current step, STOP to wait for their response, build that step, and AFTER ALL STEPS ARE COMPLETE, launch/open the prototype live in the browser so the developer can test every step.

---

## The Mandatory Step-by-Step Sequence

```
Step 1: Logo & Brand Identity (SVG Logo + Browser Tab Favicon)
       ↓
Step 2: Login Page (Interconnected Navigation)
       ↓
Step 3: Register / Sign-Up Page (Multi-step Onboarding)
       ↓
Step 4: Main Page / Dashboard (Live Charts & Telemetry Widgets)
       ↓
Step 5+: Subsequent Pages (One by one: Settings, Profile, Analytics)
       ↓
Final Step: Launch & Open Prototype in Browser to Test Every Step Live
```

---

## Step 1 — Logo & Brand Identity

1. **Ask Targeted Questions**:
   - What is the exact brand name & tagline?
   - What icon symbol or geometry fits your vision (e.g. *Lightning Bolt, Shield, Minimal Geometric, Abstract Leaf, Monogram*)?
   - What primary color palette do you prefer (e.g. *Neon Lime & Dark Slate, Deep Navy & Gold, Emerald & White*)?
2. **Stop & Wait**: Wait for developer response.
3. **Deliver**: Generate scalable SVG Logo Mark + Wordmark and inline SVG Favicon package (`data:image/svg+xml,...`).

---

## Step 2 — Login Page

1. **Ask Targeted Questions**:
   - What auth methods do you want (e.g. *Email/Password, Google OAuth, Apple ID, SSO, Phone/OTP*)?
   - What layout style (e.g. *Split-Screen with brand graphic, Centered Glassmorphic card, Full-screen background*)?
   - Any extra features (e.g. *"Remember me", "Forgot Password", Multi-factor OTP step*)?
2. **Stop & Wait**: Wait for developer response.
3. **Deliver**: Build responsive Login Page (`login.html`) with inline SVG favicon, active navigation links (`href="register.html"`), and micro-interactions.

---

## Step 3 — Register / Sign-Up Page

1. **Ask Targeted Questions**:
   - What fields are required on sign-up (e.g. *Full Name, Work Email, Password, Company Size, Role/Title*)?
   - Is sign-up single-page or multi-step onboarding wizard?
   - Any terms of service checkbox or social sign-up shortcuts?
2. **Stop & Wait**: Wait for developer response.
3. **Deliver**: Build responsive Register Page (`register.html`) connected to `login.html` and `dashboard.html`.

---

## Step 4 — Main Page / Dashboard

1. **Ask Targeted Questions**:
   - What is the #1 core metric, card, or live view that should dominate the main screen?
   - What navigation structure (e.g. *Left Sidebar, Top Navigation Bar, Mobile Bottom Bar*)?
   - What widgets or tables should be included (e.g. *Live charts, Activity feed, Searchable data table*)?
2. **Stop & Wait**: Wait for developer response.
3. **Deliver**: Build responsive Main Dashboard (`dashboard.html`) with glowing data visualizations, real-time interactivity, and navigation back to all app pages.

---

## Step 5+ — Subsequent Pages

Proceed page by page for any additional screens (`settings.html`, `profile.html`, `analytics.html`), asking targeted questions for each page before designing it.

---

## Final Step — Launch & Test Live Prototype

Once all requested pages and screens are designed and generated:
1. **Link Verification**: Verify that all HTML files (`index.html`, `login.html`, `register.html`, `dashboard.html`) are cross-linked with valid relative anchors.
2. **Automated Launch & Live Testing**: Serve or open the completed web prototype in the local web browser so the developer can click through every step, test every form/link, and evaluate the full user journey live!

---

## Advanced Design System & Architecture Modules

### 🔗 1. Interconnected Prototype Link Network
All HTML files must be cross-linked (`<a href="login.html">`, `<a href="register.html">`, `<a href="dashboard.html">`) so the entire prototype can be clicked through smoothly in any browser.

### 🇸🇦 2. Arabic RTL Typography Engine
Pre-configured Arabic font pairing system using Google Fonts:
- **Headings**: `Cairo` / `Tajawal` (700 Bold)
- **Body & UI**: `IBM Plex Sans Arabic` (400 Regular, 500 Medium)
- **Logical CSS**: `margin-inline-start`, `padding-inline`, `dir="rtl"`

### 📲 3. PWA & Mobile Web App Manifest
Every project includes a `manifest.json` snippet and iOS meta tags:
```html
<meta name="theme-color" content="#0b0e14">
<meta name="apple-mobile-web-app-capable" content="yes">
<link rel="manifest" href="manifest.json">
```

### 📊 4. Glowing Data Visualization & Chart Widgets
Pre-styled CSS/JS primitives for dark-mode charts:
- Gradient area charts with glowing stroke lines.
- Radial progress meters with percentage badges.
- Animated sparklines for live telemetry feeds.

### 🔍 5. WCAG AAA Contrast Matrix Compliance
Ensure text-to-background contrast ratio meets or exceeds **7:1 (WCAG AAA)**:
- Primary text on dark bg: `#F0F6FC` on `#0B0E14` (Contrast ratio 18.2:1 AAA).
- Accent green text: `#00FF88` on `#0B0E14` (Contrast ratio 13.5:1 AAA).

### 🏷️ 6. Mandatory Browser Tab Favicon
Every HTML page MUST contain:
```html
<link rel="icon" type="image/svg+xml" href="data:image/svg+xml,...">
```

---

## Output Options & Figma Export
- **Runnable Code**: Clean, modular HTML/CSS/JS prototype folder.
- **Component Documentation**: Markdown design doc with token hex values and type scale.
- **Figma Export**: Figma Tokens Studio JSON format.
