# Estructura de Notion

> Workspace privado del usuario. IDs para reconstruir/consultar vía API o MCP.

## Páginas
| Elemento | Tipo | ID |
| --- | --- | --- |
| 🎯 ICT Trading Hub | page | `388e7f23-b50a-81aa-a431-e7391493b17c` |
| 📚 Estrategia ICT | page | `388e7f23-b50a-8179-a172-e9a7ba41a38a` |
| 🎓 Coach ICT | page | `388e7f23-b50a-812f-8416-ef95fdf6dee1` |
| 🧩 Plantilla Pre-Trade | page (fila) | `388e7f23-b50a-815b-b618-f50bf626212c` |

## Bases de datos
| Base | Database ID | Data Source (collection) |
| --- | --- | --- |
| 📓 ICT Trading Journal | `05e1d64a-6fdf-4292-916d-abed3db682fd` | `4d3e0e26-2014-4cb5-a1dd-0acd7428aa36` |
| 🔬 ICT Backtesting | `3c047ed8-d942-40f9-b510-eeda7dd40125` | `8dd49528-1bd8-4703-b2ff-f2032f6d3f1a` |

## Propiedades clave del Journal (data source 4d3e0e26)
- `Trade` (title), `📅 Fecha` (date), `📈 Dirección` (LONG/SHORT), `✅ Estado` (Aprobado/Rechazado)
- `🕐 Sesión` (NY AM / Londres / Asia / NY PM / NY Lunch)
- `📍 Entrada`, `🛑 Stop Loss`, `🎯 TP1/TP2/TP3`, `🟦 BE`, `🏁 Cierre` (números)
- `💰 Resultado` (número — puntos/%), `🔢 Trade # del día`
- `🎯 PD Array usado` (multi-select: CISD, OB, FVG, IFVG, FIBO OTE, WICK CE, MMXM)
- Checkboxes: `Daily Bias`, `PD Array`, `Premium/Descuento`, `Confluencias`,
  `Liquidez/SMT`, `Key Opens`, `Objetivo`, `Secuencia`, `OTE`, `CE`, `⚠️ FOMO`
- Fórmulas: `🏆 Win/Loss`, `📐 R:R Real`, `🟢 Score Total`

## Nota sobre lectura programática
La consulta SQL de data sources (`query_data_sources`) y de vistas (`query_database_view`)
requieren plan de pago de Notion. Como alternativa, el dashboard usa `search` + `fetch`
(página por página) y parsea el bloque `<properties>` JSON de cada trade.
