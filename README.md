# J.A.C.K. — Just a Curious Kernel

This is a workspace for an experimental project I'm tinkering with. (Ive used AI to summarize results) (My main focus which im VERY confident about is defeating ARC-AGI 3, then moving on to the next bench to sit on!)

I don't have a formal background in computer science or AI. I just have an ADHD brain that likes pulling things apart to see how they work, and this repo is where I'm keeping track of what happens when I do that.

### What this actually is

At its core, J.A.C.K. is a local-first, self-verifying neuro-symbolic reasoning and autonomous control runtime—a small, smart, and efficient symbolic world-model learner built to figure out how things work on its own.

The basic idea is simple: **I want learning coming out, not learning coming in.** I find people's mentality completely wrong with LLMs—down to their incorrect use and the massive amount of tunnel vision it's achieved. I find that to be a weakness to exploit, and have some fun while I'm at it.

Instead of relying on probabilistic token generation or brute-force trial and error, J.A.C.K. treats neural models strictly as untrusted hypothesis proposers while maintaining an independent, deterministic execution core that tests, proves, remembers, and audits every decision before acting—and explicitly refuses to guess when the evidence doesn't hold up.

### Why this repo is here

Mostly so I have somewhere to put things down instead of keeping it all spinning in my head. As I build, the results and ideas live here—effectively a dev log for personal use. This is also my first GitHub ever lol!

Feel free to poke around if you're curious. Just keep it in your pants!

---

### Core Capabilities

* **Zero-Hallucination Abstention & Undecidability Detection:** Separates confidence from truth, tracks active evidence across restarts, and mathematically proves when competing explanations cannot be distinguished under current observations rather than fabricating an answer.
* **Active Causal Discovery & Counterfactual Control:** Learns unfamiliar rules, hidden state switches, and unlabeled hardware interfaces on the fly by designing minimum-cost diagnostic experiments and simulating counterfactual outcomes prior to live commitment.
* **Non-Monotonic Memory & Hindsight Repair:** Preserves an immutable audit log of live decisions while retroactively resolving previously open states and isolating corrupted inputs whenever later evidence arrives—without catastrophic forgetting.
* **Amortized Verification & Crash-Resilient Persistence:** Compiles slow, heavy neural proposals into compact, cryptographically fingerprinted proof capsules that survive power loss, process termination, and reworded queries in milliseconds with zero external cloud dependencies.
* **Interactive Pragmatic Grounding:** Resolves ambiguous human instructions through targeted, minimal-cost clarification turns and binds explicit human corrections directly to their originating testimony.

---

### Verified Results Log

#### Interactive Reasoning & Generalization
* **ARC-AGI-3 (`FT09`):** Cleared all 6 levels in **104 actions with 0 resets** across three independent policy seeds, achieving a **100.0** score and beating the 208-action human reference baseline on every level—including discovering and exploiting coupled multi-object switch mechanics on the final board.
* **ARC-AGI-3 Cross-Game Transfer (`LS20`, `FT09`, `VC33`, `AR25`):** A single unchanged build cleared Level 1 across multiple distinct control paradigms without task-specific rules, including **3/3 clears on `LS20`** (best run: 58 actions), **2/2 clears on `AR25` Level 1** (110 and 122 actions, verified via counterfactual replay against 11 failing alternatives), and **50/51 (98.0%)** exact next-frame motion predictions on `AR25` Level 2 after isolating a hidden polarity switch (up from 9/51 button-only).
* **Self-Supervised Object Agency:** Identified controllable moving entities from raw pixels without segmentation labels, predicting exact destinations on **300/314** called moves (vs. 9/314 static baseline) and **12/12** counterfactual button-press branches from identical restored states.

#### Physical Instrumentation, Diagnostics & Control
* **Anonymous-Port Robot Telemetry (1,201 Frames):** With all 24 sensor labels shuffled and one deliberately corrupted reading injected, J.A.C.K. dynamically chose when to query sensors to achieve **1,063 correct decisions, 138 principled abstentions, and 0 wrong actions** (compared to 140 correct when spending the entire sensor budget upfront). Retrospective hindsight review subsequently settled 22 open frames and isolated the corrupted reading while leaving the live record intact.
* **Causal Edge-Case Falsification (Digital Piano State Machine):** Detected an impossible state transition (*sustaining in silence + releasing an already-released key*) that `6,006/6,006` held-out performance evaluations missed. Using 32 targeted probes, J.A.C.K. induced a verified 5-state model that scored **2,400/2,400** on adversarial stress tests and passed exhaustive finite-sequence verification from reset.
* **Multi-Sensor Diagnostic Planning:** Generated shortest guaranteed observation trees across **15/15** multi-sensor diagnostic tasks (including four-sensor joint dependencies) and formally proved unidentifiability when two devices produced identical observable traces.
* **Physical Simulation & Continuous Control:** Completed autonomous closed-loop runs on **TrackMania Nations Forever (`A01-Race`, 45.510s)** and **MountainCar (`192/192` episodes in 106.68 mean steps vs. 119.14 informed reference)**, alongside **300/300** native catches on *bsuite Catch* (`576/576` under secret control remaps).

#### Language Grounding & Compositional Benchmarks
* **Interactive Pragmatic Grounding (`SHRDLURN`):** Across `7,332` commands from 99 human speakers (`10,216` total turns across cohorts), J.A.C.K. reached **51.44%** unaided first-guess accuracy (vs. `33.85%` archived baseline) and **7,332/7,332 (100.0%)** exact board execution in an average of **4.294** clarification replies, bit-for-bit reproducible across cold restarts.
* **Compositional & Symbolic Reasoning:** Achieved **31,617/31,617 (100%)** on official *SCAN* splits, **343,808/343,808 (100%)** on *gSCAN* referent splits, **3,000/3,000** on transliterated *Hindi bAbI*, **730/730** on reserved *BIG-Bench Hard* tasks, **760/760** on the 94-state vending machine benchmark, and **67,108,864 / 67,108,864** exact behavioral identifications across exhaustive 4-state deterministic machine starts (mean `36.37` observations).

#### Runtime Performance & Persistence
* **Amortized Proof Caching:** Reduced verified local reasoning latency from **34.64s** (cold LLM proposal + independent verification) to **0.062s** across worker restarts and paraphrased queries with the neural model completely idle (**558× speedup**).
* **Crash & Transaction Integrity:** Verified atomic state recovery across deliberate mid-write process terminations, concurrent multi-worker queries, and cryptographic manifest checks (`2,155` verified runtime files) with zero duplicate charges or state drift.

---

### Current Status
* **Active Build:** `J.A.C.K. Workstation 0.7.44.x` (Local Windows/Linux runtime with hybrid Qwen text/vision + SSD-offloaded 120B verification).
* **Open Frontiers:** First-contact symbol discovery in unfamiliar open-world environments, continuous sensor noise filtering, and end-to-end unscripted dialogue throughput.---

### Explore the Logs
* **[Verified Benchmarks & Results](BENCHMARKS.md)** — Cross-domain evaluation table (ARC-AGI-3, robotics telemetry, compositional language, and closed-loop control).
* **[December 2026 Dev Log](devlog/2026-12.md)** — Ongoing experimental notes and progress updates.


