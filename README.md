<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:161b22&height=190&section=header&text=PRATHAM%20MALKAN&fontColor=e6edf3&fontSize=44&fontAlignY=40&desc=Full-Stack%20Software%20Engineer%20%E2%80%A2%20FinTech%20Systems%20%26%20Secure%20Web%20Architecture&descColor=8b949e&descSize=15&descAlignY=64" alt="Pratham Malkan" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=17&pause=1200&color=C9D1D9&center=true&vCenter=true&width=720&lines=Production+FinTech+Ledgers+%C2%B7+Row-Level+Security+%C2%B7+Automated+CI;Next.js+16+%C2%B7+TypeScript+%C2%B7+PostgreSQL+%C2%B7+Django+%C2%B7+Flask;Transactional+Concurrency+%C2%B7+OWASP+AppSec+%C2%B7+DPDP+Compliance" alt="typing" />

<br/>

[![Flagship Repo](https://img.shields.io/badge/Flagship_System-NisVoice-1f6feb?style=flat-square&logo=github&logoColor=white)](https://github.com/prathammalkan/NisVoice)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Pratham_Malkan-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pratham-malkan-aa2388376)
[![Email](https://img.shields.io/badge/Email-malkanpratham%40gmail.com-161b22?style=flat-square&logo=gmail&logoColor=white)](mailto:malkanpratham@gmail.com)
[![GitHub Followers](https://img.shields.io/github/followers/prathammalkan?style=flat-square&color=161b22&labelColor=0d1117&logo=github)](https://github.com/prathammalkan?tab=followers)

</div>

<br/>

## Engineering Overview

Full-stack software engineer focused on **security-first web systems, transactional data integrity, and production commerce and finance-tool architectures**. Most flagship repositories below are live in production on Vercel, protected by automated CI pipelines, and hardened with defense-in-depth database, session, and API controls.

```yaml
name:          Pratham Malkan
location:      Gujarat, India
focus:         Full-Stack Software Engineering · Secure Web Systems & Data Integrity
core_stack:    [TypeScript, Next.js 16, React 19, Python, Django 6, Flask, PostgreSQL, Supabase]
verification:  700+ Automated Tests (Node Test Runner, Jest, Vitest, pytest, Django Test, Playwright)
security:      PostgreSQL RLS, Immutable Ledgers, Atomic Locking, HMAC CSRF, Strict CSP, DPDP
availability:  Full-Time Software Engineering Roles (Backend / Full-Stack / Product Security)
```

<br/>

## Production Engineering Portfolio

| System | Architecture & Security Highlights | Verification | Live App | CI |
| :--- | :--- | :--- | :--- | :---: |
| **[NisVoice](https://github.com/prathammalkan/NisVoice)**<br/>`Next.js 16` · `Capacitor 9` · `Supabase` | Offline-first voice and money app for Android, iOS and web: on-device parser, PBKDF2 PIN and biometric lock, AES-256-GCM encrypted backups, end-to-end encrypted sync under forced RLS. | **38** Node tests (6 suites) | — | [![CI](https://github.com/prathammalkan/NisVoice/actions/workflows/ci.yml/badge.svg)](https://github.com/prathammalkan/NisVoice/actions/workflows/ci.yml) |
| **[FireFleet](https://github.com/prathammalkan/FireFLeet)**<br/>`Kotlin` · `Next.js 16` · `Supabase` | Offline-first budget app: native Android (Jetpack Compose, Glance widgets) and web PWA, SQLite sync outbox, Supabase RLS per user. | Jest + Android JUnit suites in CI | [Live ↗](https://fire-f-leet.vercel.app) | [![CI](https://github.com/prathammalkan/FireFLeet/actions/workflows/ci.yml/badge.svg)](https://github.com/prathammalkan/FireFLeet/actions/workflows/ci.yml) |
| **[VELOURA](https://github.com/prathammalkan/VELOURA)**<br/>`Next.js 16` · `Supabase` · `Zustand` | Luxury commerce platform; checkout RPC with row locks recomputes prices and stock server-side, idempotent stock restoration, Redis rate limiting, RLS. | **27** Vitest security tests + lint + build | [Live ↗](https://veloura-orpin-chi.vercel.app) | [![CI](https://github.com/prathammalkan/VELOURA/actions/workflows/ci.yml/badge.svg)](https://github.com/prathammalkan/VELOURA/actions/workflows/ci.yml) |
| **[Stream View](https://github.com/prathammalkan/STREAM_VIEW)**<br/>`React` · `Vite` · `IndexedDB` | Local-first PWA that plays up to 12 YouTube streams in a grid; strict YouTube URL validation, IndexedDB sessions, optional Google sign-in, CSP and HSTS headers. | **92** Vitest tests (6 suites) | [Live ↗](https://stream-view-xi.vercel.app) | [![CI](https://github.com/prathammalkan/STREAM_VIEW/actions/workflows/ci.yml/badge.svg)](https://github.com/prathammalkan/STREAM_VIEW/actions/workflows/ci.yml) |
| **[Fall Split](https://github.com/prathammalkan/Fall-Split)**<br/>`React` · `Vite` · `Supabase` · `Capacitor` | Expense-splitting PWA with Android and iOS shells; integer money math, offline queue and sync, RLS, Edge Functions for account deletion and SSRF-validated Web Push. | **409** Vitest tests + Playwright E2E | [Live ↗](https://fall-split.vercel.app) | [![CI](https://github.com/prathammalkan/Fall-Split/actions/workflows/ci.yml/badge.svg)](https://github.com/prathammalkan/Fall-Split/actions/workflows/ci.yml) |
| **[Gaming Cafe](https://github.com/prathammalkan/GAMING-CAFE)**<br/>`Django 6` · `PostgreSQL` · `WhiteNoise` | Gaming-lounge booking with overlap-safe station slots (overnight wrap), cafeteria cart and orders, audit logging, IP rate limiting, `/health/` probe. | **21** Django tests + `check --deploy` | [Live ↗](https://gamezone-bay-theta.vercel.app) | [![CI](https://github.com/prathammalkan/GAMING-CAFE/actions/workflows/ci.yml/badge.svg)](https://github.com/prathammalkan/GAMING-CAFE/actions/workflows/ci.yml) |
| **[MobStore](https://github.com/prathammalkan/MOB-STORE)**<br/>`Flask` · `PostgreSQL` · `Cloudinary` | Electronics storefront with `SELECT ... FOR UPDATE` stock locks at checkout, HMAC CSRF protection, session rotation, IMEI-linked service requests. | **38** pytest tests + CI gate | [Live ↗](https://mob-store-seven.vercel.app) | [![CI](https://github.com/prathammalkan/MOB-STORE/actions/workflows/ci.yml/badge.svg)](https://github.com/prathammalkan/MOB-STORE/actions/workflows/ci.yml) |

> **Client Production Case Study (Source Private):** **[Floralyn Studio](https://floralyn-nails.vercel.app)** — Appointment booking site and admin portal for a nail-art studio (`Vercel Functions`, `Supabase`, `Resend`).

<br/>

## Core Engineering Stack

<div align="center">

![TypeScript](https://img.shields.io/badge/TypeScript-0d1117?style=for-the-badge&logo=typescript&logoColor=3178c6)
![Next.js](https://img.shields.io/badge/Next.js_16-0d1117?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-0d1117?style=for-the-badge&logo=react&logoColor=61dafb)
![Python](https://img.shields.io/badge/Python_3.12-0d1117?style=for-the-badge&logo=python&logoColor=3776ab)
![Django](https://img.shields.io/badge/Django_6-0d1117?style=for-the-badge&logo=django&logoColor=44b78b)
![Flask](https://img.shields.io/badge/Flask-0d1117?style=for-the-badge&logo=flask&logoColor=white)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0d1117?style=for-the-badge&logo=postgresql&logoColor=4169e1)
![Supabase](https://img.shields.io/badge/Supabase_RLS-0d1117?style=for-the-badge&logo=supabase&logoColor=3ecf8e)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-0d1117?style=for-the-badge&logo=tailwindcss&logoColor=38bdf8)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0d1117?style=for-the-badge&logo=githubactions&logoColor=2088ff)
![Jest](https://img.shields.io/badge/Jest_%26_Vitest-0d1117?style=for-the-badge&logo=jest&logoColor=c21325)
![Vercel](https://img.shields.io/badge/Vercel-0d1117?style=for-the-badge&logo=vercel&logoColor=white)

</div>

<br/>

## Repository Governance & Security Standards

All public showcase repositories adhere to uniform production engineering hygiene:
- **Zero-Secret VCS Policy:** Full commit histories audited; CI pipelines actively block `.env*`, `.sqlite*`, `.db`, `.pem`, and `.key` files on every push and PR.
- **Database & Transaction Safety:** Row-Level Security (`auth.uid()`), locked `SECURITY DEFINER` RPC boundaries, atomic `FOR UPDATE` stock locks, and double-entry accounting invariants.
- **Supply Chain & Disclosure:** Dependabot alerts & automated updates enabled across all flagship repos with documented [`SECURITY.md`](./SECURITY.md) disclosure policies, `MIT` licensing, and least-privilege (`contents: read`) GitHub Actions workflows.

<br/>

## Contribution Activity

<div align="center">

<img src="https://raw.githubusercontent.com/prathammalkan/prathammalkan/output/github-contribution-grid-snake-dark.svg" alt="contribution snake" />

</div>
