<div align="center">

<img src="src/assets/voltera-logo.png" alt="GreenPulse" width="110">

# GreenPulse

### Sustainable datacenter intelligence

Energy, carbon impact, SRE health and idle infrastructure in one operational dashboard.
A product and UX prototype for teams that want to see what their datacenter consumes, and what it wastes.

[![Live demo](https://img.shields.io/badge/live%20demo-greenpulse--pi.vercel.app-16A34A?style=for-the-badge&logo=vercel&logoColor=white)](https://greenpulse-pi.vercel.app)
[![Website](https://img.shields.io/badge/n3xus.dev-0B1220?style=for-the-badge&logo=googlechrome&logoColor=14B8A6)](https://n3xus.dev)
[![License](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)](LICENSE)

[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)](package.json)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)](tsconfig.json)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)](vite.config.ts)
[![Tailwind](https://img.shields.io/badge/Tailwind-shadcn%2Fui-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](tailwind.config.ts)
[![i18n](https://img.shields.io/badge/i18n-PT%20%C2%B7%20EN-111827?style=flat-square)](src/locales)
[![CI](https://github.com/Samurai33/GreenPulse/actions/workflows/ci.yml/badge.svg)](https://github.com/Samurai33/GreenPulse/actions/workflows/ci.yml)
[![Security](https://img.shields.io/badge/security-policy-111827?style=flat-square)](SECURITY.md)

</div>

---

## Table of Contents

- [Overview](#overview)
- [What it shows](#what-it-shows)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Quickstart](#quickstart)
- [Repository structure](#repository-structure)
- [Scope and limits](#scope-and-limits)
- [Current status](#current-status)

---

## Overview

**GreenPulse** brings energy, carbon, SRE and capacity signals into a single interface, so an operator can
answer three questions quickly: *is the system healthy, what is it costing the planet, and what is sitting idle?*

It is built for:

- datacenter and homelab operators exploring energy-aware operations;
- SRE teams that want golden signals next to power and carbon data;
- product teams prototyping a sustainability dashboard before building the backend.

> **Demo data.** The public app runs on simulated datasets in [`public/data`](public/data). Metrics, carbon
> estimates and marketplace values are illustrative and have no commercial or regulatory validity.

---

## What it shows

| Page | Highlights |
|---|---|
| **Dashboard** | KPIs for consumption, generation, efficiency and active alerts |
| **Energy** | Generation vs. consumption time series and efficiency trends |
| **Health** | Golden signals (latency, traffic, errors, saturation) and hardware health |
| **Resources** | Idle CPU, GPU and storage, with a marketplace simulation for spare capacity |
| **Reports** | CSV / JSON exports and PDF-oriented summaries |

Light and dark themes, responsive layout, Portuguese and English UI.

---

## Screenshots

<p align="center">
  <img src="src/assets/exemple1.png" alt="Operational overview" width="47%">
  <img src="src/assets/exemple2.png" alt="Energy monitoring" width="47%">
</p>
<p align="center">
  <img src="src/assets/exemple3.png" alt="Resource marketplace" width="47%">
  <img src="src/assets/exemple4.png" alt="Server health" width="47%">
</p>

---

## Architecture

```mermaid
flowchart LR
  DATA["public/data/*.json<br/>energy · SRE · alerts · marketplace"] --> Q["fetch per page"]
  Q --> KPI["lib/kpis.ts<br/>derived indicators"]
  KPI --> UI["Pages<br/>Dashboard · Energy · Health · Resources · Reports"]
  UI --> CH["Recharts"]
  I18N["i18next<br/>PT · EN"] --> UI
```

A real deployment would replace the static JSON with authenticated ingestion (Prometheus, BMC/IPMI, PDU and
utility APIs) behind the same page-level data loading.

---

## Quickstart

Requires Node.js 22.

```bash
git clone https://github.com/Samurai33/GreenPulse.git
cd GreenPulse
npm install
npm run dev
```

Quality checks:

```bash
npm run lint
npm run build
```

---

## Repository structure

| Path | What it is |
|---|---|
| `src/pages/` | Dashboard, Energy (`Energia`), Health (`Saude`), Resources (`Recursos`), Reports (`Relatorios`) |
| `src/components/` | UI built on shadcn/ui, including KPI cards |
| `src/lib/kpis.ts` | KPI calculations from the raw datasets |
| `src/locales/` | Portuguese and English strings |
| `public/data/` | Simulated datasets used by the demo |
| `vercel.json` | Static hosting config for the live demo |

---

## Scope and limits

Production use would need authenticated data ingestion, persistent storage, tenant isolation, observability,
tested alert delivery and validated carbon-accounting rules. None of that is in this repository yet.

Related: [VoltEra](https://github.com/Samurai33/voltera), the product dossier this dashboard visualizes, and
[n3xus-lab-observability](https://github.com/Samurai33/n3xus-lab-observability), a real monitoring stack.

---

## Current status

| | |
|---|---|
| **Stage** | Product and UX prototype, live demo |
| **Data** | Simulated |
| **Checks** | Lint and build on every push |
| **Not included** | Backend, authentication, real telemetry |

---

<div align="center">

**Need something built, secured or kept online?** → [samurai@n3xus.dev](mailto:samurai@n3xus.dev) · [n3xus.dev](https://n3xus.dev)

MIT © Thiago "Samurai" Rangel · [N3XUS](https://n3xus.dev)

</div>
