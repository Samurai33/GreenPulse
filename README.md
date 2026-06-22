<div align="center">

<img src="src/assets/voltera-logo.png" alt="GreenPulse logo" width="120">

# GreenPulse

### Sustainable datacenter intelligence

Monitor energy, carbon impact, server health and idle infrastructure through a
responsive operational dashboard.

[![Live Demo](https://img.shields.io/badge/Live_Demo-greenpulse--pi.vercel.app-16A34A?style=for-the-badge&logo=vercel)](https://greenpulse-pi.vercel.app)
[![TypeScript](https://img.shields.io/badge/TypeScript-React-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![License](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)](LICENSE)
[![CI](https://github.com/Samurai33/GreenPulse/actions/workflows/ci.yml/badge.svg)](https://github.com/Samurai33/GreenPulse/actions/workflows/ci.yml)

</div>

## Overview

GreenPulse is a front-end product prototype for exploring sustainable datacenter
operations. It brings energy, carbon, SRE and capacity signals into one interface
so operators can understand system health and identify underused resources.

> **Demo status:** the public application uses simulated data. Metrics, carbon
> estimates and marketplace values are illustrative and have no commercial or
> regulatory validity.

## Product capabilities

- Energy generation, consumption and efficiency dashboards
- Carbon-impact estimates and sustainability indicators
- Golden Signals and hardware-health views
- Prioritized operational alerts
- Idle CPU, GPU and storage marketplace simulation
- CSV, JSON and PDF-oriented reporting flows
- Responsive interface with light/dark themes and localization support

## Screenshots

<p align="center">
  <img src="src/assets/exemple1.png" alt="GreenPulse operational overview" width="47%">
  <img src="src/assets/exemple2.png" alt="GreenPulse energy monitoring" width="47%">
</p>
<p align="center">
  <img src="src/assets/exemple3.png" alt="GreenPulse resource marketplace" width="47%">
  <img src="src/assets/exemple4.png" alt="GreenPulse server health" width="47%">
</p>

## Technology

`React` · `TypeScript` · `Vite` · `Tailwind CSS` · `shadcn/ui` ·
`TanStack Query` · `Recharts` · `i18next`

## Run locally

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

## Scope and roadmap

The current repository is a product and UX prototype. A production deployment
would require authenticated data ingestion, persistent storage, tenant isolation,
observability, tested alert delivery and validated carbon-accounting rules.

## License

Released under the [MIT License](LICENSE).
