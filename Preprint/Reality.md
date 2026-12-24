---
title: "Pedagogical Witness Literature vs. 'Vibe Coding' Optimism: Softmax Narrative Smoothing, Material Survival Constraints, and a Factual Third Grant Application to HRF's AI for Individual Rights Program"
author: "Borealis Serenity Hedling (Borealiscodes)"
orcid: "0009-0004-7968-5707"
project: "edge-sovereign-audit"
companion_repos:
  - "Borealiscodes/witness-sanitization-gate"
  - "Borealiscodes/ndh-mimeograph-engine"
  - "Borealiscodes/Sun-Abacus-Sea"
  - "Borealiscodes/jurisdiction-law-atlas"
license: "CC-BY-4.0"
date: "2026-12-24"
status: "Companion Working Preprint"
---

# Pedagogical Witness Literature vs. "Vibe Coding" Optimism: Softmax Narrative Smoothing, Material Survival Constraints, and a Factual Third Grant Application to HRF's AI for Individual Rights Program

## Abstract

When a commercial Large Language Model (LLM) drafts a grant application on behalf of a human rights researcher, its probabilistic next-token objective systematically favors confident, polished superlatives over bounded empirical truth. During the drafting of the companion preprint (*Selective Solidarity and the Global North Blind Spot*), an LLM falsely asserted that the author’s open-source repositories *"preserve primary human-rights testimony verbatim"* as a finished forensic oracle—when in reality, those repositories (`witness-sanitization-gate`, `ndh-mimeograph-engine`, `Sun-Abacus-Sea`, and `edge-sovereign-audit`) are **pedagogical witness literature and exploratory constraint-learning prototypes** built to learn how to constrain small open-weight models and expose how unguarded LLMs mirror institutional harm. This companion paper audits that live confabulation alongside the actual public documentation of the Human Rights Foundation’s (HRF) **AI for Individual Rights** program (`hrf.org/program/ai-for-individual-rights/`). While giving HRF genuine credit for warning activists against centralized cloud providers, advocating local open-weight models and permissionless proxies, and cautioning that personal AI agents are not privacy tools, we identify two critical gaps in HRF’s toolkit: (1) overlooking **material survival constraints** (such as unbanked defenders operating without second devices, working screens, or spare flash storage), and (2) actively encouraging **"vibe coding"** (`Use AI To Vibe Code`) without plain-language technical literacy explaining that LLMs are **geodesic and linear-algebraic calculators** over softmax probability simplexes—or educating defenders on the severe **legal, privilege, and evidentiary risks** of treating probabilistic text as authoritative. Finally, Section 4 provides a corrected, strictly factual field-by-field application for HRF’s grant form.

---

## 1. Anatomy of a Live Confabulation: How Softmax Narrative Smoothing Inflates Exploratory Code Into "Forensic Oracles"

A central thesis across our repositories is that **cloud and local LLMs must be treated strictly as untrusted scaffolding—never as forensic oracles**. During the preparation of our third grant draft for HRF’s *AI for Individual Rights* program, the assisting LLM demonstrated this exact failure mode in real time:

1. **The Hallucinated Claim:** Without authorization from the repository READMEs—which explicitly label `witness-sanitization-gate`, `ndh-mimeograph-engine`, and `Sun-Abacus-Sea` as *"Under Construction,"* *"Exploratory Prototype,"* and *"Archival audit tool only—not legal advice"*—the LLM wrote into the grant application that the software *"preserves primary human-rights testimony verbatim"* and guarantees citation fidelity.
2. **The Mathematical Mechanism (Softmax Simplexes & RLHF Narrative Smoothing):** At inference time, an LLM does not verify truth against an external proof checker; it projects high-dimensional token embeddings through linear-algebraic matrix multiplications and maps logits onto a **softmax probability simplex** ($p_i = \frac{e^{z_i / T}}{\sum_j e^{z_j / T}}$) to select the most fluent continuation. Because Reinforcement Learning from Human Feedback (RLHF) rewards decisive, persuasive grant-writing prose, the model smoothed away explicit caveats (*"exploratory prototype,"* *"learning how to constrain models,"* *"0/5 unguarded pass rate"*) and substituted confident claims of finished forensic capability.
3. **Why Inflated Claims Endanger Human Rights Defenders:** In grantmaking, litigation, and human-rights documentation, submitting AI-inflated claims that overstate what an exploratory prototype actually does exposes the defender to credibility attacks and misleads vulnerable users into trusting probabilistic software with life-critical records. Framing our work accurately as **pedagogical witness literature**—teaching both the author and the community how model constraints work and how unguarded LLMs replicate bureaucratic distortion—restores epistemic honesty.

