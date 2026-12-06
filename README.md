<p align="center">
  <a href="README.md">Português</a> · <a href="docs/README.en.md">English</a>
</p>

<p align="center">
  <img src="docs/assets/edy-helpdesk-cover.svg" alt="EDY HelpDesk — IT Operations" width="100%">
</p>

<p align="center">
  <img alt="Version 1.0.1" src="https://img.shields.io/badge/version-1.0.1-b7773d?style=flat-square">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-3d8060?style=flat-square"></a>
  <img alt="Node 22.12+" src="https://img.shields.io/badge/Node.js-22.12%2B-4f4b45?style=flat-square&logo=node.js&logoColor=white">
  <img alt="TypeScript 5.9" src="https://img.shields.io/badge/TypeScript-5.9-4f4b45?style=flat-square&logo=typescript&logoColor=white">
  <img alt="Tests 249 passing" src="https://img.shields.io/badge/tests-249%20passing-3d8060?style=flat-square">
  <img alt="Languages pt-BR | en" src="https://img.shields.io/badge/languages-pt--BR%20%7C%20en-4f4b45?style=flat-square">
</p>

<p align="center">
  <a href="#demonstração">Demonstração</a> ·
  <a href="#tour-visual">Tour visual</a> ·
  <a href="#arquitetura-e-fluxo">Arquitetura e fluxo</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="docs/README.md">Documentação</a>
</p>

---

# EDY HelpDesk

Service Desk **local-first** para gestão de chamados, SLA, ativos e suporte a endpoints Windows. O projeto combina fluxos reais de IT Operations com diagnósticos somente leitura, segurança por padrão e uma demonstração de portfólio exclusivamente sintética.

---

## Demonstração

### Vídeo de apresentação

https://github.com/user-attachments/assets/9ccf35d5-9703-4008-8dfe-d918862362b8

### Navegação nas telas (Portfolio Demo)

<p align="center">
  <img src="docs/assets/edy-helpdesk-tour.gif" alt="Tour animado do EDY HelpDesk — Central de Operações, Chamados, Endpoint 360, Diagnósticos e Caso de Segurança" width="880">
</p>

---

## Tour visual

Todas as telas abaixo utilizam a base sintética **Portfolio Demo**.

<table>
  <tr>
    <td width="50%"><strong>Operations Center (Dark)</strong><br><img src="docs/screenshots/release-1.0.0/03-operations-ptbr-dark.png" alt="Central de Operações em pt-BR, tema Dark"></td>
    <td width="50%"><strong>Ticket Workspace (Operations)</strong><br><img src="docs/screenshots/release-1.0.0/09-ticket-workspace-ptbr-operations.png" alt="Ticket Workspace em pt-BR, tema Operations"></td>
  </tr>
  <tr>
    <td width="50%"><strong>Endpoint 360</strong><br><img src="docs/screenshots/release-1.0.0/04-endpoint-360-ptbr-operations.png" alt="Endpoint 360 em pt-BR, tema Operations"></td>
    <td width="50%"><strong>Windows Diagnostics</strong><br><img src="docs/screenshots/release-1.0.0/10-diagnostics-ptbr-operations.png" alt="Diagnósticos locais em pt-BR, tema Operations"></td>
  </tr>
</table>

[Ver todas as capturas →](docs/screenshots/release-1.0.0/)

---

## Arquitetura e fluxo

```mermaid
flowchart LR
  U["Operador / Técnico"] --> W["Web App (React + Vite + TanStack Query)"]
  W -- "/api/v1" --> A["API Modular (Express + Prisma + Zod)"]
  A --> D[("SQLite Local / PostgreSQL")]
  A --> J["Diagnostic Job Queue"]
  J --> K["Isolated Worker (Allowlist)"]
  K --> P["PowerShell Read-Only (Sem Elevação)"]
  A --> O["Transactional Outbox (Security Escalation)"]
```

Web, API e Diagnostics Worker executam em processos isolados com contratos versionados, trilha append-only, locking otimista e estratégia SQLite → PostgreSQL. [Arquitetura completa →](docs/ARCHITECTURE.md)

---

## Estrutura organizada do projeto

| Caminho | Responsabilidade |
| --- | --- |
| `apps/` | Aplicações desacopladas (`web`, `api`, `diagnostics-worker`) |
| `packages/` | Contratos compartilhados, domínio, config e test-utils |
| `prisma/` | Migrations SQLite/PostgreSQL e seed sintético |
| `scripts/demo/` | Launchers Windows (`setup-demo.bat`, `start-demo.bat`, `stop-demo.bat`) e supervisor Node |
| `docs/` | Arquitetura, ADRs, especificação OpenAPI, roadmap, versão em inglês e mídia |
| `tests/` | **249/249** testes unitários/integração e **51/51** E2E Playwright |

---

## Destaques & Segurança

- **Service Desk & SLA:** ciclo governado, timeline, pausa/retomada e cálculo de risco/breach persistido.
- **Assets & Endpoint 360:** inventário, vínculo com chamados e contexto operacional.
- **Windows Diagnostics:** worker isolado com catálogo read-only allowlisted (`requiresElevation=false`).
- **Security Escalation:** escalonamento *Ticket → Security Case* com evidências sanitizadas e trilha append-only.
- **Temas e idiomas:** `pt-BR` e `en`, nos temas *Operations* e *Dark*.

---

## Quick Start

### Opção A — Demo rápida no Windows (`scripts/demo/`)

1. Baixe o [source code atual da branch main](https://github.com/EDY075/EDY-HelpDesk/archive/refs/heads/main.zip) e extraia a pasta.
2. Execute [`scripts/demo/setup-demo.bat`](scripts/demo/setup-demo.bat) uma vez e anote a senha demo gerada localmente.
3. Execute [`scripts/demo/start-demo.bat`](scripts/demo/start-demo.bat); o navegador abrirá `http://127.0.0.1:5173`.
4. Ao terminar, execute [`scripts/demo/stop-demo.bat`](scripts/demo/stop-demo.bat).

Contas sintéticas disponíveis: `demo.admin`, `demo.technician` e `demo.viewer` (a senha fica somente no `.env` local ignorado pelo Git).

### Opção B — Setup manual

```powershell
git clone https://github.com/EDY075/EDY-HelpDesk.git
cd EDY-HelpDesk
npm ci
copy .env.example .env
# defina DEMO_SEED_PASSWORD (>= 12 caracteres) no .env
npm run db:generate
npm run db:migrate
npm run db:seed
npm run dev
```

Requisitos: Node.js `>=22.12.0` e npm `>=10`. Consulte [docs/GETTING-STARTED.md](docs/GETTING-STARTED.md).

---

## Testes e qualidade

- **249/249** testes unitários/integração · **51/51** E2E Playwright · **434/434** checks da matriz responsiva.

```bash
npm run check
npm run test:demo-launchers
npm run e2e
npm run audit:dependencies
npm run scan:secrets
```

---

## Documentação organizada

| Documento | O que você encontra |
| --- | --- |
| [docs/README.md](docs/README.md) | Índice completo da documentação técnica |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Modular monolith, ADRs e arquitetura de processos |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Roadmap e evolução do produto |
| [docs/README.en.md](docs/README.en.md) | English version of README |
| [docs/GETTING-STARTED.md](docs/GETTING-STARTED.md) | Setup técnico e operação local |
| [docs/api/](docs/api/) | Contratos OpenAPI v1 e documentação das APIs |
| [SECURITY.md](SECURITY.md) · [CHANGELOG.md](CHANGELOG.md) · [LICENSE](LICENSE) | Threat model, histórico e licença MIT |
