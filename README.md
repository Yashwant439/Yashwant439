<!-- ═══════════════════════════════  HERO  ═══════════════════════════════ -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&section=header&height=230&color=0:0891B2,100:7C3AED&text=Yashwant%20Kumar%20Singh&fontColor=F0F6FC&fontSize=46&fontAlignY=36&desc=Full-Stack%20Developer%20%C2%B7%20Backend%20%C2%B7%20Applied%20ML&descSize=17&descAlignY=56&animation=fadeIn" width="100%" alt="Yashwant Kumar Singh — Full-Stack Developer, Backend, Applied ML" />

<a href="https://yashwant439-portfolio.vercel.app/">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=19&duration=3200&pause=900&color=22D3EE&center=true&vCenter=true&width=640&height=42&lines=Full-stack+apps+with+React%2C+Node.js+%26+MongoDB;Python+ML+models+wired+into+real+web+products;IPsec+VPN+analyzer+for+Smart+India+Hackathon+2026;B.Tech+CSE+%40+DSEU%2C+New+Delhi;Open+to+SDE+%26+AI%2FML+internships" alt="Typing intro" />
</a>

<br/>

<a href="https://yashwant439-portfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-%E2%86%97-22D3EE?style=for-the-badge&labelColor=0D1117" alt="Portfolio" /></a>
<a href="https://linkedin.com/in/yashwantkumarsingh"><img src="https://img.shields.io/badge/LinkedIn-%E2%86%97-22D3EE?style=for-the-badge&labelColor=0D1117" alt="LinkedIn" /></a>
<a href="mailto:yashwantkumarsingh439@gmail.com"><img src="https://img.shields.io/badge/Email-%E2%86%97-22D3EE?style=for-the-badge&labelColor=0D1117" alt="Email" /></a>

<br/>

<img src="https://img.shields.io/badge/B.Tech%20CSE-DSEU%20%C2%B7%202024--2028-8B5CF6?style=flat-square&labelColor=161B22" alt="B.Tech CSE, DSEU 2024-2028" />
<img src="https://img.shields.io/badge/Based%20in-New%20Delhi%2C%20India-8B5CF6?style=flat-square&labelColor=161B22" alt="New Delhi, India" />
<img src="https://img.shields.io/badge/Status-Open%20to%20internships-22C55E?style=flat-square&labelColor=161B22" alt="Open to internships" />

</div>

<br/>

## About

I'm a third-year **Computer Science & Engineering** student at **Delhi Skill and Entrepreneurship University (DSEU)**, New Delhi. I learn by building complete applications, from the database schema to a deployed URL.

The work I enjoy most sits where **backend engineering meets machine learning**: training a model in Python, serving it behind an API, wiring it into a real product with authentication and data, and making sure the product still behaves when that model is slow or offline. For **Smart India Hackathon 2026**, I applied the same approach to network security as part of a team building an ML-assisted IPsec VPN analyzer.

```text
focus      →  full-stack web · backend engineering · applied AI/ML
building   →  role-based apps, ML microservices, payment & auth flows, security tooling
stack      →  MongoDB · Express · React · Node.js  +  Python · FastAPI · scikit-learn
seeking    →  SDE / Full-Stack / AI-ML internships · collaboration
```

<br/>

## Featured Projects

<!-- ─────────────────────────────  PROJECT 01  ───────────────────────────── -->

### `01` &nbsp;Diabetes Patient Management System

**Full-Stack · AI/ML · Healthcare.** A role-based platform where doctors log patient visits and get ML-backed diabetes risk estimates and medicine suggestions, while patients see their own trends and talk to a guard-railed AI assistant.

<a href="https://diabetespredictions-vert.vercel.app/"><img src="https://img.shields.io/badge/Live%20Demo-%E2%86%97-22D3EE?style=for-the-badge&labelColor=0D1117" alt="Live demo" /></a>
<a href="https://github.com/Yashwant439/diabetesprediction"><img src="https://img.shields.io/badge/Source-GitHub-8B5CF6?style=for-the-badge&labelColor=0D1117&logo=github&logoColor=F0F6FC" alt="Source code" /></a>