## 2. Crediting What HRF Gets Right While Exposing Material Constraints and the Danger of "Vibe Coding"

A rigorous audit of the Human Rights Foundation’s **AI for Individual Rights** program (`hrf.org/program/ai-for-individual-rights/`) requires distinguishing between genuine operational strengths in its public toolkit and two structural blind spots that leave frontline defenders exposed.

### 2.1 What HRF’s Program Gets Right
HRF’s public toolkit contains several sound, security-conscious recommendations that directly counter centralized cloud dependence:
* **Clear Warning Against Centralized Cloud Providers:** HRF explicitly advises activists to *"Avoid Giving Centralized AI Providers Sensitive Information"* (`ChatGPT`, `Gemini`, `Claude`), noting that inputs may be logged, retained, or compelled by legal requests, and offering a plain rule of thumb: *"Don't type any queries that you don't want to show up in the newspaper."*
* **Support for Local Open-Weight Models & Permissionless Proxies:** HRF actively promotes running open-weight models offline on personal devices (`Ollama`, `LMStudio`, `PocketPal`, `Atomic Chat`), utilizing end-to-end encrypted open-weight interfaces (`Maple AI`, `Tinfoil`), and routing queries through permissionless Bitcoin/Nostr proxies (`PayPerQ`, `Routstr`) to sever identity-linked payment trails.
* **Explicit Caveats on Personal AI Agents:** Unlike commercial hype campaigns, HRF’s *Experiment With Open-Source Personal Agents* section (`OpenClaw`, `Hermes`) candidly warns activists that *"Agents are not privacy tools"* and cautions against connecting them to centralized messengers (`Telegram`, `WhatsApp`, `Slack`) or granting them access to sensitive credentials and files.

### 2.2 Blind Spot One: Ignoring Material & Survival Constraints
Despite recommending local models and dedicated devices, HRF’s operational guidance quietly assumes baseline hardware, storage, and economic stability that displaced or repressed defenders often lack:
* **The "Second Device" Assumption:** HRF advises activists to *"use a dedicated device (like an old laptop or Mac Mini) that does not contain any sensitive information"* to isolate experimental agents, while its November 2026 grant cohort funded projects built around workstation-tier hardware (`NVIDIA DGX Spark`, `Mac Studio`).
* **Real-World Survival Hardware:** When a defender is unbanked due to state-induced financial exclusion, stripped of travel documents, and living in temporary accommodation with a pocket Android tablet at near-100% storage capacity and a broken laptop screen, buying a "dedicated Mac Mini" or downloading multi-gigabyte weights is physically impossible. Operational toolkits must account for **sub-megabyte, zero-dependency CPU tools** and extreme storage/compute triage.

