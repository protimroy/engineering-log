# Designing a Compute-Constrained, AI-Assisted Research Lab

Canonical URL: https://www.protimroy.com/engineering-log/ai-assisted-research-lab/
Author/site attribution: Protim Roy

Rendered public text (figures and interactive behavior may be omitted):

#   Designing a Compute-Constrained, AI-Assisted Research Lab 

Part I: research strategy, experimental velocity, compute allocation, and evidence governance for an independent AI research lab.

Contents

 ← Engineering thread index (https://www.protimroy.com/engineering-log/engineering-log/ai-assisted-research-lab-thread/)

 Protim Roy · December 1, 2026

 Design note. This article documents an operating model and its initial constraints, not a completed implementation or a measured improvement in research productivity.

###### The engineering problem

 Scientific research and research engineering are closely coupled. A better experimental environment reduces the cost of asking questions, testing mechanisms, inspecting failures and reproducing results. Infrastructure is useful only when it makes these activities more effective.

 For an independent researcher, the limiting resources are not merely GPU cycles. They also include attention, elapsed time, implementation effort and the ability to evaluate the results produced by multiple agents. A research portfolio can accumulate more ideas and experiments than one person can critically assess.

 I want to design an environment that supports several independent research directions without making the management of those directions a research project of its own.

 The objective is to improve the rate at which reliable evidence changes scientific decisions, subject to constraints on compute, money and researcher attention. The objective is not to maximize the number of experiments, repositories or publications.

###### What can be borrowed from frontier laboratories?

 OpenAI's Infrastructure for Deep Learning (https://openai.com/index/infrastructure-for-deep-learning/) (2016) describes a transition from inexpensive, flexible experiments to deliberate management of costly distributed runs. Anthropic's Engineering Challenges of Scaling Interpretability (https://www.anthropic.com/research/engineering-challenges-interpretability) (2024) describes how engineering problems such as shuffling large activation datasets emerged as interpretability experiments became larger. Both accounts illustrate the value of infrastructure that evolves with empirical demands.

 These are public examples of research-engineering practice, not descriptions of the labs' full internal governance. The transferable principle is to keep discovery inexpensive, then invest in reliability and scaling when there is a concrete reason to do so. The operating model below is my proposed adaptation.

###### Strategy: a portfolio of independent mechanisms

 The current research directions include Function Space Programming, correlative learning, looped Transformers, neural memory and Agent Dynamics. The Noise and nanoGPT speedruns offer external benchmarks. Architectural intelligence from Farout LLMs and the adaptive persistent AI literature provides a way to monitor emerging work.

 Shared infrastructure is appropriate; merging scientific hypotheses is not. Each program needs its own research question, baselines, assumptions, failure criteria and evidence.

 I distinguish three levels of commitment:

  |  Commitment |  Purpose |  Resource policy

  |  Probe |  Establish whether an idea merits further investigation |  Bounded, inexpensive and easy to abandon

  |  Project |  Test a specific mechanism against appropriate controls |  Defined protocol and time/compute limits

  |  Program |  Pursue a sustained scientific direction |  Repeated evidence-based portfolio review

 A program may remain exploratory or be paused, even if its repository already exists. The initial proposal is to limit primary experimental work to two programs at a time, with other directions supported by reading, mathematics and occasional bounded probes. This is a planning constraint rather than a permanent scientific priority.

###### The compute envelope

 The starting configuration for this design is Windows with WSL, Python and uv, PyTorch and CUDA, and an RTX 3080 with 10 GB of VRAM. Local model inference and GPU training may contend for the same memory. Cloud H100 environments have been used for selected work; I do not treat them as continuously reserved capacity. The exact available resources must be measured before each campaign.

  |  Tier |  Workload |  Promotion requirement

  |  CPU |  Analytic checks, unit tests, deterministic simulation and small proxies |  Correctness and relevance

  |  Local GPU |  Small neural networks, activation analysis and local inference |  Memory and runtime preflight

  |  Cloud GPU |  GPU-specific profiling, larger validation, distributed smoke tests |  A documented limitation of local execution or a justified target workload

  |  Multi-GPU cloud |  Competitive benchmarks or larger campaigns |  Explicit budget approval and protocol parity

 A CPU proxy cannot establish a speedup on H100 hardware. A small model cannot establish that a method scales. The tiering policy should help reject bad ideas inexpensively while preserving the distinction between proxy evidence and target-domain evidence.

 Local environments should be reused when their versions are compatible. Dependency installation, model downloads and cloud provisioning should not be repeated without a concrete reason.

###### The operating architecture

 The proposed system separates the control plane, execution plane and evidence plane.

Researcher / principal investigator
           |
  research coordination and review
           |
    task specification + approval
           |
     research orchestrator
      /         |         \
 code agent   CPU/GPU    critic
 worktree     worker     review
      \         |         /
      versioned evidence record
           |
    scientific decision

 The researcher owns scientific direction, budget approval and interpretation. AI assistants can coordinate tasks, propose experiments, inspect literature, implement code and critique results. Deterministic workers execute the approved specification. An agent's assertion of success is not an execution artifact.

 The existing Agent Dynamics repository (https://github.com/protimroy/agent-dynamics) is a starting point for orchestration experiments. Operational orchestration must remain distinct from the scientific study of agent dynamics. Reuse of a validated runner is preferable to constructing a second competing orchestrator.

 The intended separation of responsibilities is:

  |  System |  Canonical responsibility

  |  GitHub |  Code, executable protocols, configurations and evidence manifests

  |  Linear |  Work commitments, dependencies, status and decisions to execute

  |  Notion |  Scientific synthesis, literature and reusable research instructions

  |  MLflow (where appropriate) |  Run-level metrics and artifact references

  |  Engineering Log |  Engineering architecture, trade-offs and implementation retrospectives

  |  Pro-Log |  Scientific methods, findings, limitations and negative results

 A proposed lab-ops repository would hold shared policies, skills, schemas and templates. It would not become the owner of individual scientific implementations. These integrations are architectural targets, not a claim that all systems have already been connected to one orchestrator.

###### Two experimental lanes

 The early discovery process should be lightweight. A pilot can use a single seed, a toy problem and an inexpensive control to determine whether a mechanism deserves investigation. Record its question, code revision, input data, resource ceiling, observed results and limitations. Treat changes made after observing results as exploratory.

 A confirmatory experiment carries stronger obligations. Its protocol fixes the relevant comparison, evaluation split, metrics, stopping rules, acceptance criteria and resource limits before execution. Replicate with an appropriate seed design, estimate uncertainty, investigate leakage, and match budgets when the intended claim requires it. If a protocol changes, record an amendment; do not silently reinterpret exploration as confirmation.

 A result moves through a maturity model, not a rigid waterfall:

  |  Level |  Required evidence

  |  L0 |  A defined research question

  |  L1 |  Exploratory observations or a plausible mechanism

  |  L2 |  A discriminating effect against appropriate controls

  |  L3 |  Robustness, ablations and reproducibility

  |  L4 |  Meaningful competitiveness with credible alternatives

  |  L5 |  Demonstrated utility in a consequential external task

 A result may justify a pivot, a pause or closure at any level. A carefully documented negative result can be publishable without achieving competitiveness.

###### Concurrency, isolation and reproducibility

 On a single local GPU, the default execution policy is one GPU-intensive job at a time. Multiple cloud-based reasoning or coding tasks may proceed concurrently, provided they do not overwrite the same files or create competing scientific commitments.

 Each delegated execution should identify a pinned code revision, specification digest, unique run identifier, isolated workspace, resource allowance, output directory and terminal condition. GPU reservations must be exclusive by default; a recovery procedure must reconcile interrupted jobs and stale reservations before allowing a retry.

 A minimal evidence manifest might look like this:

schema_version: 1
program_id: example-program
experiment_id: R01
lane: exploratory
protocol_sha256: "<digest>"
code_commit: "<commit>"
run_id: "<unique-run-id>"
environment: "<environment-fingerprint>"
dataset: "<version-and-split>"
seed: 42
resource_cap:
  gpu_minutes: 15
  cloud_spend_usd: 0
artifacts:
  - path: metrics.json
    sha256: "<digest>"
decision: pending

 This is an illustrative schema, not an existing validated format. A real manifest must contain actual identifiers, hashes, measured consumption and artifact paths. The scheduler should not infer completion from a process exit code alone: verify the expected outputs and associate them with the approved protocol.

 An AI critic can help find missing controls or faulty reasoning, but another model's review is not independent empirical replication. Scientific claims must ultimately depend on the evidence.

###### Resource allocation and measurement

 At portfolio level, I propose a work-in-progress limit, a fixed cloud spending ceiling chosen by the researcher, and a reserve for target-hardware validation. An expensive run should be justified by the decision it can change, not just its potential to produce a positive result.

 There is no directly observed scalar measure of scientific information gain in this lab. Instead, practical proxies include:

-  Question-to-evidence latency, including implementation and review.
-  Research questions resolved with explicit evidence and decision criteria.
-  GPU-hours, cost and researcher-hours per resolved question.
-  Replay and artifact-validation success rates.
-  Agent rework, invalid runs and queue contention.
-  Confirmed improvements and externally verifiable results.

 These metrics should initially establish baselines, not become quotas. High GPU utilization is not necessarily valuable if the jobs do not discriminate between competing hypotheses. Likewise, a negative result that rules out a mechanism may be an excellent use of compute.

###### Research operating cadence

 A lightweight weekly portfolio review selects the next decision-critical questions, records resource use, and revisits work that should be paused or stopped. Daily or session-level activity remains flexible: exploratory probes, implementation, analysis and critique can interleave.

 The Research Program Bootstrap skill captures a reusable setup workflow across GitHub, Linear, Notion and publication records. Its next revision should distinguish probes from programs and avoid requiring heavyweight governance before low-cost exploratory work. This is a planned refinement, not a claim that the revised skill has already been validated.

###### Implementation sequence

 The first implementation should be small: inventory resources, register active research commitments, establish protocol and evidence conventions, and connect them to the existing runner. The next milestone is an end-to-end probe with an intentionally interrupted execution, verified recovery, a reproducible evidence record and a documented scientific decision.

 Only after that milestone should shared scheduling, additional tooling or larger cloud campaigns be considered. The important engineering question is whether the new infrastructure reduces the total cost of reliable discovery.

 This article does not establish that it does. There is not yet a measured before-and-after study of the lab's throughput, resource consumption or reproducibility. Subsequent chapters will distinguish tested capabilities from planned components and report observed bottlenecks rather than assume improvements.

###### References and further reading

-  OpenAI, Infrastructure for Deep Learning (https://openai.com/index/infrastructure-for-deep-learning/), August 29, 2016.
-  Anthropic, The Engineering Challenges of Scaling Interpretability (https://www.anthropic.com/research/engineering-challenges-interpretability), June 13, 2024.
-  Agent Dynamics (https://github.com/protimroy/agent-dynamics), research and orchestration development repository.
-  Pro-Log (https://www.protimroy.com/engineering-log/pro-log/), scientific research record.

 ← Return to the engineering thread (https://www.protimroy.com/engineering-log/engineering-log/ai-assisted-research-lab-thread/)

 Protim Roy (https://www.protimroy.com/) © 2026 · Built with Goku (https://github.com/sea-grass/goku)
