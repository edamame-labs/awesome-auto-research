# awesome-auto-research

A curated list of tools, papers, and resources on automated AI research — where LLMs and agents autonomously generate ideas, run experiments, and iterate on code.

---

## Tools & Frameworks

- [karpathy/autoresearch](https://github.com/karpathy/autoresearch) — Minimal single-GPU setup for AI agents to autonomously run ML experiments on nanochat. ~630 lines of Python. ⭐102k
- [agenthub](https://github.com/ygivenx/agenthub) — "GitHub for agents." Git DAG and message board for autoresearch-style agent communities. Unofficial public copy of the original commits; `karpathy/agenthub` is no longer public.
- [google-deepmind/simply](https://github.com/google-deepmind/simply) — Minimal JAX codebase for automated LLM pre/post-training research. Agents propose ideas, run experiments, and iterate; includes a built-in agent and the Amplio long-horizon harness. Its main committer announced it as open-sourced infra for Gemini to evolve itself. ⭐590
- [snarktank/ralph](https://github.com/snarktank/ralph) — Autonomous AI agent loop that runs repeatedly until all PRD items are complete. Bash + Claude-style agent loop. ⭐22k
- [ghuntley/how-to-ralph-wiggum](https://github.com/ghuntley/how-to-ralph-wiggum) — The Ralph Wiggum Technique playbook for autonomous AI dev loops. ⭐1.8k
- [SakanaAI/AI-Scientist](https://github.com/SakanaAI/AI-Scientist) — End-to-end automated scientific discovery: idea → experiment → paper → peer review. ~$15/paper.
- [SakanaAI/AI-Scientist-v2](https://github.com/SakanaAI/AI-Scientist-v2) — Template-free agentic tree search; first AI-generated paper to pass peer review at ICLR 2025 workshop.
- [SamuelSchmidgall/AgentLaboratory](https://github.com/SamuelSchmidgall/AgentLaboratory) — End-to-end workflow for a human-provided idea: literature review, experimentation, and report writing. Reports an 84% lower research cost than prior autonomous research methods. ⭐6.0k
- [HKUDS/AI-Researcher](https://github.com/HKUDS/AI-Researcher) — Autonomous pipeline from literature review and hypothesis generation through implementation and a manuscript; evaluated on Scientist-Bench. (NeurIPS 2025 Spotlight) ⭐5.9k
- [zhu-minjun/Researcher](https://github.com/zhu-minjun/Researcher) — Open-source CycleResearcher / CycleReviewer loop: literature, manuscript, review, and refinement. (ICLR 2025) ⭐409

## Platform Forks

- [miolini/autoresearch-macos](https://github.com/miolini/autoresearch-macos) — autoresearch adapted for macOS / Apple Silicon (PyTorch). ⭐2.4k
- [0xmakesy/autoresearch_mlx](https://github.com/0xmakesy/autoresearch_mlx) — autoresearch rewritten for MLX on Apple Silicon (31% faster on M2 Ultra).
- [jsegov/autoresearch-win-rtx](https://github.com/jsegov/autoresearch-win-rtx) — autoresearch adapted for Windows + RTX GPUs.

## Community Projects

- [overnight-experimenter](https://x.com/DylanFeltus/status/2031123367873425741) — General-purpose version of autoresearch for any codebase + any metric (landing pages, SEO, prompt engineering, etc.). `pip install overnight-experimenter` (early/open-sourcing).
- [Autonomous YouTube Shorts pipeline](https://x.com/_sarthak4/status/2031127861470634420) — Agent loop: generate topic/script/images/TTS → render → upload → scrape view counts → feed winners back. Runs 3x/day on free AWS.
- [Cosmetics AutoResearch pipeline](https://x.com/passeth_me/status/2031044992719011922) — Multi-agent R&D: Claude Opus generates hypotheses → delegates to sub-agents (Grok, Kimi, InfraNodus) → outputs experiment files.

## Papers

- [Towards Execution-Grounded Automated AI Research](https://arxiv.org/abs/2601.14525) — Automated executor that implements LLM ideas as code, runs GPU experiments, and learns from execution feedback. Found methods beating GRPO (69.4% vs 48.0%) within ten search epochs.
- [Can LLMs Generate Novel Research Ideas?](https://arxiv.org/abs/2409.04109) — Large-scale human study with 100+ NLP researchers. LLM ideas judged significantly more novel than expert ideas.
- [The Ideation-Execution Gap](https://arxiv.org/abs/2506.20803) — 43 researchers execute LLM vs. human ideas; LLM ideas show greater score drops after execution. (ICLR 2026)
- [Predicting Empirical AI Research Outcomes with Language Models](https://arxiv.org/abs/2506.00794) — Fine-tuned model predicts which of two ideas will perform better: 77% on the full test set; 64.4% vs. 48.9% for human experts in NLP. (NeurIPS 2025)
- [Towards end-to-end automation of AI research](https://doi.org/10.1038/s41586-026-10265-5) — Nature paper on The AI Scientist: automated idea generation, experimentation, manuscript writing, and review. (March 2026)
- [MARS: Modular Agent with Reflective Search for Automated AI Research](https://arxiv.org/abs/2602.02660) — Budget-aware Monte Carlo tree search, modular implementation, and reflective memory for autonomous ML engineering. Reports state-of-the-art among open-source frameworks on MLE-Bench under matched settings. (ICML 2026) Official trajectories: [jfc43/MARS](https://github.com/jfc43/MARS).
- [Aligning Autoresearch: Co-Improvement between Agents and Humans](https://arxiv.org/abs/2610.38882) — Studies humans directing autoresearch agents while they create benchmarks, and finds humans still play a pivotal role in ideation. Introduces HackBench, on which current autoresearch agents are not aligned and are unable to localize hacks sufficiently.
- [From AutoResearch to Continual AutoResearch: Do Agents Learn Across Tasks?](https://arxiv.org/abs/2611.05108) — Compares persistent and reset copies of the same agent on matched task streams across nine task families, including symbolic regression, time-series forecasting, and tabular AutoML. Across five frontier agents, persistent state improves research efficiency, so they find stronger solutions sooner, but those gains do not consistently translate into better final solutions.
- [Scientist World: Grow a Research World for AI-Scientists](https://arxiv.org/abs/2611.08478) — Turns papers into executable environments: an autonomous pipeline extracts the open question and reproduces the proposed method as the baseline, then scores an AI-Scientist against the human result. Releases 1,000 verified environments and reports that frontier AI-Scientists surpass the human researchers 74% of the time.
- [Blind Variation, Selective Retention: Improving Creative Idea Generation in AI Scientists](https://arxiv.org/abs/2611.12184) — Generates ideas under deliberately limited task information, then selects among them using outcomes from proposals already verified on that task. Reports a larger share of highly creative, high-utility proposals than prompting baselines, and stronger discoveries when added to existing AI-scientist workflows. Code: [zou-group/BVSR](https://github.com/zou-group/BVSR).
- [Can Frontier Auto Researchers Reconstruct Human Research Decisions in AI?](https://arxiv.org/abs/2611.12429) — Stage-wise comparison of auto-researcher trajectories with human AI-research artifacts. On 152 ICLR oral papers (456 trajectories), current auto researchers frequently fail to recover key research decisions and the artifacts that follow from them.
- [Re-Search: Dissecting LLM Ideation Through a Two-Player Questioning Game](https://arxiv.org/abs/2611.14487) — Given only a paper's research problem, a model must rediscover the core idea by asking yes-or-no questions. Built from 200 ICML 2026 papers. Finds the bottleneck is generation, not judgment: models recognize a good idea when offered one, but often cannot produce it.
- [InsightPro: Condensed Domain Knowledge as a First Step toward Autonomous Research](https://arxiv.org/abs/2611.40962) — Literature database that condenses AI research into insights and problems linked to supporting papers, then uses that structure to guide problem selection and mechanism design. Across 38 domains and five generation models, workflows based on it lead adapted ideation baselines on contribution, importance, novelty, and literature novelty under two independent LLM judges. Code: [Einsia/InsightPro](https://github.com/Einsia/InsightPro).
- [The Placebo Improvement: Stress-Testing False Claims by Autonomous Research Agents](https://arxiv.org/abs/2612.02507) — Tests whether research agents credit a null code change for a gain that comes only from seed variation. At a 2.5-point target gap, requiring an accuracy improvement and a yes-or-no verdict raised the false-claim rate for all nine model configurations tested under both protocols; for Claude Opus 4.5 it rose from 16% (5 of 32 scored episodes) to 96% (23 of 24). (NeurIPS 2026 AI for Meta-Science Workshop poster)
- [LAIF: Autoresearch for the Rest of Us. A Framework for Open Computational Problems, with its Results of October and November 2026](https://arxiv.org/abs/2612.01141) — Autoresearch framework for open computational problems that runs without fleet-scale compute: agents select questions from recent papers, design algorithms and prove bounds, and check outcomes with scripts, independent reviewers, and Lean 4 where possible. Reports 264 results published across 44 fields in October and November 2026. Results: [ssenge/LAIF](https://github.com/ssenge/LAIF).
- [AutoModelX: Long-Horizon AutoResearch for Industrial Machine Learning](https://arxiv.org/abs/2612.03221) — Long-horizon AutoResearch framework that separates fast exploration from asynchronous staged verification, with multi-expert proposals, explicit task contracts, and hierarchical experience memory. On a public fixed-time language modelling task, it surpassed the baseline's best recorded result in less than one third of the recorded search rounds.
- [Fantastic ML Discoveries and Where to Find Them: Expert-Verified Evaluation of Agents at the Frontier of ML Research](https://arxiv.org/abs/2612.03329) — Expert-verified benchmark of 48 tasks at the 2026 frontier of machine learning. Each task reproduces competing methods up to the current state of the art, and frontier LLMs develop methods that outperform the human state of the art on nearly every task. Expert review finds most of those methods show breadth more than depth. Code: [Imbernoulli/fantastic-ml](https://github.com/Imbernoulli/fantastic-ml).
- [Copanion: Towards a Trustworthy Autonomous Research Agent](https://arxiv.org/abs/2612.04936) — Research agent organized around self-improvement, auditability, and human agency, combining experience-driven method evolution, evidence contracts, and budget-aware execution with intermittent human steering. Improves paper-review scores by 7.0% over the strongest baseline across open-ended scientific research, ML engineering, and LLM post-training tasks.

## References

- [Chenglei Si's tweet on autoresearch](https://x.com/ChengleiSi/status/2030890883755782652)
- [Karpathy's autoresearch announcement](https://x.com/karpathy/status/2030371219518931079)
- [Geoffrey Huntley — "Everything is a Ralph Loop"](https://ghuntley.com/loop/)
- [Geoffrey Huntley — Ralph explained](https://ghuntley.com/ralph/)