**The problem.** In a busy outpatient clinic, a patient's history is spread across visits and early risk signals are easy to miss. Patients, in turn, find probabilistic risk hard to understand. This project turns routine visit data (age, BMI, HbA1c, blood glucose, comorbidities, smoking history) into a risk estimate the doctor can act on and a simpler summary the patient can follow.

**Architecture.** Three independently deployed services: a React frontend, a Node/Express API, and two Python FastAPI model services.

<p align="center"><img src="assets/diagrams/diabetes-architecture.svg" width="680" alt="Architecture: React SPA calls the Express API (REST + JWT), which uses MongoDB and calls two FastAPI ML services with timeout and retry; the ML service also calls Groq Llama 3.1 for the assistant" /></p>

**Engineering highlights**

- **Two ML microservices.** A scikit-learn Logistic Regression pipeline (median / most-frequent imputation, one-hot encoding, balanced class weights) returns a risk probability. A Random Forest model trained on 36 patient features suggests a medicine and dosage, with per-prediction confidence scores.
- **Resilient service calls.** The Express API calls both model services with configurable timeouts and retry with backoff, so a cold-starting model service doesn't break the doctor's workflow.
- **Role-based access.** JWT auth with bcrypt password hashing and a `requireRole` middleware separating Doctor and Patient routes. Doctors create patients, and the system issues each patient a generated ID and one-time password.
- **Layered backend.** Routes → validators (`express-validator`) → controllers → services → Mongoose models, with centralised error handling and Helmet security headers.
- **Longitudinal dashboards.** Chart.js visualisations of HbA1c and glucose trends, a risk gauge, and full visit history for both roles.
- **Guard-railed LLM assistant.** The patient chat sends the prediction context to Llama 3.1 through Groq, with a system prompt that forbids diagnosis, prescriptions and emergency advice.

**Stack:** `React 18` `React Router` `Chart.js` `Framer Motion` `Bootstrap` · `Node.js` `Express` `MongoDB` `Mongoose` `JWT` · `Python` `FastAPI` `scikit-learn` `pandas` · `Groq API` · `Vercel` `Railway`

> [!NOTE]
> This is a software engineering project, not a clinically validated diagnostic tool. Its predictions are meant to demonstrate ML integration and should not be used for medical decisions.

<br/>

<!-- ─────────────────────────────  PROJECT 02  ───────────────────────────── -->

### `02` &nbsp;IPsec VPN Analyzer: Smart India Hackathon 2026

**Network Security · ML · Team project.** A local-first workstation that takes an IPsec packet capture and separates what the packets *prove*, what ML models *estimate*, and what remains *unknown*. It then scores the tunnel's cryptographic posture and generates audit reports. Built for NTRO problem statement **PS 26160**.

<a href="https://github.com/Prayas536/sih-ipsec"><img src="https://img.shields.io/badge/Source-GitHub-8B5CF6?style=for-the-badge&labelColor=0D1117&logo=github&logoColor=F0F6FC" alt="Source code" /></a>
<a href="https://github.com/Prayas536/sih-ipsec/tree/main/demo"><img src="https://img.shields.io/badge/Demo%20%26%20Sample%20Reports-%E2%86%97-22D3EE?style=for-the-badge&labelColor=0D1117" alt="Demo and sample reports" /></a>

<img src="https://raw.githubusercontent.com/Prayas536/sih-ipsec/main/demo/dark-analysis-preview.png" width="100%" alt="IPsec analyzer dashboard: evidence-adjusted score, negotiated suite, inferred workload and threat matrix" />

