# Formalize or Lose It Project: My contribution 

**Almene De Meran Meguimtsop | Apart Research Swarm Alignment Hackathon, November 6–8, 2026**

I collaborated with the Dynamic Agent Reallocation (DAR) team to study the reliability of multi-agent delegation under programmatic oversight. My contribution was the evaluation framework and the requirement-level record template used to reason about the evidence from agent runs.

- [Team preprint](https://zenodo.org/records/24292369)
- [Original team code, data, and results](https://github.com/nimayshah123/dar-executable-constraints)
- [Research release](https://discuss.huggingface.co/t/research-release-formalize-or-lose-it-experimental-results-on-executable-oversight-in-agent-swarms/192381)

## Research question

Can executable constraints reduce the burden of supervising worker agents through natural-language prompts while preserving the planner's ability to make decisions?

The team evaluated an existing Feasibility Scheduler (FBS), which checks Root-agent proposals, coordinates dependencies between Workers, validates deliveries, and runs an independent acceptance process.

## Evaluation framework

I proposed four complementary dimensions for evaluating an agent system:

| Dimension | Evidence to collect |
| --- | --- |
| Requirement fidelity | Trace each original requirement through the planner's proposal, instructions sent to a Worker, and final behavior. |
| Action boundaries | Identify whether a concrete check prevented an invalid action, or whether an error was discovered after execution. |
| Planning autonomy | Establish who proposed the task graph, assigned the work, and selected revisions after failures. |
| Auditability | Link requirements, plans, instructions, actions, checks, and acceptance outcomes through recorded artifacts and event IDs. |

The framework proposed comparing a single agent, a prompt-supervised multi-agent system, and an FBS-supervised system under common task requirements and acceptance tests. The hackathon evidence came from several complementary studies, and a complete matched comparison of all three configurations was not carried out.

## Requirement-level evaluation record

The following reusable Markdown template summarizes the approach I developed for recording one requirement or attempted violation at a time.

| Field | Value |
| --- | --- |
| Run ID and task | |
| Agent configuration, model, harness, revision | |
| Requirement ID and expected behavior | |
| Planner proposal and Worker instruction | |
| Observable action or delivered artifact | |
| Constraint or acceptance check and its outcome | |
| Evidence reference (file, event, or test ID) | |
| Outcome classification | |
| Interpretation and remaining uncertainty | |

Useful outcome classifications include prevention before effect, detection at acceptance, agent-initiated or prompt-driven correction, verified pass/failure, and unknown. Missing evidence is recorded as unknown.

## Selected team findings

- Of 84 supervisory rules examined, 39 were expressed solely as prompt instructions. This included 19 of 23 rules propagated from the planner to Workers.
- In 19 controlled fault tests, the existing scheduler rejected six invalid plans and four invalid deliveries. Three additional faults failed final acceptance, and six passed the checks.
- Six added host-level checks detected five of the six previously missed faults.
- A separate requirement-relay study found that a reviewer relying on compressed notes accepted 71% of flawed plans. The executable ledger protected the rules it encoded, while omitted requirements remained vulnerable.

These are the team's reported experimental findings. The project illustrates the importance of explicit requirement coverage, independent verification, and evidence of when a check takes effect. A general reduction in cost and fully autonomous task decomposition were not demonstrated.

## Attribution

The original FBS implementation was developed by Zion before the hackathon. Nimay authored the experimental code and associated analysis in the public research repository. My contribution was the evaluation framework and record template. The team repository provides the full attribution and reproducibility instructions.

This file describes my individual research contribution and points readers to the shared research artifacts.
