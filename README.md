<p align="center">
  <img src="./charts/banner.svg" alt="DitiKrushna Giri — founding engineer, cloud and identity security" width="880" />
</p>

<p align="center">
  <a href="https://www.ditikrushna.life"><img src="https://img.shields.io/badge/site-ditikrushna.life-0d1117?style=for-the-badge&logo=vercel&logoColor=34d399" alt="Portfolio" /></a>
  <a href="https://www.ditikrushna.life/opensource"><img src="https://img.shields.io/badge/oss-upstream%20patches-0d1117?style=for-the-badge&logo=github&logoColor=34d399" alt="Open source" /></a>
  <a href="https://linkedin.com/in/ditikrushnagiri"><img src="https://img.shields.io/badge/linkedin-ditikrushnagiri-0d1117?style=for-the-badge&logo=linkedin&logoColor=38bdf8" alt="LinkedIn" /></a>
  <a href="mailto:ditikrushna.nit@gmail.com"><img src="https://img.shields.io/badge/email-write-0d1117?style=for-the-badge&logo=gmail&logoColor=fafafa" alt="Email" /></a>
</p>

```text
diti@github ~ $ cat about.md

Founding engineer. I build software that decides who and what can reach
cloud data. The who is people. The what is everything else holding a key:
service accounts, tokens, workloads.

Currently: cloud, data, and non-human identity security at CyberDesk.
Also: backend systems, graph databases, and tools that make security
teams faster. Side work sits in LLM agents, RAG, and AI threat modeling.
```

### `$ man focus`

| Area | What I actually work on |
| --- | --- |
| **Cloud & data security** | Inventory, classification, and access paths across AWS, Azure, and GCP |
| **Non-human identity** | Service accounts, tokens, and workload identity that outnumber people |
| **Graph analysis** | Draw access as a graph, then hunt the path that should not exist |
| **Detection & hunting** | Telemetry in, evidence out — CloudTrail, identity logs, ATT&CK mappings |
| **Developer tooling** | CLIs, CI, and security checks that fail closed instead of guessing |

### `$ cat stack.json`

```json
{
  "cloud":    ["AWS", "Azure", "GCP", "Terraform", "Pulumi", "Docker"],
  "lang":     ["Python", "TypeScript", "Bun", "FastAPI", "GraphQL"],
  "data":     ["PostgreSQL", "Neo4j", "DuckDB", "DynamoDB", "Redis"],
  "security": ["Cloud Security", "NHI & Identity", "Data Security", "Threat Detection", "Zero Trust"]
}
```

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,bun,fastapi,graphql,nodejs,aws,azure,gcp,docker,terraform,postgres,redis,github,linux&perline=15" alt="Python, TypeScript, Bun, FastAPI, GraphQL, Node.js, AWS, Azure, GCP, Docker, Terraform, PostgreSQL, Redis, GitHub, Linux" />
</p>

### `$ git log --oneline career`

```text
a3f9c21  (HEAD -> main)  CyberDesk     Founding Engineer, Cloud / Data / NHI     2023 → now
7be04d8                  Normalyze     Founding Engineer, Cloud & Data Security  2022 → 2023
                         └─ acquired by Proofpoint
c19e6a2                  Woovly        Software Engineer, Backend                2021 → 2022
52d7f10                  LeewayHertz   Backend Intern                            2020 → 2021
e81b3c4                  HKUST         Research Intern                           2020
0fa29d7                  JPMorgan      Backend Intern                            2019
9d4c8e1                  Oracle        Backend Intern                            2018
```

NIT Tiruchirappalli, then the internships above. Small teams after that: every line of code still shapes the product.

### `$ ls ~/src`

| Project | Stack | What it does |
| --- | --- | --- |
| [**HuntWeaver**](https://github.com/ditikrushna/huntweaver) | Python · DuckDB · MITRE ATT&CK · Ollama | Local-first threat hunt copilot. Ingest logs, test hypotheses, keep evidence on disk. |
| [**cloud-regions-info**](https://github.com/ditikrushna/cloud-regions-info) | Python · [PyPI](https://pypi.org/project/cloud-regions-info/) | Region metadata across AWS, Azure, GCP, and other providers. |

### `$ gh pr list --author @me`

Upstream patches in security and developer tools. Live list: [ditikrushna.life/opensource](https://www.ditikrushna.life/opensource).

| Status | Repo | Change |
| --- | --- | --- |
| merged | [NuGuardAI/nuguard](https://github.com/NuGuardAI/nuguard) | [#913](https://github.com/NuGuardAI/nuguard/pull/913) ignore empty personal fields in exposure findings |
| merged | [NuGuardAI/nuguard](https://github.com/NuGuardAI/nuguard) | [#885](https://github.com/NuGuardAI/nuguard/pull/885) flag slices of OCR text in Python logging |
| open | [NuGuardAI/nuguard](https://github.com/NuGuardAI/nuguard) | [#948](https://github.com/NuGuardAI/nuguard/pull/948) report accepted unauthenticated writes as inconclusive |
| open | [NuGuardAI/nuguard](https://github.com/NuGuardAI/nuguard) | [#946](https://github.com/NuGuardAI/nuguard/pull/946) recognise personal data in JSON responses |
| open | [prowler-cloud/prowler](https://github.com/prowler-cloud/prowler) | [#14145](https://github.com/prowler-cloud/prowler/pull/14145) skip SSM Incidents check without a replication set |
| open | [prowler-cloud/prowler](https://github.com/prowler-cloud/prowler) | [#13928](https://github.com/prowler-cloud/prowler/pull/13928) correct NIST 800-53 Rev 5 AWS control mapping |
| merged | [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | [#11635](https://github.com/ParadevAI/Paradev/pull/11635) ignore extra Enter presses while generating an API key |
| merged | [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | [#11634](https://github.com/ParadevAI/Paradev/pull/11634) cancel project rename on Escape |
| open | [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | [#11524](https://github.com/ParadevAI/Paradev/pull/11524) `agents models` — list an agent's models and efforts |
| open | [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | [#11523](https://github.com/ParadevAI/Paradev/pull/11523) add `--surface` to `agents create` |

### `$ git log --graph --since='1 year ago'`

<p align="center">
  <img src="https://ghchart.rshah.org/34d399/ditikrushna" alt="GitHub contribution graph for ditikrushna" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.vercel.app/graph?username=ditikrushna&bg_color=0d1117&color=c9d1d9&line=34d399&point=38bdf8&area=true&hide_border=true" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-activity-graph.vercel.app/graph?username=ditikrushna&bg_color=ffffff&color=24292f&line=059669&point=0284c7&area=true&hide_border=true" />
    <img alt="Contribution activity graph" src="https://github-readme-activity-graph.vercel.app/graph?username=ditikrushna&bg_color=0d1117&color=c9d1d9&line=34d399&point=38bdf8&area=true&hide_border=true" />
  </picture>
</p>

### `$ ./contact.sh`

```text
email      ditikrushna.nit@gmail.com
site       https://www.ditikrushna.life
github     https://github.com/ditikrushna
linkedin   https://linkedin.com/in/ditikrushnagiri
calendar   https://calendly.com/ditikrushna-nit/15min
```

<sub>Day-job source stays private. Public work is the security tooling, packages, and upstream patches above.</sub>