**The problem.** An IPsec tunnel can report "connected" while it negotiates weak cryptography such as 3DES, 1024-bit Diffie-Hellman or no Perfect Forward Secrecy. And because ESP encrypts the payload, normal deep packet inspection can't see what traffic runs inside. Analysts end up reconstructing each capture by hand, and it's easy to blur what was observed with what was guessed.

**How it works**

<p align="center"><img src="assets/diagrams/ipsec-analyzer-architecture.svg" width="500" alt="Architecture: PCAP goes to the React + TypeScript dashboard, which decodes via the Scapy service, then the feature extractor and four Random Forest models; the dashboard and gateway agent send data to the Analysis API, which calls a constrained Groq LLM" /></p>

**Engineering highlights**

- **Evidence hierarchy.** Every field carries its source (`PCAP_OBSERVED > GATEWAY_TELEMETRY > ML_INFERENCE > UNKNOWN`). A model prediction can never overwrite an observed value, and an unknown transform can never pass a security check.
- **Deterministic security scoring.** A 0–100 rule engine flags legacy IKEv1, 64-bit block ciphers (Sweet32, CVE-2016-2183) and weak DH groups (Logjam, CVE-2015-4000), with a remediation for each finding. Evidence coverage is reported separately from risk.
- **Crypto-parameter models trained on verified lab data.** Labelled captures come from a two-VM strongSwan testbed, and a run is kept only if both peers negotiated exactly the requested settings. On a held-out set of 31 captures: hash 100%, PFS 96.8%, DH group 93.5%, cipher 61.3%. These are small, controlled-lab results and are presented as estimates, not proof.
- **Encrypted-traffic workload classifier.** Built on 455 labelled flows across 7 classes (Email, File Transfer, ICMP, Video, VoIP, Web, WhatsApp). It uses 11 flow-shape features such as packet sizes, timing, rate and symmetry, and runs in the browser without decrypting anything.
- **Guard-railed AI reports.** Executive and technical reports export as Markdown, JSON and PDF. Optional LLM prose receives only minimised facts (no IPs, SPIs or identities), and its output is schema-validated so it cannot add, remove or change findings.
- **Local-first services.** Docker Compose runs the frontend, Scapy service and API on localhost. Agent ingestion uses bearer tokens with constant-time comparison, request-size limits and endpoint pseudonymisation, and the Python services have their own test suites.

**My role:** integrated the ML PCAP-analysis pipeline into the dashboard, built the AI-assisted security reporting workstation, worked on the security assessment view and report generation, created the labelled workload dataset and synthetic workload test PCAPs (Scapy), and prepared the SIH presentation.

**Stack:** `React 19` `TypeScript` `Vite` `Tailwind CSS` · `Python` `Scapy` `scikit-learn` `pandas` · `SQLite` · `Groq API` `jsPDF` · `Docker Compose` `strongSwan`

<br/>

<!-- ─────────────────────────────  PROJECT 03  ───────────────────────────── -->

### `03` &nbsp;Wanderlust: Travel Stays Platform

**Full-Stack · Backend · Payments.** A server-rendered booking platform where users list stays, pin them on a map, review them, save favourites, and book with real payment verification.

<a href="https://wanderlust-we5p.onrender.com/listings"><img src="https://img.shields.io/badge/Live%20Demo-%E2%86%97-22D3EE?style=for-the-badge&labelColor=0D1117" alt="Live demo" /></a>
<a href="https://github.com/Yashwant439/Major_Project/tree/main/Airbnb"><img src="https://img.shields.io/badge/Source-GitHub-8B5CF6?style=for-the-badge&labelColor=0D1117&logo=github&logoColor=F0F6FC" alt="Source code" /></a>

**The problem.** A listings app becomes a real product once money and identity are involved: who can edit what, whether a payment actually happened, and what to do when it fails halfway. Wanderlust is built around getting those parts right.

**Booking & payment flow**

<p align="center"><img src="assets/diagrams/wanderlust-booking-flow.svg" width="100%" alt="Booking flow: guest books dates, server validates and computes price, saves a pending booking, creates a Razorpay order, verifies the payment signature, marks the booking paid and emails a confirmation" /></p>

