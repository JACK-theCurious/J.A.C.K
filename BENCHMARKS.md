# J.A.C.K. — Verified Benchmark & Evaluation Log

*All results below were executed locally on workstation hardware using a single unified runtime. Internal mechanisms, architecture, and discovery procedures are intentionally omitted.*

---

### 1. Interactive World-Model Induction (Zero Prior Rules)

| Benchmark / Task | Result | Key Metrics & Context |
| :--- | :--- | :--- |
| **ARC-AGI-3 (`FT09`)** | **100.0** (6/6 levels) | **104 actions, 0 resets** across 3 seeds vs. 208-action human reference; autonomously discovered coupled multi-object switch rules. |
| **ARC-AGI-3 (`AR25`)** | **2/2 Level 1 clears**<br>**50/51 (98.0%)** L2 motion | Cleared L1 in 110 & 122 actions (counterfactual replay confirmed all 11 alternative final moves failed). Isolated hidden L2 polarity flip (up from 9/51 button-only). |
| **ARC-AGI-3 Cross-Game (`LS20`, `VC33`)** | **3/3** `LS20` L1<br>**2/3** `VC33` L1 | Unchanged build across distinct control paradigms; best `LS20` L1 in **58 actions** (343/343 obstacle look-ahead accuracy). |
| **Self-Supervised Object Agency** | **300/314 (95.5%)**<br>**12/12** counterfactuals | Isolated moving entities from raw pixels without segmentation labels (vs. 9/314 static baseline) and predicted branching button-press destinations. |
| **Exhaustive 4-State Automata** | **67,108,864 / 67,108,864** | 100% behavioral identification from blank memory across all labelled 4-state starts (mean **36.37** probes). |
| **94-State Vending Machine** | **760 / 760 (100%)** | 665 minimum-cost plans + **95 certified mathematical impossibilities**; recovered origin from unknown start within 5 presses. |

---

### 2. Zero-Hallucination Calibration & Adversarial Resilience

| Benchmark / Task | Result | Key Metrics & Context |
| :--- | :--- | :--- |
| **Anonymous-Port Robot Telemetry** | **1,063 right / 0 wrong**<br>(138 abstentions) | 1,201 frames with all 24 sensor labels shuffled + 1 poisoned reading injected (vs. 140 right when spending sensor budget upfront). |
| **LLM Proposal Firewall** | **2,821 / 2,821 (100%)** | Caught and rejected 100% of fabricated physical claims proposed by local LLMs while preserving 100% of valid baseline answers. |
| **Control-Remap Survival (`bsuite Catch`)** | **300 / 300** native<br>**576 / 576** remapped | 100% catch rate across secret button/control permutations (where frozen agents collapse to 0/300). |
| **Gymnasium Classic Navigation** | **384 / 384 (100%)** | Deterministic *FrozenLake*, *Taxi-v4*, and *CliffWalking* (`906/1,238` Taxi & `1,056/1,248` CliffWalking under sudden road-jam faults). |

---

### 3. Deep Causal Edge-Case & Bug Falsification

| Benchmark / Task | Result | Key Metrics & Context |
| :--- | :--- | :--- |
| **Digital Piano State Machine** | **2,400 / 2,400 (100%)** | Caught an impossible transition (*sustaining in silence + releasing an idle key*) that **6,006/6,006** held-out tests missed; induced 5-state model in 32 probes. |
| **Hindsight Belief Repair** | **22 open frames settled**<br>**1 fault isolated** | Retroactively resolved open robot telemetry decisions and flagged corrupted readings upon later evidence without altering live audit history. |
| **Multi-Sensor Diagnostic Trees** | **15 / 15 (100%)** | Generated shortest guaranteed diagnostic observation plans (up to 4-sensor joint dependencies) and formally proved undecidability on indistinguishable devices. |

---

### 4. Compositional Language & Interactive Grounding

| Benchmark / Task | Result | Key Metrics & Context |
| :--- | :--- | :--- |
| **SHRDLURN (99 Human Speakers)** | **7,332 / 7,332 (100%)**<br>**51.44%** first-guess | Reached 100% exact board execution in **4.294** average clarification replies (vs. 33.85% archived baseline), bit-for-bit reproducible across restarts. |
| **SCAN (Official Splits)** | **31,617 / 31,617 (100%)** | Exact sequence reproduction across all 8 splits, including *Jump* (`7,706/7,706`) and *Length* (`3,920/3,920`). |
| **gSCAN (Referent Splits)** | **343,808 / 343,808 (100%)** | Exact target resolution across all 8 compositional test splits + `198,588/198,588` long sequences. |
| **bAbI & BIG-Bench Hard** | **3,000 / 3,000** Hindi bAbI<br>**730 / 730** BBH | 100% accuracy on transliterated Hindi bAbI tasks and reserved BIG-Bench Hard variable-exchange tasks. |
| **UCI & Tabular Benchmarks** | **625 / 625** Balance Scale<br>**958 / 958** Tic-Tac-Toe | Plus **308/308** MONK-1, **263/263** MONK-2, and **1,767/1,797** writer-held-out Optical Digits. |

---

### 5. Closed-Loop Physical Control & Amortized Runtime Speed

| Benchmark / Task | Result | Key Metrics & Context |
| :--- | :--- | :--- |
| **TrackMania Nations Forever** | **45.510s** (`A01-Race`)<br>**21.680s** (`A02`) | Autonomous closed-loop finishes with zero respawns using live vehicle telemetry and targeted visual bearings. |
| **MountainCar & Acrobot** | **192 / 192** MountainCar<br>**96 / 96** Acrobot | Completed MountainCar in **106.68** mean steps (beating the 119.14-step informed reference) and **256/256** under recalibrated control transfer. |
| **MiniGrid & Boxoban** | **192 / 192** DoorKey<br>**12 / 12** Boxoban | DoorKey solved in 3,123 presses (vs. 6,261 baseline); *BlockedUnlockPickup* `24/24` in 608 presses (vs. 1/24 baseline); Boxoban `12/12` (vs. 1/12). |
| **Amortized Proof Caching** | **0.062s** (from 34.64s) | **558× speedup** on verified reasoning across worker restarts and paraphrased queries with the local neural model completely idle. |
| **Crash & State Persistence** | **2,155** verified files | Survived deliberate mid-write process terminations and concurrent multi-worker queries with zero duplicate charges or state drift. |
