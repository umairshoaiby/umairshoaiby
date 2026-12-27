<a href="https://umairshoaiby.com"><img src="assets/hero.svg" width="100%" alt="Umair Shoaiby, Senior Staff Program Manager. Semiconductor NPI, product engineering, PMO leadership and AI program management."></a>

<p align="center">
  <a href="https://umairshoaiby.com/assets/SYED_UMAIR_SHOAIBY.pdf"><img src="assets/btn-resume.svg" height="42" alt="Open my resume"></a>&nbsp;
  <a href="https://umairshoaiby.com"><img src="assets/btn-portfolio.svg" height="42" alt="See my portfolio"></a>&nbsp;
  <a href="https://www.linkedin.com/in/syed-umair-shoaiby/"><img src="assets/btn-linkedin.svg" height="42" alt="Connect on LinkedIn"></a>
</p>

### I take silicon from test chip to high-volume production, and I build the AI that helps a PMO run it.

I'm a Senior Staff Program Manager at Cirrus Logic in Austin, Texas, and a former product engineer at Broadcom, Qualcomm and Infineon. I lead global cross-functional teams without direct authority, and I manage schedule, cost, resources and risk.

**Jump to:** [Scoreboard](#scoreboard) | [Walk a program with me](#walk-a-program-with-me) | [Ask the PMO a question](#ask-the-pmo-a-question) | [Why you can trust the AI](#why-you-can-trust-the-ai) | [Experience](#experience-and-credentials)

## Scoreboard

<img src="assets/scoreboard.svg" width="100%" alt="About 14 years in semiconductors. $30M to $200M+ program budgets managed. $10M+ career cost savings. 24% faster program delivery. 1.5+ months of cycle time cut each year. 97%+ blind-build yield.">

## Walk a program with me

Every chip has to earn its way through five gates. Open one to see what I lock down there.

<img src="assets/gates.svg" width="100%" alt="Five program gates: define, first silicon, characterize, qualify, ramp.">

<details>
<summary><b>Gate 1: Define.</b> Do we agree on what we're building, what it costs and who builds it?</summary>
<br>

- Program scope, integrated schedule and qualification plan
- A cost plan built with finance, then tracked to keep the program on budget
- Resources planned from the shared pool, with conflicts resolved before they hit the schedule

</details>

<details>
<summary><b>Gate 2: First silicon.</b> Does it work, and what haven't we tested yet?</summary>
<br>

- Silicon bring-up and validation, tracked against the plan
- Risks named early and worked down to a mitigation
- **AI that helps:** [Post-Silicon Validation Copilot](https://github.com/umairshoaiby/ai-agents-for-semiconductor/tree/main/post-silicon-validation-copilot) finds the coverage gaps before the gate review does

</details>

<details>
<summary><b>Gate 3: Characterize.</b> Where are the real limits?</summary>
<br>

- ATE characterization and statistical analysis, using JMP, DataPower and Gage R&R
- Production test limits set from data
- Customer sample timelines kept in the same plan as everything else

</details>

<details>
<summary><b>Gate 4: Qualify.</b> Will it survive in the customer's product?</summary>
<br>

- ESD, latch-up, HTOL, package and reliability qualification
- Phase-gate reviews with status, risks and release readiness for executives and customers
- **AI that helps:** [Weekly Roll-Up Copilot](https://github.com/umairshoaiby/ai-agents-for-semiconductor/tree/main/weekly-rollup-copilot) drafts the update, so the meeting can be about decisions

</details>

<details>
<summary><b>Gate 5: Ramp.</b> Can we build it in volume, on time and on cost?</summary>
<br>

- Ramp schedules and manufacturing bottlenecks worked through with fab and assembly houses
- Yield and test time, where a product engineering background pays off
- I act as the main link between customers, sales and engineering

</details>

## Ask the PMO a question

These are the questions a program office gets every week, and the open-source tools that answer them. Open a question to see its tool at work.

<details open>
<summary><b>"Are we ready for the gate?"</b></summary>
<br>

**[Post-Silicon Validation Copilot](https://github.com/umairshoaiby/ai-agents-for-semiconductor/tree/main/post-silicon-validation-copilot)** compares the validation plan with the Jira board and gives a go or no-go call, the top risks and a prioritized action list.

<a href="https://github.com/umairshoaiby/ai-agents-for-semiconductor/tree/main/post-silicon-validation-copilot"><img src="assets/validation-copilot.webp" width="100%" alt="Gate readout on sample data: no-go, 65% coverage, 76.9% pass rate, two critical items not passing, with top risks and stale Jira tickets listed."></a>

<sub>Real screen, sample data. Try it with no API key:</sub>

```bash
git clone https://github.com/umairshoaiby/ai-agents-for-semiconductor.git
cd ai-agents-for-semiconductor/post-silicon-validation-copilot
pip install -r requirements.txt
python copilot.py --jira sample_data/jira_export.csv --no-llm --report readout.md
```

</details>

<details>
<summary><b>"What do I tell leadership this week?"</b></summary>
<br>

**[Weekly Roll-Up Copilot](https://github.com/umairshoaiby/ai-agents-for-semiconductor/tree/main/weekly-rollup-copilot)** turns meeting notes, the schedule and the action log into an executive update: red, amber or green by workstream, slips, blocked actions and the asks for leadership.

<a href="https://github.com/umairshoaiby/ai-agents-for-semiconductor/tree/main/weekly-rollup-copilot"><img src="assets/weekly-rollup-copilot.webp" width="100%" alt="Weekly update on sample data: program red, five open actions, three blocked or slipped, two schedule slips, with each workstream rated red, amber or green."></a>

<sub>Real screen, sample data.</sub>

</details>

<details>
<summary><b>"Has this slipped before?"</b></summary>
<br>

**[Program Intelligence Copilot](https://github.com/umairshoaiby/ai-agents-for-semiconductor/tree/main/program-intelligence-copilot)** searches months of meetings, updates, specs and tickets, and shows the source behind every answer. A multi-agent team drafts the update, and a critic agent removes anything the evidence doesn't support.

<a href="https://github.com/umairshoaiby/ai-agents-for-semiconductor/tree/main/program-intelligence-copilot"><img src="assets/program-intelligence-copilot.webp" width="100%" alt="The question 'Has the ATE milestone slipped before?' answered with six dated sources from the program history."></a>

<sub>Real screen, sample data, running in search-only mode with no API key.</sub>

</details>

<details>
<summary><b>"Where is our AI spend going?"</b></summary>
<br>

**[Token Dashboard](https://github.com/umairshoaiby/token-dashboard-ui)** shows AI tokens and cost by skill and agent, with tips to spend less. It runs on your own machine. I extended Nathan Herkelman's open-source project with agent attribution, skill coverage, weekly trends and a demo mode.

<a href="https://github.com/umairshoaiby/token-dashboard-ui"><img src="https://raw.githubusercontent.com/umairshoaiby/token-dashboard-ui/main/assets/demo.gif" width="100%" alt="Token Dashboard demo, moving through the cost, skills and agents screens."></a>

</details>

<details>
<summary><b>"Do we even need AI for this?"</b></summary>
<br>

**[GraphForge](https://github.com/umairshoaiby/graphforge)** recommends the simplest reliable design for a task, with cost and time for each option. Sometimes the answer is "don't use AI":

| You ask it to | It says |
|---|---|
| Convert 500 MB/s into Gb/s | Stop. Use a one-line calculation. |
| Look up a customer record | Stop. Query the system directly. |
| Draft an email and send it | Needs approval from a person first. |
| Summarize a PDF into five bullets | One agent is enough. |

<sub>GraphForge is a working prototype.</sub>

</details>

<details>
<summary><b>"Why does this prompt keep giving weak answers?"</b></summary>
<br>

**[PromptLoop](https://github.com/umairshoaiby/promptloop)** scores a prompt, rewrites it for the model you use, critiques the result and tries again until it meets your definition of done. It's one HTML file, with nothing to install.

<a href="https://github.com/umairshoaiby/promptloop"><img src="https://raw.githubusercontent.com/umairshoaiby/promptloop/main/assets/screenshot-result.png" width="100%" alt="PromptLoop result screen, showing a prompt's score before and after the loop."></a>

</details>

## Why you can trust the AI

In these copilots, the numbers a leader acts on are calculated, never written by a model. The AI explains them, a check removes what the evidence doesn't support, and a person signs off.

```mermaid
flowchart LR
    A["Jira, schedule,<br>meetings, actions"] --> B["Calculated facts<br>coverage, slips, status"]
    B --> C["AI draft<br>risks, summary, asks"]
    C --> D{"Evidence<br>check"}
    D -- "not supported" --> C
    D -- "supported" --> E["Program manager<br>signs off"]
    E --> F["Executive update"]
    F ~~~ G[" "]
    style G fill:none,stroke:none,color:transparent
```

This is what I bring to PMO work: start from the business need, pick the use cases worth doing, evaluate the results, then put what works into daily use with AI governance built in.

## Experience and credentials

| When | Where | What I did |
|---|---|---|
| 2022 to now | **Cirrus Logic** | Lead mixed-signal programs across audio codecs, amplifiers, camera controllers, sensors, PMICs and test chips. Lead AI adoption for the PMO. |
| 2018 to 2022 | **Infineon Technologies** | Took power stages, DC-DC converters and multi-chip modules from development to production. |
| 2017 to 2018 | **Qualcomm** | Characterization and yield for high-volume products, including the Aqstic audio codec. |
| 2013 to 2017 | **Broadcom** | NPI at 28nm and 40nm, with several foundries qualified at once. |

**PMI:** PMI-CPMAI, CAPM, Generative AI Overview for Project Managers, PMP in progress<br>
**Also:** Certified ScrumMaster, PMD and PMC, ChatGPT for Project Management (Vanderbilt)<br>
**Degree:** M.S. Electrical Engineering, California State University, Long Beach

<details>
<summary><b>Tools I use</b></summary>
<br>

**Program:** Jira, Confluence, Smartsheet, SharePoint, Clarity<br>
**Data:** JMP, DataPower, Gage R&R<br>
**AI:** LLM evaluation, agent orchestration, RAG, agent skills, MCP, Claude Code, ChatGPT and Codex, Microsoft Copilot, Glean<br>
**DevOps:** Git, GitHub Actions, automated testing and releases

</details>

<p align="center"><br><b>Have a program that's stuck?</b> <a href="https://www.linkedin.com/in/syed-umair-shoaiby/">Message me on LinkedIn</a>.</p>