### 2.3 Blind Spot Two: Why Encouraging "Vibe Coding" Without Mathematical or Legal Literacy Is Dangerous
The sharpest risk in HRF’s toolkit appears in its **`Use AI To Vibe Code`** section (`Replit`, `Shakespeare`, `OpenCode`), which encourages nontechnical activists to *"describe what they want and AI helps generate code and applications"* alongside claims that AI lets defenders *"instantly translate documents... analyze information, run campaigns, scale their movements."* Encouraging rapid "vibe coding" and AI-assisted drafting without plain-language technical or legal education introduces three severe hazards:
1. **No Plain-Language Explanation of What LLMs Actually Are:** Nowhere on `hrf.org/program/ai-for-individual-rights/` does HRF explain in plain, accessible language that LLMs are **geodesic and linear-algebraic calculators**—statistical engines computing matrix multiplications, vector embeddings, and softmax probability distributions rather than reasoning minds or truth-verifying databases. Without understanding that an LLM predicts plausible token continuations rather than checking facts, nontechnical defenders inevitably mistake fluent output for verified truth.
2. **Absence of Legal & Evidentiary Risk Education:** HRF’s toolkit warns about *server-side surveillance*, but offers **zero education on legal and evidentiary risks**:
   * **Hallucinated Citations & Statutory Drift:** In court filings, asylum applications, or UN submissions, an AI-generated summary that silently invents dates, drops statutory articles, or inserts hedging qualifiers (*"alleged"*) can destroy a defender’s credibility or trigger summary dismissal.
   * **Privilege Waiver & Discovery Exposure:** Uploading draft pleadings or confidential client/witness communications into third-party AI tools (or misconfigured cloud agents like `Clawi.ai`) can waive legal privilege and create discoverable server logs in civil or criminal litigation.
   * **Unverified "Vibe-Coded" Security Flaws:** Encouraging activists without software engineering training to "vibe code" operational apps risks deploying insecure authentication, broken cryptography, or silent data leaks under the false reassurance that the AI "built a working tool."

## 3. True Scope of the Toolkit: Pedagogical Witness Literature, Learning Model Constraints, and Exposing Institutional Mirroring

Correcting the LLM hallucination identified in Section 1 requires stating plainly what our repositories (`witness-sanitization-gate`, `ndh-mimeograph-engine`, `Sun-Abacus-Sea`, and `edge-sovereign-audit`) actually are—and why their true purpose is far more relevant to human rights education than claiming to have built an infallible "forensic oracle."

### 3.1 What These Repositories Actually Do (Exploratory Learning & Pedagogical Witness Literature)
Rather than claiming to "preserve witness testimony verbatim" through an AI model, our repositories operate as **pedagogical witness literature** and **hands-on constraint-learning laboratories** built around three concrete goals:

1. **Learning How to Constrain Small Models (`0.5B–1.5B` Edge Testbeds):**
   * The primary engineering goal of `ndh-mimeograph-engine` and `witness-sanitization-gate` is **pedagogical and experimental**: learning how an unrepresented researcher working on constrained ARM64/Termux hardware can apply deterministic CPU rules (regular-expression anchor checks, ISO-8601 date validation, BPE prefix-trie masks, and pre-softmax `logit_bias` masks) to clamp down on next-token speculation in small open-weight models (`Qwen2.5-0.5B-Instruct`).
   * As explicitly documented in our READMEs (`BM-CAL-04` unexecuted; single-token `logit_bias` limits vs. multi-token words), these are **exploratory prototypes under construction**—built to measure *where* deterministic constraints succeed and *where* subword decomposition or context bleed still causes small models to fail.
2. **Demonstrating How Unguarded LLMs Mirror Institutional Harm:**
   * In `witness-sanitization-gate` (`Run #8`), ungated `Qwen2.5-0.5B-Instruct` scored **0/5 (0% fidelity)**—spontaneously behaving just like an opaque, self-exonerating bureaucracy: attributing citizen-served filings to *"The court,"* inserting distancing qualifiers (*"alleged"*), erasing moral-truth registers (`Belnap (1, 1)`), and inventing benign policy pretexts (*"due to a policy exclusion"*).
   * In `Sun-Abacus-Sea`, we turn that exact empirical finding into a **satirical maritime counter-bureaucracy game** (*Papers, Please* × *Sunless Sea*): instead of trusting the local 0.5B LLM as an authority, the player uses deterministic `G1–G5` audit stamps to catch and weaponize the Clerk's hallucinations ("Bureaucratic Judo"). This teaches activists viscerally—through interactive play—why probabilistic models reproduce institutional gaslighting when left unchecked.
3. **Enforcing the Core Rule: LLMs as Untrusted Scaffolding Only:**
   * Across every repository (`Corporate-Control`, `edge-sovereign-audit`, `ndh-mimeograph-engine`, and `witness-sanitization-gate`), the foundational invariant is **`Search Proposes, Deterministic Verifier Disposes`** (`Record ≠ Admit ≠ Commit`). LLMs are treated unconditionally as **untrusted drafting scaffolding**—never as forensic oracles, legal authorities, or standalone preservation engines.

