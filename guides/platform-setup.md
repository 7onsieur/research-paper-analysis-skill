# Setup guide: ChatGPT, Claude and Copilot

## Universal no-code route (start here)

Download and extract the repository. In a new chat attach the relevant SKILL.md and supporting references as separate readable files (or paste their contents, preserving names). For the orchestrator attach its SKILL.md, references/routing.md and references/checks.md; make companion folders available as selected. Provide a permitted paper or link and the task. Ask the assistant to list the files it actually read and report inaccessible references. A pasted instruction set is not native installation or an independently executing agent.

If the platform cannot read Markdown, paste the content or use a permitted plain-text copy. If attachments or context limits prevent a full workflow, run one stage at a time and carry the accepted handover forward. Do not claim a skill ran if its instructions were not read.

## ChatGPT

Use the universal route in an ordinary chat. In a workspace with native Skills, open Skills, select Add and upload the individual reviewed skill using the supported upload format. See the [official guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt). Enable only the intended skills and verify retrieval of SKILL.md and references in a fresh test. Use a connected Drive app only if authorised.

## Claude

Use the universal route, or, where supported, zip one skill folder at a time (the folder contains SKILL.md and references). In Customize > Skills, select the create/upload option and upload the ZIP. Enable the skill and request it explicitly in a fresh chat. Availability depends on plan, workspace policy and code execution settings. Follow the [official Claude guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude). Do not allow automatic package installation or external API calls.

## GitHub Copilot in VS Code

Open a local workspace; copy each reviewed skill folder to .github/skills/ (or .agents/skills/ where supported). Preserve the SKILL.md and reference hierarchy. Use Chat: Configure Skills to inspect discovery, then ask Copilot to use the intended skill. Check [VS Code's Agent Skills reference](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) for supported directories and harness behaviour. Native discovery does not prove independent worker execution.

## Microsoft 365 Copilot Chat

This is a different product from GitHub Copilot. Use the attachment/paste route where permitted; do not assume the VS Code folder discovery model or the same connectors exist. Consult [Microsoft's Copilot Chat FAQ](https://learn.microsoft.com/copilot/faq). Copilot Studio and its [agent skills](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-overview) are separate and not required here.

## Before relying on a setup

Record the platform, model if known, files read, native activation (if observable), source access, whether separate workers actually ran, and whether they overlapped. Run the same task in a fresh session, compare claims and objective alignment, and keep unresolved differences visible. Instructions are portable in principle; actual native activation and execution on Claude and Copilot have not been tested. Use only existing free or institution-approved access; stop rather than upgrade or spend money.
