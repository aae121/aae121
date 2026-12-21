<p align="center">
  <img src="assets/header.svg" width="100%" alt="Ahmed Elkhodary: agentic AI, EDA software, verification" />
</p>

<p align="center">
  <img src="https://api.iconify.design/mdi/email.svg?color=%23EA4335" width="16" height="16" />&nbsp;<a href="mailto:aae121@aucegypt.edu">aae121@aucegypt.edu</a>
  &nbsp;&nbsp;•&nbsp;&nbsp;
  <img src="https://api.iconify.design/mdi/phone.svg?color=%2334A853" width="16" height="16" />&nbsp;+20 110 2072 750
  &nbsp;&nbsp;•&nbsp;&nbsp;
  <img src="https://api.iconify.design/mdi/github.svg?color=%238B949E" width="16" height="16" />&nbsp;<a href="https://github.com/aae121">GitHub</a>
  &nbsp;&nbsp;•&nbsp;&nbsp;
  <img src="https://api.iconify.design/mdi/linkedin.svg?color=%230A66C2" width="16" height="16" />&nbsp;<a href="https://www.linkedin.com/in/ahmed-ayman-elkhodary-b691ab289/">LinkedIn</a>
  &nbsp;&nbsp;•&nbsp;&nbsp;
  <img src="https://api.iconify.design/mdi/file-document.svg?color=%23D93025" width="16" height="16" />&nbsp;<a href="Ahmed_Elkhodary_Resume.pdf">Resume</a>
  &nbsp;&nbsp;•&nbsp;&nbsp;
  <img src="https://api.iconify.design/mdi/web.svg?color=%232F81F7" width="16" height="16" />&nbsp;<a href="https://aae121.github.io">Portfolio</a>
</p>

<img src="assets/divider.svg" width="100%" />

## `01` &nbsp;whoami

```python
class Ahmed:
    degree    = "B.Sc. Computer Engineering, Minor in Mathematics @ AUC (June 2026)"
    based_in  = "Cairo, Egypt"
    builds    = ["multi-agent LLM systems", "EDA & verification tooling", "test automation"]
    toolkit   = ["LangGraph", "LangChain", "LangFuse", "Python", "Verilog", "Tcl"]
    shipped   = "PyQt5 QA tool used by Siemens EDA teams in Egypt and Canada"
    thesis    = "VulnLoop: six agents that find, reproduce, and exploit vulnerabilities"
    seeking   = ["AI Engineering", "EDA Software", "Forward-Deployed Engineering"]
```

I like problems where **AI meets hardware and infrastructure**: agents that write and verify RTL, tools that make chip layouts explorable, and automation that turns hours of manual QA into minutes.

<br>

<p align="center">
  <img src="assets/metrics.svg" width="100%" alt="Impact highlights" />
</p>

<img src="assets/divider.svg" width="100%" />

## `02` &nbsp;Experience

```mermaid
timeline
    2023 : Nokia · Telecom SWE intern
    2024 : Orange · Automation intern
         : Samsung · SWE scholar
    2025 : Siemens EDA · QA SWE intern
         : AUC · Applied AI intern
    2026 : B.Sc. CE, AUC
         : VulnLoop thesis
```

<details open>
<summary>&nbsp;<b>Siemens Digital Industries Software</b> &nbsp;·&nbsp; Software Engineering Intern, Solido™ Design Environment QA &nbsp;·&nbsp; <code>Jul–Aug 2025</code></summary>
<br>

- Built a **PyQt5 GUI tool** (Python, OOP) that automates **100%** of updating failing Squish verification points. QA engineers batch-review and update failing testcases instead of fixing each by hand: **multi-hour job → under five minutes**
- **Recognized by a Siemens VP**; now used across QA teams in **Egypt and Canada**
- Wrote **Tcl and Bash** scripts on Linux to automate EDA tool workflows and pull results out of tool reports
- Investigated regression failures from execution logs, tracked defects in Jira, and fixed false positives in the automation with QA engineers

</details>

<details>
<summary>&nbsp;<b>The American University in Cairo</b> &nbsp;·&nbsp; Applied AI Engineering Intern &nbsp;·&nbsp; <code>Jun–Aug 2025</code></summary>
<br>

- Developed a **RAG service** in Python: Sentence Transformers + ChromaDB + locally hosted **Llama 3.2**, with a Streamlit interface
- Source-grounded retrieval and response validation against institutional documentation

</details>

<details>
<summary>&nbsp;<b>Samsung Innovation Campus</b> &nbsp;·&nbsp; Software Engineering Scholar &nbsp;·&nbsp; <code>Jul–Oct 2024</code></summary>
<br>