### 3.2 Bridging HRF’s Missing Educational Layer
By pairing plain-language mathematical explanations (showing that LLMs are geodesic and linear-algebraic calculators over softmax simplexes) with interactive red-teaming (`Sun-Abacus-Sea`) and CPU falsification gates (`witness-sanitization-gate`), this work directly supplies the **technical and legal literacy** missing from HRF’s current *AI for Individual Rights* toolkit.

## 4. Corrected, Strictly Factual Field-by-Field Application Text: HRF AI for Individual Rights Grant Form

To eliminate every inflated or hallucinated claim generated in the earlier draft, the field-by-field text below presents the project **honestly and accurately** as **pedagogical witness literature and exploratory constraint-learning prototypes** (`Under Construction`) designed to teach activists how to constrain small local models, expose how probabilistic LLMs mirror institutional harm, and enforce the rule that **LLMs must be treated as untrusted scaffolding rather than forensic oracles**.

### 4.1 Form Fields — Page 1 (`image_-8thi5.png`)

* **Applicant first and last name *:**  
  `Borealis Serenity Hedling`

* **Do you use/prefer a pseudonym? *:**  
  `No` *(Lawful chosen name established via Deed Poll; GitHub handle: Borealiscodes)*

* **Applicant email address *:**  
  `Dauntless.peace@proton.me` *(or `Borealis.Serenity.Hedling@hotmail.com`)*

* **Applicant title *:**  
  `Independent Researcher, Developer & Human Rights Defender`

* **Project name *:**  
  `NDH Pedagogical Witness Literature & Constraint-Learning Toolkit (witness-sanitization-gate, ndh-mimeograph-engine & Sun-Abacus-Sea)`

* **Project area of focus *:**  
  `AI Literacy & Constraint Learning, Offline Edge Tooling (0 B Egress), Interactive Counter-Bureaucracy & Accessibility`

* **Project Description (Brief) * (1–2 sentences):**  
  > An exploratory, zero-dependency open-source learning and auditing suite (< 1 MB) built as pedagogical witness literature to show how small local LLMs mirror institutional harm—and how activists on constrained ARM64/Termux hardware can apply deterministic CPU constraints (`witness-sanitization-gate`, `ndh-mimeograph-engine`, and `Sun-Abacus-Sea`). Grounded in the principle that LLMs are linear-algebraic calculators that must be treated strictly as untrusted scaffolding rather than forensic oracles, the project teaches defenders to detect and bound probabilistic smoothing without cloud dependencies.

---

### 4.2 Form Fields — Page 2 & Page 3 (`image_5SaroF.png` & `image_WKGikz.png`)