**Engineering highlights**

- **MVC on Express 5.** Separate routes, controllers and Mongoose models for listings, reviews, bookings, wishlists, auth and a user dashboard.
- **Authentication.** Passport.js with a local strategy (`passport-local-mongoose`) and Google OAuth 2.0. Sessions are persisted in MongoDB via `connect-mongo` with `httpOnly` cookies, and ownership middleware ensures only a listing's owner or a review's author can modify it.
- **Payments done carefully.** Prices are computed server-side, a pending booking is cleaned up if order creation fails, and every Razorpay callback is checked for ownership, order match and a valid HMAC signature before the booking is confirmed.
- **Maps & media.** Locations are geocoded through OpenStreetMap Nominatim into GeoJSON points (with a `2dsphere` index) and rendered with Leaflet. Images are uploaded through Multer straight to Cloudinary.
- **Hardening.** Joi schema validation, a Helmet Content-Security-Policy, and a custom NoSQL-injection sanitiser written to work with Express 5's read-only `req.query`.
- **Tested.** Unit tests on Node's built-in `assert` cover the payment utilities, booking and listing controllers, and middleware.

**Stack:** `Node.js` `Express 5` `MongoDB` `Mongoose` `EJS` `Bootstrap` · `Passport.js` `Google OAuth` · `Razorpay` `Cloudinary` `Leaflet` `Nodemailer` `Joi` `Helmet` · `Render`

<br/>

<!-- ─────────────────────────────  PROJECT 04  ───────────────────────────── -->

### `04` &nbsp;Developer Portfolio

**Frontend · Personal brand.** My portfolio site, server-rendered with Express and EJS, with a working contact form and a small built-in AI assistant.

<a href="https://yashwant439-portfolio.vercel.app/"><img src="https://img.shields.io/badge/Live%20Site-%E2%86%97-22D3EE?style=for-the-badge&labelColor=0D1117" alt="Live site" /></a>
<a href="https://github.com/Yashwant439/Major_Project/tree/main/Portfolio"><img src="https://img.shields.io/badge/Source-GitHub-8B5CF6?style=for-the-badge&labelColor=0D1117&logo=github&logoColor=F0F6FC" alt="Source code" /></a>

- **Responsive single-page layout** in hand-written HTML & CSS, with a terminal-style hero and sections for skills, projects, GitHub and contact.
- **Contact form that actually sends mail** through Nodemailer, with server-side validation, flash messages and rate limiting against spam.
- **YAVIS, an AI chat assistant** that answers visitors' questions through the Groq API on a rate-limited endpoint.
- **Built for discovery:** meta, Open Graph and Twitter Card tags, `sitemap.xml`, `robots.txt`, and gzip compression. Deployed on Vercel.

**Stack:** `HTML` `CSS` `JavaScript` · `Node.js` `Express 5` `EJS` · `Nodemailer` `express-rate-limit` · `Groq API` · `Vercel`

<br/>

### More builds

