# Academic Agent Skills Toolkit

A practical collection of six reusable AI instruction sets for academics, lecturers, researchers and students. Analyse papers, evaluate evidence, develop learning objectives, build active-learning sessions and audit teaching resources. No programming is required for the conversational route.

An agent skill is a folder of instructions and supporting references, not an independent AI agent. The AI reads the skill and performs the task. An orchestrator selects and coordinates skills; a connected application grants separate, authenticated access to files and other actions.

## Start here

1. Choose **Code → Download ZIP** on GitHub and extract it. Keep each skill folder intact.
2. Choose a paper you are authorised to provide, or a stable link to a lawfully accessible version. No papers are bundled.
3. Follow the [platform setup guide](guides/platform-setup.md). For the simplest route, attach or paste the relevant SKILL.md and reference files in a fresh chat.
4. Copy a [workflow prompt](examples/workflows.md). Start with the single-paper example, then try sequential or orchestrated work.
5. Ask the AI to show its source locations, skills actually read, assumptions and checks. Inspect the output against the paper before using it. Faculty review remains necessary for teaching and assessment.

## The six skills

| Skill | Purpose |
|---|---|
| [Research Paper Analysis](research-paper-analysis/SKILL.md) | Structured paper analysis: theory, methods, findings, limitations, gaps and implications. |
| [Scientific Critical Thinking](scientific-critical-thinking/SKILL.md) | Appraise study design, evidence and inference. |
| [Learning Objectives Designer](learning-objectives-designer/SKILL.md) | Define measurable objectives and align them with assessment. Originally designed for biomedical education; adapt the examples to your discipline. |
| [PBL/RBL Session Builder](pbl-rbl-session-builder/SKILL.md) | Design problem- and research-based learning activities. |
| [Teaching Evidence Audit](teaching-evidence-audit/SKILL.md) | Check source fidelity, assessment alignment and readiness. |
| [Academic Workflow Orchestrator](academic-workflow-orchestrator/SKILL.md) | Select the smallest appropriate workflow, coordinate handovers and repair failed checks. |

The original research-paper-analysis folder and its references are unchanged. For standalone use, attach its SKILL.md, [domain notes](research-paper-analysis/references/domain-notes.md) if useful, and the paper. Prompt: "Follow the supplied SKILL.md instructions. Consult domain-notes.md when relevant. Analyse the attached paper, distinguishing the authors' claims from your interpretations. Identify any missing source material."

## Guides and examples

- [Setup: ChatGPT, Claude and Copilot](guides/platform-setup.md)
- [Copyable prompts and worked workflow examples](examples/workflows.md)
- [Connected applications, permissions and approval](guides/connected-applications.md)
- [Test evidence and limitations](guides/validation.md)
- [Attribution, licensing and external dependencies](notices/ATTRIBUTION.md)

## Customise and verify

Keep an untouched copy. Edit a personal copy only where the licence or permission allows; preserve relative reference paths. Test with a paper you know, compare claims against the original, check the output contract and compare with a fresh chat without the skill. Repeat across papers. A successful example does not prove improvement or equivalent results across AI platforms.

The workflows have been rehearsed through conversational instruction-following. Native installation and independent execution in other platforms are not yet verified. See the validation guide for precise boundaries. No paid API, scripts or connected application is required for the basic route. Platform plans and institutional policies can limit access.

## Licensing

There is no blanket repository-wide open-source licence. The included upstream skills retain their MIT or CC BY 4.0 terms; see the attribution guide. Original research-analysis, audit and orchestration instructions are published with the repository owner's authorisation, with no additional licence assigned. Obtain permission for uses that require it. Do not assume public access to an academic paper grants redistribution rights.
