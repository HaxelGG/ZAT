# Zenithstone AI Trading System

> **Documento constitucional v1.1 + Arquitectura técnica**
> Owner: Jordy Marin / Zenithstone Holding
> Stack: MCP-first · Python 3.12 · OpenRouter (Claude + DeepSeek) · n8n · Tradovate

Este repositorio es la implementación del **superprompt constitucional**. La constitución completa con principios, compliance, agentes y plan de desarrollo está en [`docs/constitution.md`](docs/constitution.md).

---

## 🚀 Quickstart

```powershell
# 1. Clonar y entrar
cd "C:\Users\jordy\Desktop\Fondo de Inversion"

# 2. Copiar plantilla de variables de entorno
Copy-Item .env.example .env
# Editar .env con tus API keys

# 3. Instalar dependencias (Python 3.12+)
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e .

# 4. Verificar que todo arranca
python -m mcps.shared.config  # Valida config
python -m backtester.runner --strategy scalping_ema --dry-run

# 5. Levantar stack local (n8n + Postgres opcional)
docker compose up -d
```

---

## 🗺️ Mapa del repositorio

| Carpeta | Propósito |
|---|---|
| [`mcps/`](mcps/) | Servidores MCP — un agente por carpeta |
| [`mcps/shared/`](mcps/shared/) | Utilidades compartidas (config, modelos, OpenRouter, logging) |
| [`backtester/`](backtester/) | Validador histórico — estrategias en Python puro |
| [`n8n-workflows/`](n8n-workflows/) | Workflows de orquestación exportados |
| [`obsidian-vault/`](obsidian-vault/) | Knowledge base (metodología, journals, post-mortems) |
| [`docs/`](docs/) | Arquitectura, compliance, specs de agentes, deployment |

---

## 🤖 Estado de los agentes — Los 18 scaffolded

Inventario completo: [`docs/agent-specs/INVENTORY.md`](docs/agent-specs/INVENTORY.md).

### Fase 1 — MVP

| # | Agente | Estado |
|---|---|---|
| 1 | Technical Analyst | 🟢 SCALP_EMA funcional |
| 2 | Risk Manager (VETO) | ✅ 11 reglas + kill switch |
| 3 | Bot Executor | 🟢 Tradovate client |
| 4 | Memory/Logger | ✅ SQLite + Obsidian |

### Fase 2 — Meses 2-4

| # | Agente | Estado |
|---|---|---|
| 5 | Fundamental Analyst | 🟡 |
| 6 | News Scanner / Sentiment | 🟡 |
| 7 | Strategies Orchestrator | 🟢 |
| 8 | Compliance Engine (Apex/TopStep/Lucid) | 🟢 |
| 9 | Backtester MCP | ✅ |
| 10 | Post-mortem Analyst | 🟡 |
| 11 | Portfolio Manager (NBE) | 🟢 |
| 12 | Order Management | 🟡 |

### Fase 3 — Meses 5-6

| # | Agente | Estado |
|---|---|---|
| 13 | Cryptos | 🟡 |
| 14 | Tokenización (RWA) | 🟡 |

### Fase 4 — Mes 6+ (capa empresarial)

| # | Agente | Estado |
|---|---|---|
| 15 | Customer Service | 🟡 |
| 16 | Sales / Comercial | 🟡 |
| 17 | Social Media | 🟡 |
| 18 | Payments / RRHH | 🟡 |

Leyenda: ✅ funcional · 🟢 scaffold sólido · 🟡 scaffold mínimo · ❌ stub

---

## ⚠️ Principios Norte (resumen)

1. **Compliance primero** — Risk Manager tiene VETO absoluto.
2. **Validar antes de escalar** — Backtest → Paper → Evaluación → Live.
3. **Arquitectura modular MCP-first**.
4. **Ejecución dual-mode** (A: AI-driven · B: AI-assisted · C: Local-only).
5. **Disciplina de costos** — OPEX target $270-510/mes.
6. **Mejora continua**.
7. **Human-in-the-loop** para decisiones > $1,000 USD.
8. **No sobre-ingenierizar** — MVP primero.

Detalle completo: [`docs/constitution.md`](docs/constitution.md).

---

## 📊 Estrategias activas

| ID | Estrategia | TF | Indicadores clave |
|---|---|---|---|
| `SETUP_1` | Haxel Set Up 1 | W / 30m | EMA 230 |
| `SETUP_2` | Haxel Set Up 2 | W / 30m | EMA 230 + estructura |
| `SETUP_3` | Haxel Set Up 3 | W / 30m | EMA 230 + S/R |
| `SCALP_EMA` | Scalping fractal | 1m | **EMA 1380 + EMA 6900** |

Specs: [`obsidian-vault/02 - Estrategias/`](obsidian-vault/02 - Estrategias/).

---

## 🔒 Compliance matrix (resumen)

| Firma | Modo permitido | Restricciones críticas |
|---|---|---|
| **Apex** | B (AI-assisted) | Sin bots PA/Live · Sin hedging · Consistency 30%/día |
| **TopStep** | C (Local) | Sin VPS · Sin HFT |
| **Lucid** | TBD | Verificar TOS |
| **Zenithstone Live** | A (AI-driven) | Sin restricciones |

Detalle: [`docs/compliance-matrix.md`](docs/compliance-matrix.md).

---

## 🛠️ Comandos útiles

```powershell
# Backtest una estrategia
python -m backtester.runner --strategy scalping_ema --symbol NQ --from 2024-01-01

# Arrancar un MCP en modo dev
python -m mcps.mcp-technical-agent.server

# Validar compliance de un trade propuesto (CLI shortcut)
python -m mcps.mcp-risk-manager.cli --signal-file signal.json

# Exportar journal a Obsidian
python -m mcps.mcp-memory-logger.cli --since today
```

---

## 📚 Documentación

- [`docs/constitution.md`](docs/constitution.md) — Documento constitucional completo
- [`docs/architecture.md`](docs/architecture.md) — Diseño técnico del sistema
- [`docs/compliance-matrix.md`](docs/compliance-matrix.md) — Reglas por firma
- [`docs/deployment.md`](docs/deployment.md) — VPS, Docker, Modo C local
- [`docs/agent-specs/`](docs/agent-specs/) — Spec detallado por agente

---

**Versión:** 1.1 (añadida operativa de scalping EMA 1380/6900)
**Última actualización:** 2026-05-18
