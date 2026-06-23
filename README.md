# 📊 JOURNALTRADES — Sistema de Trading ICT

Sistema unificado de trading **ICT** construido sobre **Notion** + un **dashboard en vivo** de coaching.
Este repo contiene el código del dashboard y la documentación del sistema para poder
continuarlo y extenderlo desde **Claude Code**.

## ¿Qué incluye?

- `dashboard/coach-dashboard.html` — Dashboard de coaching en una sola página (HTML + Chart.js).
  Lee los trades del Journal de Notion, calcula KPIs (win rate, R:R, P&L, racha, % FOMO),
  grafica resultado / sesión / PD Array / P&L por día, ofrece filtros configurables por
  casillas y genera retroalimentación con IA.
- `docs/notion-structure.md` — IDs y estructura de las bases y páginas de Notion.
- `docs/plan-sesiones.md` — El plan de sesiones flexible y las reglas de gestión.
- `docs/coach-prompt.md` — El prompt del coach diario (tarea programada).

## Arquitectura del sistema

```
🎯 ICT Trading Hub (Notion)
├── 📚 Estrategia ICT (wiki / conceptos / plan de sesiones)
├── 📓 ICT Trading Journal (base de datos de operaciones reales)
│   ├── 🧩 Plantilla — Análisis Pre-Trade (checklist + campos)
│   └── Vistas: Tabla, Kanban, Gallery + gráficos (Sesión/Estado/PD Array)
├── 🔬 ICT Backtesting (base de datos de pruebas de setups)
└── 🎓 Coach ICT (estadísticas + retroalimentación, se actualiza a diario)
```

## El dashboard

El dashboard es **autocontenido** (un solo `.html`). En el entorno Cowork/Claude lee Notion vía
`window.cowork.callMcpTool(...)`. Para correrlo de forma autónoma fuera de ese entorno habría que
sustituir esas llamadas por la **API oficial de Notion** (token de integración + endpoint de
query del data source). Ver `docs/notion-structure.md` para los IDs.

### Métricas que calcula
- Win Rate, P&L acumulado, R:R promedio (resultado / |entrada − SL|)
- Racha actual de ganadoras/perdedoras
- % FOMO y % de disciplina de sweep/SMT
- Desgloses por sesión, dirección y PD Array; P&L por día (barras + acumulado)
- Filtros por fecha y sesión, activables/desactivables por casillas (se recuerdan en localStorage)

## Cómo continuar en Claude Code

1. Clona el repo.
2. Pídele a Claude Code, por ejemplo:
   - "Convierte el dashboard para que use la API de Notion con un token, leyendo el data source de `docs/notion-structure.md`."
   - "Añade exportación a CSV y una meta de P&L semanal."
   - "Crea un script que calcule estadísticas mensuales."

## Estado
Proyecto en evolución. Metodología ICT, plan de sesiones flexible (todas las sesiones válidas,
máx 2 trades/día en total).
