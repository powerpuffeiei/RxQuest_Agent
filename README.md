# RxQuest — Antigravity Workspace

RxQuest is an educational AI Pharmacy OSPE & Patient Counseling Simulator. This project contains the agent instructions, five reusable skills, tool specifications, an exam answer document, and a local demo screen.

## Open in Antigravity
1. Extract `RxQuest_Agent.zip` to a folder.
2. Open Antigravity.
3. Choose **Open Folder** and select the extracted `RxQuest_Agent` folder.
4. Confirm that `AGENTS.md` is at the project root. Keep `.agent/skills/` and `docs/` in their current locations.
5. Ask the agent: `เริ่ม RxQuest โหมด Guided Practice หัวข้อ medication reconciliation ระดับปานกลาง`
6. For a timed station: `เริ่ม RxQuest โหมด Timed OSPE หัวข้อการให้คำปรึกษาผู้ป่วยเบาหวาน ระดับยาก`

## View the demo result screen
Open `index.html` in a web browser. It is a static, self-contained interface with a sample encounter and sample evaluation report. It demonstrates presentation only; it does not connect to a language model, drug database, timer service, or external evidence API.

## Project map
- `AGENTS.md` — main agent contract (under 200 lines).
- `.agent/skills/*/SKILL.md` — five task-specific skill playbooks.
- `docs/EXAM_ANSWERS_TH.md` — draft answers for examination questions 1–9.
- `docs/WORKFLOW.md` — human workflow, agent workflow, and Mermaid diagrams.
- `docs/TOOLS.md` — proposed tool specifications and error handling.
- `docs/CASE_TEMPLATE.md` — reusable fictional case schema.
- `docs/USE_CASE_REPORT.md` — sample test session and evaluation.
- `index.html` — local demo output renderer.
- `outputs/sample-session.json` — structured sample output data.

## Important implementation note
AGENTS.md and SKILL.md guide the coding/agent environment; they do not themselves create a hosted autonomous service. Antigravity must run an LLM agent with access to the workspace and any configured tools. The included HTML demo is not evidence of a live clinical decision-support system.

## Safety
Use fictional or de-identified cases only. RxQuest is for education and simulation, not direct patient care.