- Selected for Samsung's competitive program; built Python applications with OOP and unit testing through sprint planning and technical design reviews

</details>

<details>
<summary>&nbsp;<b>Orange</b> &nbsp;·&nbsp; Software Engineering Intern, Business Automation &nbsp;·&nbsp; <code>Jun–Aug 2024</code></summary>
<br>

- Built an internal onboarding, approvals, and tracking platform on **Microsoft Power Platform** that cut processing time by **90%**, automating data flow with Power Automate, SharePoint, and Excel

</details>

<details>
<summary>&nbsp;<b>Nokia</b> &nbsp;·&nbsp; Software Engineering Intern, Telecommunications &nbsp;·&nbsp; <code>Aug–Sep 2023</code></summary>
<br>

- Built a reusable **Python library that parses LTE/5G signaling traces** (XML/JSON) so the validation team could investigate connectivity failures and reproduce reported issues

</details>

<img src="assets/divider.svg" width="100%" />

## `03` &nbsp;Agentic systems

> [!NOTE]
> The diagrams below are drawn by GitHub from the README itself. They show how each system's agents hand off work and recover from failure.

### 🔐 VulnLoop &nbsp;<sub>graduation thesis · sponsored by CyShield</sub>

A six-agent system that analyzes a software vulnerability, sets up a vulnerable environment, and generates and tests a proof-of-concept exploit. Failed attempts feed back into the agents so they learn from them.

```mermaid
flowchart LR
    A([CVE / vuln report]) --> B[Analyze vulnerability]
    B --> C[Build vulnerable environment]
    C --> D[Generate PoC exploit]
    D --> E{Execute & verify}
    E -- success --> F([Validated exploit])
    E -- failure --> G[(Failure feedback)]
    G --> D
    style G fill:#A371F722,stroke:#A371F7
    style F fill:#3FB95022,stroke:#3FB950
```

| Result | |
|---|---|
| Exploit success vs. no-feedback baseline | **2.3×** |
| Vulnerabilities validated | **8** |
| Technology stacks | **5** |
| Vulnerability classes | **7** |

### ⚡ Verilog Design & Verification Agents

Two agents turn a plain-English spec into verified RTL. The designer writes Verilog, the verifier writes a testbench with assertions, and simulation failures go back to the designer for repair. Every run is traced in LangFuse.

```mermaid
flowchart LR
    S([Plain-English spec]) --> D[Designer agent<br/>writes Verilog]
    D --> V[Verifier agent<br/>testbench + assertions]
    V --> I{Icarus Verilog<br/>simulation}
    I -- pass --> P([Verified RTL])
    I -- fail --> D
    D -.-> L[(LangFuse traces)]
    V -.-> L
    style P fill:#3FB95022,stroke:#3FB950
    style L fill:#2F81F722,stroke:#2F81F7
```

<sub>**Stack:** Python · LangGraph · LangChain · LangFuse · Icarus Verilog</sub>

### 🧪 AI API Test Case Generator

Takes an **OpenAPI spec** and uses an LLM to generate Pytest tests for valid requests, error cases, and edge cases. Every generated test runs against a sample FastAPI app, and the tool reports how many tests are valid and how many pass. Packaged with Docker and run in a GitLab CI pipeline.

<sub>**Stack:** Python · LLMs · FastAPI · Pytest · Docker · GitLab CI</sub>

<img src="assets/divider.svg" width="100%" />

## `04` &nbsp;Silicon, systems & networks

<table>
<tr>
<td width="50%" valign="top">

#### [Reticle](https://github.com/aae121/Reticle)
In-browser viewer for **real placed-and-routed chip layouts**: ~156K standard cells from the AES and Ibex RISC-V designs on Nangate45. Pan, zoom, search, toggle layers, see a congestion heatmap and logic-depth chains, and run a placement legality check. A single HTML file with no bundler.

`JavaScript` `WebGL2` `Web Workers` `LEF/DEF parser`

</td>
<td width="50%" valign="top">

#### [Structured ASIC Flow](https://github.com/aae121/structured-asic-dd2)
Complete **physical design flow** for a structured ASIC platform: parsing and validation, greedy + simulated-annealing placement, clock tree synthesis, ECO, routing, and static timing analysis, with automation and visualization.

