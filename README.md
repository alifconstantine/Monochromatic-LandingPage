# Scribblit - Monochromatic Landing Page with Smooth Scroll Animations

**Scribblit** is a modern, minimalist, and elegant landing page with a monochromatic (black-and-white) design system. It is equipped with ultra-smooth scroll animations, designed to showcase **Scribblit** — a smart productivity application that combines note-taking, idea tracking, and daily planning in one intelligent notebook.

---

## 📋 Table of Contents
1. [About Scribblit](#-about-scribblit)
2. [Key Landing Page Features](#-key-landing-page-features)
3. [Scribblit Application Features](#-scribblit-application-features)
4. [Technology Stack & Dependencies](#-technology-stack--dependencies)
5. [Project Directory Structure](#-project-directory-structure)
6. [Local Installation Guide](#-local-installation-guide)
7. [SEO & Structured Data (Schema.org)](#-seo--structured-data-schemaorg)
8. [License](#-license)

---

## 🗒️ About Scribblit
Scribblit is a smart notebook platform designed to help users capture ideas, take notes, and plan their day in an organized, adaptive manner. It focuses on a clean interface and a distraction-free workflow so that inspiration is captured the moment it strikes.

---

## ✨ Key Landing Page Features

* **Premium Monochromatic Aesthetics**: A clean, high-contrast, black-and-white color palette tailored for a sleek, modern, and professional first impression.
* **Smooth Scrolling (Lenis)**: Integrated with **Lenis** to provide a fluid, premium browsing experience.
* **Interactive Live Editor Toolbar (Hero Section)**: Interactive toolbar controls in the Hero banner that allow visitors to simulate text formatting (Bold, Italic, Underline, Strikethrough, alignment, list-nesting, and Dark/Light theme switching) in real time.
* **Micro-Animations & Transitions (Motion)**: Leverages `motion` (Framer Motion v12) to power scroll-triggered fade-ins, slide-ups, and hover interactions.
* **Fully Responsive Design**: Optimized layout across mobile (Android/iOS), tablet, and desktop screens.
* **SEO & JSON-LD Schemas**: Built-in structured data configurations to maximize visibility on search engines.

---

## 🛠️ Scribblit Application Features (Product Concepts)

1. **Smart Note Capture**: Quickly jot down ideas, tasks, and reminders without losing flow. Users can categorize via tags, folders, or checklist formats.
2. **Adaptive Organization**: Notes adapt to user needs through smart searching, categorization, and cross-linking to establish a comprehensive wiki of connected ideas.
3. **Cross-Platform Sync**: Cloud synchronization ensures seamless transitions between device ecosystems:
   * 📱 Mobile (Android & iOS apps)
   * 💻 Desktop (Windows & Linux native applications)
   * 🌐 Web Client (Loads in under 3 seconds)
4. **AI Capabilities (Notes Preview)**: Quick-access **AI Summary** button to condense extensive notes instantly.

### Pricing Tiers
* **Free ($0/forever)**: For casual note-taking. Offers up to 50 notes, basic search & tagging, single device access, and community support.
* **Pro ($69/year)**: For power users. Offers unlimited notes & notebooks, advanced search & tagging, real-time collaboration, cloud sync across all devices, and priority email support.
* **Vision Pro ($149/year)**: For collaborative teams. Offers everything in Pro plus team dashboards & workspaces, granular admin roles & permissions, a dedicated support manager, and custom API integrations.

---

## 💻 Technology Stack & Dependencies

The project is built on modern front-end foundations:
* **Framework**: [Next.js 16.1.6](https://nextjs.org/) (React 19) utilizing the App Router.
* **Language**: [TypeScript](https://www.typescriptlang.org/) for robust static typing.
* **Styling & UI**:
  * [Tailwind CSS v3/v4](https://tailwindcss.com/) for utility-first layout styling.
  * [Shadcn UI](https://ui.shadcn.com/) (backed by Radix UI primitives) for accessible, themeable UI components.
  * [Lucide React](https://lucide.dev/) for minimalist iconography.
* **Animation Libraries**:
  * [Motion](https://motion.dev/) (Framer Motion) for dynamic interactions.
  * [Lenis](https://lenis.darkroom.engineering/) for inertial smooth scrolling.

---

## 📂 Project Directory Structure

```bash
├── app/                  # Next.js App Router root
│   ├── globals.css       # Core stylesheets & CSS variables for light/dark themes
│   ├── layout.tsx        # Main application layout wrapper
│   ├── page.tsx          # Homepage view (aggregates sections)
│   ├── sitemap.ts        # Dynamic sitemap generation for search indexing
│   └── robots.ts         # Robot rules for search crawlers
├── components/           # Modular web components
│   ├── sections/         # Specific landing page sections
│   │   ├── header.tsx    # Header navigation bar (sticky, blurred-backdrop design)
│   │   ├── hero.tsx      # Landing hero banner with interactive formatting editor
│   │   ├── trust-bar.tsx # Social proof showcase (+100K active users)
│   │   ├── notes-preview.tsx # Mock text editor showing AI summary & saving states
│   │   ├── platforms.tsx # Mobile, desktop, and web support grid cards
│   │   ├── pricing.tsx   # Detailed subscription plans (Free, Pro, Vision Pro)
│   │   ├── cta.tsx       # Primary calls-to-action to download/register
│   │   └── footer.tsx    # Brand links, social media routes, and copyright details
│   ├── ui/               # Reusable atomic UI components (accordion, card, buttons, etc.)
│   ├── smooth-scroll.tsx # Lenis wrapper component for smooth-scroll implementation
│   ├── structured-data.tsx # Schema.org JSON-LD component for rich SEO snippets
│   └── theme-provider.tsx # Next-themes provider
├── hooks/                # Custom React hooks (e.g. use-mobile, use-toast)
├── lib/                  # Utilities (e.g., clsx / tailwind-merge helper)
├── public/               # Static assets (images, graphics, icons)
├── tailwind.config.ts    # Custom configurations for Tailwind styles
├── tsconfig.json         # TypeScript configuration
├── package.json          # Dependency management and build scripts
└── components.json       # Shadcn CLI configurations
```

---

## 🚀 Local Installation Guide

To run this project locally, follow these steps:

### 1. Prerequisites
Ensure you have [Node.js](https://nodejs.org/) (version 18 or above) installed on your machine.

### 2. Clone Repository & Navigate
```bash
git clone <repository-url>
cd monochromatic-landing-page-with-smooth-scroll-animations
```

### 3. Install Dependencies
Using `npm` or `pnpm`:
```bash
npm install
# or
pnpm install
```

### 4. Run Development Server
Start the local server to preview the site:
```bash
npm run dev
# or
pnpm dev
```
Open your browser and navigate to `http://localhost:3000`.

### 5. Compile Production Build
To build and optimize the site for production:
```bash
npm run build
npm run start
```

---

## 🔍 SEO & Structured Data (Schema.org)

SEO best practices are fully integrated using Schema.org JSON-LD markup within [structured-data.tsx](file:///d:/Code/Landing%20Page/monochromatic-landing-page-with-smooth-scroll-animations/components/structured-data.tsx):
* **Organization Schema**: Details about Scribblit as an organization, its logo, date founded, and social links.
* **SoftwareApplication Schema**: Marks the landing page as an active productivity application across multiple platforms with detailed subscription costs.
* **WebSite Schema**: Enhances indexability and site search actions.
* **FAQPage Schema**: Registers commonly asked questions (FAQ) for Google to render as rich search results.

---

## 📄 License
Copyright &copy; 2025 Loopout. All rights reserved. This project was developed as a premium design showcase for monochromatic landing pages with smooth scroll animations.
