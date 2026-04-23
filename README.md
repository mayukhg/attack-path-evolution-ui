# Attack Path Evolution — Qualys ETM

A product design exploration translating the **"Future of Commerce"** four forces framework into an evolved **Attack Path** feature for Qualys ETM — moving from a static visualization tool to a dynamic, agentic, predictive defense engine.

---

## Deliverables

### 1. `attack_path_ui.html` — Interactive UI Prototype
A fully interactive, single-file HTML prototype with 5 end-to-end screens. Open directly in any browser or serve locally.

**Screens:**
| # | Screen | Force | Description |
|---|--------|-------|-------------|
| 1 | Overview Dashboard | All | AI discovery banner, live metrics, risk story preview, autonomous action feed |
| 2 | Risk Story Feed | Inspired | AI-narrated risk stories replacing node graphs; filter panel; path detail panel |
| 3 | Breach Simulation War Room | Immersive | Animated SVG network topology; TruConfirm injection points; What-If phishing scenarios |
| 4 | Attack Path + Remediation | Instant | Node-level playbooks; One-Click Shield with live path-breaking animation |
| 5 | Autonomous Control Tower | Intelligent | AI activity feed; Human-in-the-loop decision queue; GSDP threshold controls |

**To run locally:**
```bash
python -m http.server 9090
# Open: http://localhost:9090/attack_path_ui.html
```

---

### 2. `AttackPath_Evolution_Roadmap.pptx` — Product Roadmap Presentation
An 8-slide PowerPoint deck (dark cybersecurity theme) covering the full PM roadmap vision.

**Slides:**
1. Title — *From Security Map to Cybersecurity Navigation System*
2. Four Forces Overview — 2×2 grid
3. Force 1: Inspired — Contextual Discovery
4. Force 2: Immersive — Breach Simulation
5. Force 3: Instant — Autonomous Remediation
6. Force 4: Intelligent — Agentic Orchestration
7. PM Roadmap Summary Table
8. Closing Vision — Four Outcome Pillars

---

## The Four Forces Framework

| Current Feature | AI-Enhanced Evolution | Force | Goal Metric |
|:---|:---|:---|:---|
| Node Graph | Risk Storytelling | **Inspired** | ↓ Time to Insight |
| Path Highlighting | Breach Simulation | **Immersive** | ↑ Confidence in Defense |
| Alerting | One-Click Shielding | **Instant** | ↓ Mean Time to Remediate |
| Manual Hunting | Autonomous Path Pruning | **Intelligent** | ↓ Attack Surface |

---

## Design System
Matches the existing Qualys ETM / TruConfirm dark theme:
- Background: `#090c13` · Cards: `#141b2e` · Accent: `#3b82f6`
- Severity: Critical `#ef4444` · High `#f97316` · Medium `#eab308` · Low `#22c55e`
- Typography: `-apple-system, BlinkMacSystemFont, 'Segoe UI'`

---

*Qualys ETM | Attack Path Evolution | Product Roadmap Vision 2025–2026*
