<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B0F19,50:312E81,100:38BDF8&height=210&section=header&text=Vrishin%20Ram%20K&fontSize=50&fontColor=FFFFFF&fontAlignY=38&desc=Cybersecurity%20%26%20AI%20Security%20Developer%20Portfolio%20(Next.js%2016)&descAlignY=58&descSize=16" width="100%" alt="Portfolio Banner"/>

<p>
  <strong>A modern, smooth-scrolling developer portfolio for Vrishin Ram K — Cybersecurity Analyst, Blue Teaming Specialist &amp; Full-Stack Engineer — built with Next.js 16, React 19, Framer Motion, and Lenis.</strong>
</p>

<p>
  <a href="https://portfolio-vrishinrams-projects.vercel.app"><img src="https://img.shields.io/badge/Live%20Site-portfolio--vrishinrams--projects.vercel.app-00D4AA?style=for-the-badge&logo=vercel&logoColor=black" alt="Live Demo"/></a>
  <img src="https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 16"/>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19"/>
  <img src="https://img.shields.io/badge/Motion-Framer%20%2B%20Lenis-38BDF8?style=for-the-badge" alt="Framer Motion and Lenis"/>
</p>

<p>
  <a href="#-overview">Overview</a> &bull;
  <a href="#-sections--features">Features</a> &bull;
  <a href="#-architecture">Architecture</a> &bull;
  <a href="#-tech-stack">Tech Stack</a> &bull;
  <a href="#-quick-start">Quick Start</a> &bull;
  <a href="#-project-structure">Structure</a>
</p>

</div>

---

## 🎯 Overview

Designed as a calm, glassmorphic **SOC cockpit**, this Next.js 16 App Router portfolio presents Vrishin Ram K's cybersecurity engineering work, internships, certifications, technical writeups, and interactive scrollytelling visuals with custom **Outfit + Inter** typography and a high-contrast deep blue-black palette (`#050712`).

---

## ✨ Sections &amp; Features

| Section | Component | Highlights |
| :--- | :--- | :--- |
| **Scroll Progress &amp; Smooth Scroll** | `ScrollProgress.tsx`, `SmoothScrollProvider.tsx` | Fluid `Lenis` scrolling with real-time progress indicator |
| **Scrollytelling Hero** | `HeroSection.tsx`, `ImageSequenceCanvas.tsx` | Canvas-driven frame sequence animation (`public/sequence/`) |
| **About &amp; Experience** | `AboutSection.tsx`, `ExperienceSection.tsx` | Background, cybersecurity focus &amp; internship timeline |
| **Featured Projects** | `ProjectsSection.tsx` | Showcase of AI security, SOC automation &amp; full-stack engineering tools |
| **Certifications &amp; Skills** | `CertificationsSection.tsx`, `SkillsSection.tsx` | Security credentials, frameworks &amp; technical stack |
| **Contact** | `ContactSection.tsx` | Direct outreach links &amp; availability |

> [!NOTE]
> The repository also documents the engineering journey and design system in [`CAPSTONE_WRITEUP.md`](CAPSTONE_WRITEUP.md), [`CAPSTONE_BUILD_STORY.md`](CAPSTONE_BUILD_STORY.md), and [`identity_kit.md`](identity_kit.md).

---

## 🏗️ Architecture

```mermaid
flowchart LR
    LAY["layout.tsx (Outfit + Inter + Lenis)"] --> PAGE["page.tsx"]
    PAGE --> HERO["HeroSection + ImageSequenceCanvas"]
    PAGE --> SECT["About · Experience · Projects · Certs · Skills · Contact"]
    HERO & SECT --> MOTION["Framer Motion + CSS Modules"]
```

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Framework** | Next.js `16.2.1` (App Router), React `19.2.4`, TypeScript 5 |
| **Animation &amp; Scrolling** | Framer Motion `12`, Lenis `1.3` smooth scroll, HTML5 Canvas frame sequence |
| **Styling &amp; Fonts** | CSS Modules, Google Fonts (`Outfit`, `Inter`), dark SOC theme (`#050712`) |
| **Hosting** | Vercel (`vercel.json`) |

---

## 🚀 Quick Start

```bash
# 1. Clone & install
git clone https://github.com/Vrishinram/portfolio.git
cd portfolio
npm install

# 2. Run dev server (http://localhost:3000)
npm run dev

# 3. Production build
npm run build
npm start
```

---

## 📁 Project Structure

```text
portfolio/
├── public/
│   ├── sequence/          # Scrollytelling PNG frame sequence
│   ├── universe.jpg       # Visual background asset
│   └── flyrank-wordmark.svg
├── src/
│   ├── app/               # App Router layout, global styles & main page
│   └── components/        # Hero, ImageSequenceCanvas, About, Experience, Projects, Certs, Skills, Contact, Lenis & ScrollProgress
├── CAPSTONE_WRITEUP.md    # Technical build write-up (Cybersicker integration)
├── identity_kit.md        # Typography, color palette & style tokens
├── package.json
└── vercel.json
```

---

<div align="center">

<p><strong>Built with ✨ by Vrishin Ram K</strong></p>

<p>
  <a href="https://github.com/Vrishinram"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  <a href="https://linkedin.com/in/vrishin-ram-k"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://portfolio-vrishinrams-projects.vercel.app"><img src="https://img.shields.io/badge/Portfolio-00D4AA?style=for-the-badge&logo=googlechrome&logoColor=black" alt="Portfolio"/></a>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B0F19,50:312E81,100:38BDF8&height=90&section=footer" width="100%" alt="Footer Wave"/>

</div>