`Python` `Placement` `CTS` `STA`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [Digital Twin Capstone · Siemens EDA](https://github.com/aae121/line-following-digital-twin-siemens-eda)
Capstone for Siemens EDA's Digital Twin Technologies course. Designed, simulated, and **deployed a digital twin on an AWS VPC**, using sensor and scenario modelling and Siemens simulators for virtual validation.

`ROS` `FMI` `Innexis VSI` `AWS VPC`

</td>
<td width="50%" valign="top">

#### [netaudit](https://github.com/aae121/Network-Configuration-Audit-and-Drift-Detection)
Compares intended network config (version-controlled YAML) against running device configs, reports **missing, unexpected, and mismatched** items, and validates changes before deployment. 30 tests, CI, and a pre-commit hook.

`Python` `Jinja2` `pytest` `GitHub Actions`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [Routing & Resilience Lab](https://github.com/aae121/Network-Routing-and-Resilience-Lab)
**OSPF, IS-IS, and eBGP** across two autonomous systems on FRRouting, plus GRE and IP-in-IP tunnels, with Python scripts that automate link and router failure checks.

`Containerlab` `FRR` `Docker` `Python`

</td>
<td width="50%" valign="top">

#### [Telemetry & Fault Diagnosis](https://github.com/aae121/Network-Telemetry-and-Fault-Diagnosis)
Monitors reachability, feeds a **Prometheus + Grafana** stack with six alert rules, and captures a diagnostic snapshot automatically when the target becomes unreachable.

`Python` `Prometheus` `Grafana` `tcpdump`

</td>
</tr>
</table>

<details>
<summary>&nbsp;<b>More projects</b></summary>
<br>

| Project | Description | Stack |
|---|---|---|
| [BioScale](https://github.com/aae121/BioScale) | Embedded body-composition scale: load cell + bioelectrical impedance, streamed over UART to a laptop GUI | ESP32 · FreeRTOS · Embedded C |
| [mmap-pthreads-compute](https://github.com/aae121/mmap-pthreads-compute) | Parallel computation with shared-memory IPC and POSIX threads | C |
| [Digital Alarm Clock](https://github.com/aae121/Digital-Alarm-Clock) | Alarm clock design for the Basys 3 FPGA | Verilog |
| [Codeforces Contest Database](https://github.com/aae121/Codeforces-Contest-Database) | Database built on Codeforces contest data | Python · SQL |

</details>

<img src="assets/divider.svg" width="100%" />

## `05` &nbsp;Stack

<table>
<tr>
<td><b>Agentic AI & LLMs</b></td>
<td>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
<img src="https://img.shields.io/badge/LangFuse-0A0A0A?style=for-the-badge" />
<img src="https://img.shields.io/badge/Llama-0467DF?style=for-the-badge&logo=meta&logoColor=white" />
<img src="https://img.shields.io/badge/ChromaDB-FF6B6B?style=for-the-badge" />
<img src="https://img.shields.io/badge/RAG-6E40C9?style=for-the-badge" />
</td>
</tr>
<tr>
<td><b>Languages</b></td>
<td>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/C%2FC++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" />
<img src="https://img.shields.io/badge/Verilog-5C2D91?style=for-the-badge" />
<img src="https://img.shields.io/badge/Tcl-0A6A9E?style=for-the-badge" />
<img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
</td>
</tr>
<tr>
<td><b>Testing & verification</b></td>
<td>
<img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" />
<img src="https://img.shields.io/badge/Icarus%20Verilog-333333?style=for-the-badge" />
<img src="https://img.shields.io/badge/Squish-2E7D32?style=for-the-badge" />
<img src="https://img.shields.io/badge/Regression%20Suites-555555?style=for-the-badge" />
</td>
</tr>
<tr>
<td><b>Backend & UI</b></td>
<td>
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/PyQt5-41CD52?style=for-the-badge&logo=qt&logoColor=white" />
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" />
<img src="https://img.shields.io/badge/WebGL2-990000?style=for-the-badge&logo=webgl&logoColor=white" />
</td>
</tr>
<tr>
<td><b>DevOps & infra</b></td>
<td>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/GitLab%20CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" />
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" />
<img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" />
</td>
</tr>
</table>

<img src="assets/divider.svg" width="100%" />

## `06` &nbsp;Education

**The American University in Cairo**: B.Sc. Computer Engineering, Minor in Mathematics &nbsp;·&nbsp; <code>Graduated June 2026</code>
<br>
<sub>Thesis: **VulnLoop**, sponsored by CyShield &nbsp;·&nbsp; Siemens EDA Digital Twin Technologies course &nbsp;·&nbsp; ICPC participant</sub>

<br>

<p align="center">
  <img src="assets/footer.svg" width="100%" alt="Open to AI engineering, EDA software, and forward-deployed roles" />
</p>
