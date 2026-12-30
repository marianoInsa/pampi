# Equipo Local de Agentes — PAMPI

Este directorio centraliza los **8 especialistas locales** del proyecto en formato portátil multi-arnés (**Antigravity / AGY**, **OpenCode**, **OpenAI Codex** y **Claude Code**). La sesión principal del arnés actúa como **Orquestador**.

---

## 1. Arquitectura de Orquestación

```mermaid
flowchart TD
    H["Propietario Humano\n(Aprueba ADRs, DP-*, QA final y HITL)"]
    O["Orquestador (Sesión Principal)\nKanban, WIP, Gate Check y Síntesis"]

    AR["architect-researcher\nSpikes 01..06, Austeridad, ADRs"]
    UX["cartography-ux-specialist\nUX Mapa, Daltonismo, Incertidumbre, DP-*"]
    DI["data-ingestion-engineer\nContratos, Conectores, Bronce/Plata, Fusión"]
    HG["hydrology-gis-engineer\nGrafo Hidrológico, Motor Mecánico, 2D SAR"]
    ML["ml-forecasting-engineer\nInferencia 1D, Escenarios, Caché, Backtesting"]
    FE["frontend-gis-engineer\nMapa Progresivo, Capas, Timeline, Exports"]
    QA["qa-validation-engineer\nTests, Contratos, Anti-Fuga, Métricas"]
    AUD["security-governance-auditor\nSolo Lectura: Licencias, Privacidad, Rigor"]

    H <--> O
    O --> AR
    O --> UX
    O --> DI
    O --> HG
    O --> ML
    O --> FE
    O --> QA
    O --> AUD
    AUD -. "Revisión obligatoria" .-> O
    QA -. "Veredicto CE-* / RF / RNF" .-> O
```

---

## 2. Matriz de Enrutamiento por Fase

| Fase | Tarjetas / Spikes | Especialista Primario | Apoyo / Revisor Obligatorio |
| --- | --- | --- | --- |
| **Fase 0** | `SPIKE-01..06` (`KB-001..006`, `KB-008`) | `architect-researcher` | `security-governance-auditor` (`SPIKE-02/05`), `qa-validation-engineer` (PoCs/métricas) |
| **Fase 0** | `SPIKE-07`, `KB-009` | `cartography-ux-specialist` | `frontend-gis-engineer` (viabilidad mapa), `security-governance-auditor` (`KB-009`, `RNF-18`) |
| **Fase 1** | `KB-010` | `architect-researcher` + `qa-validation-engineer` | `security-governance-auditor` (secretos/CI) |
| **Fase 1** | `KB-011..015` | `data-ingestion-engineer` | `qa-validation-engineer`, `security-governance-auditor` (`RNF-11`, `RNF-18`) |
| **Fase 1** | `KB-016` | `qa-validation-engineer` | `security-governance-auditor`, `data-ingestion-engineer` |
| **Fase 2** | `KB-017..022` | `hydrology-gis-engineer` | `qa-validation-engineer` (`CE-02`), `cartography-ux-specialist` (escalas 2D) |
| **Fase 3** | `KB-023..027` | `frontend-gis-engineer` | `cartography-ux-specialist` (`RNF-13/14`), `qa-validation-engineer` (`RNF-01`) |
| **Fase 4** | `KB-028..030`, `KB-033` | `ml-forecasting-engineer` | `hydrology-gis-engineer`, `qa-validation-engineer`, `security-governance-auditor` (`RNF-11`) |
| **Fase 4** | `KB-031..032` | `frontend-gis-engineer` + `ml-forecasting-engineer` | `cartography-ux-specialist` (`RF-21..23`) |
| **Fase 5** | `KB-034`, `KB-037`, `KB-038` | `qa-validation-engineer` | `ml-forecasting-engineer`, `hydrology-gis-engineer` |
| **Fase 5** | `KB-035` | `frontend-gis-engineer` | `data-ingestion-engineer`, `security-governance-auditor` (`RNF-18`) |
| **Fase 5** | `KB-036` | `security-governance-auditor` | `data-ingestion-engineer`, `ml-forecasting-engineer` (remediación) |
| **Fase 6** | `KB-039..042` | Según componente (`DI` / `HG` / `ML` / `FE`) | `architect-researcher` + `security-governance-auditor` |

---

## 3. Contrato de Delegación (Contexto Aislado)

Los subagentes **no ven** el historial de la sesión principal. Todo prompt del Orquestador al delegar debe incluir:

```text
Tarjeta: KB-XXX (<Título>)
Fase y Gate: <Fase actual y verificación de Gate>
Requisitos: <IDs exactos RD-*, RF-*, RNF-*, CE-*, DP-*>
Archivos a leer: <rutas exactas relevantes>
Límites: <qué NO tocar y qué decisiones no asumir>
Salida esperada: <resumen estructurado + evidencia / veredicto>
```

---

## 4. Uso Multi-Arnés (Sin Duplicar Archivos)

- **Antigravity (AGY)**: lee [AGENTS.md](../AGENTS.md) automáticamente. Para invocar un especialista, el Orquestador lee `.agents/agents/<rol>.md` y lo registra/invoca con `define_subagent` + `invoke_subagent` respetando el nivel de permisos (`EnableWriteTools: false` para `security-governance-auditor`, `architect-researcher` y `cartography-ux-specialist` cuando solo investigan).
- **OpenCode (`v2.5+`)**: lee [AGENTS.md](../AGENTS.md) y registra automáticamente los 8 subagentes desde [opencode.json](../opencode.json) usando `{file:./.agents/agents/<rol>.md}` y permisos por rol.
- **OpenAI Codex / Claude Code / otros**: leen [AGENTS.md](../AGENTS.md) en la raíz y consumen los perfiles estándar desde `.agents/agents/*.md`.