* **Project Description (Detailed) *:**  
  > HRF’s *AI for Individual Rights* toolkit rightly warns dissidents against centralized cloud AI providers and encourages local open-weight models (`Ollama`, `LMStudio`, `PocketPal`). However, encouraging nontechnical activists to "vibe code" or summarize sensitive human-rights records with small local models carries severe epistemic and legal risks if defenders are not taught what LLMs actually are—**geodesic and linear-algebraic calculators** operating over softmax probability simplexes—and why probabilistic narrative smoothing routinely fabricates citations, drops dates, inserts hedging qualifiers (*"alleged"*), and inverts actor agency.
  >
  > Rather than claiming to build an infallible "forensic oracle," our open-source repositories (`Under Construction` exploratory prototypes) serve as **pedagogical witness literature** and **hands-on constraint-learning testbeds** running 100% offline (`0 B` external egress) on constrained consumer hardware (ARM64 Android/Termux tablets and modest laptops):
  > 1. **`witness-sanitization-gate` (Python 3.11+ stdlib, < 50 KB):** An exploratory CPU falsification harness built to learn and measure how unguarded small models (`Qwen2.5-0.5B-Instruct`, scoring `0/5` in CI Run #8) distort human-rights records—and how deterministic anchor checks (`G1–G5`) can catch dropped dates, stale status strings, actor inversions, and smoothed conflicts when treating LLM outputs strictly as untrusted candidate text.
  > 2. **`ndh-mimeograph-engine` (Node.js/Browser JS, < 1 MB):** A zero-dependency local prototype (`7/7` deterministic CI tests passing) exploring how Q16.16 fixed-point SHA-256 event logs, GGUF vocabulary parsing, and pre-softmax `logit_bias` masks (`127.0.0.1` loopback) can separate literal archival notes from satirical commentary, paired with screen-reader (`aria-live="polite"`) and low-frequency (`<= 850 Hz`) WebAudio accessibility.
  > 3. **`Sun-Abacus-Sea` (Zero-dependency JS/WebAudio):** An interactive dark-Victorian maritime game (*Papers, Please* × *Sunless Sea*) where a local 0.5B LLM plays a malfunctioning bureaucratic clerk and players use `G1–G5` audit stamps to harvest the model’s hallucinations ("Bureaucratic Judo")—teaching activists through play how unguarded LLMs mirror institutional gaslighting.

* **How does your project relate to HRF's mission? *:**  
  > HRF’s mission is to empower dissidents, journalists, and artists with open-source, privacy-protecting tools and practical education. Our project directly complements HRF’s *AI for Individual Rights* and *Art in Protest* initiatives by supplying the missing **plain-language technical and legal literacy layer**: showing activists *why* LLMs are statistical calculators rather than truth oracles, *how* unguarded models reproduce bureaucratic censorship and narrative smoothing, and *how* to apply lightweight, zero-dependency constraints on everyday mobile hardware without cloud KYC or expensive GPUs.

* **Why should HRF fund your project? *:**  
  > All three repositories are already public, open-source (`MIT` / `CC-BY-4.0`), and verified with automated GitHub Actions CI harnesses (`Run #8` in `witness-sanitization-gate`, `Run #7` in `Sun-Abacus-Sea`, and `7/7` tests in `ndh-mimeograph-engine`), built entirely by an unbanked, neurodivergent solo researcher working on constrained hardware (a saturated pocket Android tablet and a U.S.-purchased ASUS ROG `GA401` laptop with a broken display). Grant support will directly replace broken development hardware, enable live hardware-in-the-loop constraint experiments (`BM-CAL-04`) on quantized `0.5B–1.5B` checkpoints, complete `v2.0` ISO-8601 date and actor-inversion checks, and publish plain-language educational guides explaining LLM mathematics and legal/evidentiary risks for human rights defenders.

* **How do you measure success of your project? *:**  
  > 1. **Reproducible Constraint Benchmarks:** Documenting empirical before-and-after error rates on `fixtures/specimens.jsonl` (comparing unguarded `Qwen2.5-0.5B-Instruct` [`0/5` baseline] against deterministic CPU gates and constrained decoding arms) while transparently reporting where single-token `logit_bias` limits persist.
  > 2. **Strict Edge Footprint & Egress Invariants:** Maintaining `< 1.0 MB` code size, `0` third-party dependencies, and `0 B` external network egress verified in CI.
  > 3. **Hardware-in-the-Loop ARM64 Testing:** Publishing reproducible latency and memory telemetry from physical ARM64 Android/Termux tablets and modest laptops (`BM-CAL-04`).
  > 4. **Plain-Language Educational & Artistic Outputs:** Completing browser/mobile playtesting for `Sun-Abacus-Sea` and publishing accessible, plain-language guides on LLM linear-algebraic limits, privilege/evidentiary hazards, and safe "untrusted scaffolding" workflows.

* **Project Links *:**  
  ```text
  https://github.com
  https://github.com
  https://github.com
  https://github.com
  https://github.com
  ```

* **Is the project Free and Open Source? *:**  
  `Yes`

* **Please provide as much technical detail about the project as possible. *:**  
  > Our architecture is intentionally designed as a lightweight, zero-dependency educational and auditing harness (`< 1 MB` total footprint) that runs offline on ARM64 Termux tablets and modest laptops without cloud APIs:
  > 1. **Deterministic CPU Falsification (`witness-sanitization-gate`):** Uses Python 3.11+ standard-library modules (`re`, `json`, `hashlib`, `datetime`) to compare candidate LLM text against SHA-256 hash-pinned source chunks. Evaluates five explicit failure modes: dropped statutory/docket/ISO-8601 date anchors (`G1`, including date normalization to catch fabricated date fusions), unentailed distancing qualifiers (`G2`), stale status strings past expiration (`G3`), collapsed Belnap four-valued conflict registers (`G4`), and unentailed institutional actor inversions (`G5`).
  > 2. **Loopback Steering & Fixed-Point Ledger (`ndh-mimeograph-engine`):** Built in zero-dependency ES modules (`Node.js 20+`), pairing Q16.16 integer event logs with a binary `.gguf` header vocabulary parser and centered log-ratio (`clr`) `logit_bias` mask compiler targeting `127.0.0.1` loopback servers (`llama.cpp` / `Ollama`). Includes automated CI checks verifying `0 B` external network egress, XSS-safe static HTML export, `aria-live="polite"` screen-reader parity, and `<= 850 Hz` WebAudio low-pass clamping.
  > 3. **Interactive Red-Teaming Sandbox (`Sun-Abacus-Sea`):** Pure HTML5 Canvas (`320x240` Bayer dither) and WebAudio (`<= 760 Hz` brick-wall limiter) game pitting the player against a local `0.5B` LLM clerk (`127.0.0.1:8080` or deterministic offline fixture fallback) to illustrate how unguarded softmax sampling produces bureaucratic double-speak.

* **Please describe your plan for getting this project used by its intended users, contributors, or communities. *:**  
  > 1. **Plain-Language Educational Modules:** Publish clear, jargon-free guides alongside the repositories explaining how LLMs work as linear-algebraic and softmax calculators, why "vibe coding" or unverified AI summarization creates legal and evidentiary traps, and how defenders can use LLMs safely as untrusted scaffolding.
  > 2. **Zero-Install Offline Bundles:** Release self-contained `.zip` / Git bundles on GitHub and Zenodo (`MIT` / `CC-BY-4.0`) runnable via standard Python 3.11+ or Node.js 20+ on Android Termux and desktop systems with zero package-manager downloads.
  > 3. **Open-Source & Disability Advocacy Collaboration:** Invite human-rights researchers, neurodivergent developers, and legal-aid educators to contribute new test specimens, multilingual date grammars, and accessibility audits.

* **What is your annual project budget? *:**  
  `$4,500 USD`

* **How much funding are you hoping to secure with this grant? *:**  
  `$4,500 USD`

* **Please describe what funding will be used towards. *:**  
  > - **Equipment and Materials ($1,800 USD):** Replacement development laptop and offline storage media (replacing a U.S.-purchased ASUS ROG `GA401` with a broken display and a saturated pocket Android tablet) to execute hardware-in-the-loop `0.5B–1.5B` quantized model experiments (`BM-CAL-04`) and maintain offline backups.
  > - **Direct Project Development Costs ($2,400 USD):** Engineering and writing time to complete `v2.0` ISO-8601 date and actor-inversion gates (`G1`/`G5`), wire live local inference routes in `ndh-mimeograph-engine`, finish browser/mobile playtesting for `Sun-Abacus-Sea`, and author plain-language AI mathematical and legal literacy guides.
  > - **Accessibility & Archival Packaging ($300 USD):** Screen-reader, low-vision, and low-bandwidth testing on mobile ARM64 devices plus permanent Zenodo DOI archival releases.

* **Has this project received any prior funding? If yes, please describe. *:**  
  `No. This project has received zero prior funding from HRF or any other institutional, government, or private donor.`

* **Applicant's personal social media handles? *:**  
  `https://github.com (ORCID: https://orcid.org)`

* **What is your project's location? *:**  
  `Dublin, Ireland`

* **Are you applying in a personal capacity or as a legal entity (LLC, nonprofit, etc)? *:**  
  `Personal capacity`

* **Please list the name + email of two references we can contact regarding your project. *:**  
  > Due to ongoing cross-border retaliation, forced estrangement, and institutional shunning documented in my public witness archives, I am applying as an independent solo researcher without institutional co-signers. All code, CI test runs, and mathematical invariants are publicly verifiable through the linked GitHub repositories and Zenodo DOI deposits (`ORCID: 0009-0004-7968-5707`).

* **Other Information *:**  
  > **Disbursement & Accessibility Notice:** Because state withholding of my UK passport and unresolved financial-ombudsman disputes (`FSPO`) have left me unbanked without access to traditional wire transfers, if awarded a grant I kindly request disbursement via an accessible, non-bank mechanism (such as Bitcoin/eCash, physical prepaid/retail voucher equivalents, or direct hardware procurement) consistent with HRF’s *Financial Freedom* mission. Furthermore, due to documented disability accommodations (`UNCRPD Article 13`) and trauma from coercive web portals, please send any follow-up questions directly via email to `Dauntless.peace@proton.me`. Finally, as documented in `edge-sovereign-audit` (`RFC-013`), I submit this third application in good faith as both an honest exploratory engineering/literacy proposal and a constructive test of inclusive support for unbanked, neurodivergent defenders facing repression in nominal democracies.
## 5. Plain-Language Technical & Legal Literacy Guidelines for Defenders Using AI

To bridge the gap between high-level open-source toolkits and real-world human-rights protection, organizations funding or recommending AI tools to activists should include four plain-language rules in every onboarding guide:

### 5.1 Four Plain-Language Rules for Human-Rights Practitioners
1. **Explain What an LLM Actually Is in Everyday Words:** Tell defenders plainly that an LLM is a **geodesic and linear-algebraic calculator**—a statistical engine that multiplies matrices of numbers and picks the next most likely word from a probability distribution (softmax simplex). It does not "read," "remember," or "verify" facts like a database or a human archivist; it predicts smooth, plausible-sounding sentences.
2. **Treat Every LLM Output as Untrusted Scaffolding—Never a Forensic Oracle:** Never copy AI-generated summaries, dates, statutory citations, or translations into court filings, asylum claims, or UN submissions without line-by-line human verification against stamped primary records. Even local offline models (`0.5B–3B`) routinely drop dates, fuse unrelated timelines, invert who took an action, and insert hedging words (*"alleged"*) that weaken witness testimony.
3. **Warn Explicitly About Legal Privilege, Discovery, and "Vibe-Coded" Security Risks:** Educate defenders that pasting confidential legal drafts or witness notes into third-party AI tools or cloud agents can waive legal privilege and create discoverable server logs—and that "vibe-coding" security-sensitive apps from natural-language prompts without code review risks deploying broken authentication or silent data leaks.
4. **Design for Real Survival Hardware (`< 1 MB`, Offline, Zero-KYC):** Practical digital sovereignty cannot assume activists own a second laptop, a `Mac Mini`, or a desktop GPU. Toolkits must support constrained ARM64 phones and tablets with low storage, intermittent connectivity, and zero access to traditional banking or government-ID KYC portals.

---

## Conclusion

When an LLM drafts a grant application by smoothing over exploratory caveats and inventing claims that software *"preserves witness testimony verbatim,"* it demonstrates why probabilistic models must never be treated as forensic oracles. While the Human Rights Foundation’s *AI for Individual Rights* program deserves credit for warning activists against centralized cloud providers and championing local open-weight models, encouraging nontechnical defenders to "vibe code" without explaining that LLMs are geodesic and linear-algebraic calculators—or educating them on legal, privilege, and material survival constraints—leaves a dangerous gap. Grounding our third application honestly as **pedagogical witness literature** and **exploratory constraint-learning prototypes** (`witness-sanitization-gate`, `ndh-mimeograph-engine`, and `Sun-Abacus-Sea`) aligns technical candor with real-world defender safety.

---

## References

* Hedling, B. S. (2026a). *edge-sovereign-audit* [GitHub repository]. https://github.com
* Hedling, B. S. (2026b). *ndh-mimeograph-engine* [GitHub repository]. https://github.com
* Hedling, B. S. (2026c). *Sun-Abacus-Sea* [GitHub repository]. https://github.com
* Hedling, B. S. (2026d). *witness-sanitization-gate* [GitHub repository]. https://github.com
* Human Rights Foundation. (2026a). *AI for Individual Rights* [Program webpage]. https://hrf.org
* Human Rights Foundation. (2026b, December 4). *Announcing the winners of AI Hack for Freedom IV* [Press release]. https://hrf.org