| Project | What it is | Built with | Links |
|:--|:--|:--|:--|
| **CVWizaard** | Resume builder with live preview, layout and colour-theme options | React 19 · Vite · Tailwind CSS · Material UI · Framer Motion | [Live](https://cvwizaard.netlify.app/) · [Code](https://github.com/Yashwant439/Major_Project/tree/main/ResumeBuilder) |
| **SkyCast** | Weather app built on the OpenWeatherMap API | React 19 · Vite | [Live](https://skycast-iyab.onrender.com/) · [Code](https://github.com/Yashwant439/Major_Project/tree/main/WeatherApp) |

<br/>

## Tech Stack

| Area | Tools |
|:--|:--|
| **Languages** | <img src="https://skillicons.dev/icons?i=c,cpp,java,py,js,ts,html,css&theme=dark" height="38" alt="C, C++, Java, Python, JavaScript, TypeScript, HTML, CSS" /> |
| **Frontend** | <img src="https://skillicons.dev/icons?i=react,tailwind,bootstrap,vite&theme=dark" height="38" alt="React, Tailwind CSS, Bootstrap, Vite" /><br/>`EJS` `Chart.js` `Framer Motion` `Material UI` |
| **Backend** | <img src="https://skillicons.dev/icons?i=nodejs,express,fastapi&theme=dark" height="38" alt="Node.js, Express, FastAPI" /><br/>`REST APIs` `JWT` `Passport.js` `OAuth 2.0` |
| **Databases** | <img src="https://skillicons.dev/icons?i=mongodb&theme=dark" height="38" alt="MongoDB" /><br/>`Mongoose` `SQL` |
| **AI / ML** | <img src="https://skillicons.dev/icons?i=py,sklearn&theme=dark" height="38" alt="Python, scikit-learn" /><br/>`pandas` `Logistic Regression` `Random Forest` `LLM APIs (Groq)` |
| **Network Security** | `Scapy` `PCAP analysis` `IPsec (IKEv2 / ESP)` `strongSwan` |
| **Tools & Deploy** | <img src="https://skillicons.dev/icons?i=git,github,vscode,linux,vercel,netlify&theme=dark" height="38" alt="Git, GitHub, VS Code, Linux, Vercel, Netlify" /><br/>`Render` `Railway` `Nodemon` `Hoppscotch` `Unix CLI` |

<br/>

## Where I'm Focused

- **Applied ML inside products.** Serving trained models behind APIs and integrating them into full-stack apps, as in the diabetes platform's two FastAPI services and the SIH analyzer's crypto-parameter models.
- **Backend fundamentals.** Auth and access control, input validation, payment verification, failure handling and tests.
- **Next step.** An internship where I can do this on a real team, in full-stack, backend or AI/ML.

<br/>

## GitHub Activity

<div align="center">

<img src="https://streak-stats.demolab.com?user=Yashwant439&theme=dark&hide_border=true&background=0D1117&stroke=30363D&ring=22D3EE&fire=8B5CF6&currStreakNum=F0F6FC&currStreakLabel=22D3EE&sideNums=F0F6FC&sideLabels=8B949E&dates=8B949E" width="70%" alt="GitHub streak stats" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Yashwant439/Yashwant439/output/contribution-graph-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Yashwant439/Yashwant439/output/contribution-graph-light.svg" />
  <img src="https://raw.githubusercontent.com/Yashwant439/Yashwant439/output/contribution-graph-dark.svg" width="100%" alt="Contribution graph" />
</picture>

</div>

<br/>

## Connect

<div align="center">

I'm looking for **internships in full-stack, backend or AI/ML engineering** and I'm happy to collaborate on projects.<br/>
The fastest way to reach me is email.

<br/>

<a href="https://yashwant439-portfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-yashwant439--portfolio.vercel.app-22D3EE?style=for-the-badge&labelColor=0D1117" alt="Portfolio" /></a>
<a href="https://linkedin.com/in/yashwantkumarsingh"><img src="https://img.shields.io/badge/LinkedIn-yashwantkumarsingh-22D3EE?style=for-the-badge&labelColor=0D1117" alt="LinkedIn" /></a>
<a href="mailto:yashwantkumarsingh439@gmail.com"><img src="https://img.shields.io/badge/Email-yashwantkumarsingh439%40gmail.com-8B5CF6?style=for-the-badge&labelColor=0D1117&logo=gmail&logoColor=F0F6FC" alt="Email" /></a>
<a href="https://github.com/Yashwant439"><img src="https://img.shields.io/badge/GitHub-Yashwant439-8B5CF6?style=for-the-badge&labelColor=0D1117&logo=github&logoColor=F0F6FC" alt="GitHub" /></a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=110&color=0:7C3AED,100:0891B2" width="100%" alt="" />

</div>
