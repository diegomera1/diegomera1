# Diego Mera

**Software engineer · Ecuador · Open to international remote roles**

Full-stack development, DevOps and applied AI · Spanish and English (B2)

[Portfolio](https://diegomera1.github.io/portfolio-web/) · [Review guide](https://diegomera1.github.io/portfolio-web/review/) · [Portafolio en español](https://diegomera1.github.io/portfolio-web/es/) · [En español](#en-español)

![Original illustration of an Andean volcano, a river and connected ridgelines](assets/andes.webp)

I build web applications and connect systems through APIs. My work includes technical leadership, software for industrial operations and remote access to an ERP through Cloudflare. In my portfolio, I start with a failure that another engineer can reproduce.

## Three projects to start with

| Project | Engineering question | Local evidence |
| --- | --- | --- |
| [**StayPilot**](https://github.com/diegomera1/staypilot) · Rails, PostgreSQL, React | What happens when two operators reserve the same room? | [Watch the demo](https://diegomera1.github.io/portfolio-web/projects/staypilot/#demo) · [32 tests](https://github.com/diegomera1/staypilot/blob/main/docs/evidence.md). One hold wins and the other request returns 409. Payments are simulated. |
| [**EdgeDesk**](https://github.com/diegomera1/edgedesk) · TypeScript, Workers, D1, R2 | Can one company open another company’s ticket if both use number 1048? | [Watch the demo](https://diegomera1.github.io/portfolio-web/projects/edgedesk/#demo) · [16 tests](https://github.com/diegomera1/edgedesk/blob/main/docs/evidence.md). The API checks membership for reads, edits and downloads. |
| [**AtlasAI**](https://github.com/diegomera1/atlasai) · Python, FastAPI, RAG, MCP | Can a genuine quote support the wrong answer? | [Watch the demo](https://diegomera1.github.io/portfolio-web/projects/atlasai/#demo) · [69 tests](https://github.com/diegomera1/atlasai/blob/main/docs/evidence.md). A separate evaluation preserves early failures and 146 fixed regression cases. |

## More engineering work

- [**PulseBoard**](https://github.com/diegomera1/pulseboard) · Reconnecting a collaborative board without duplicating writes. Svelte, Durable Objects and WebSockets.
- [**FlowForge**](https://github.com/diegomera1/flowforge) · Signed webhooks, retries and approval before sensitive operations. Hono, Queues and Workflows.
- [**VisionLedger**](https://github.com/diegomera1/visionledger) · OpenCV, FFmpeg and time-based evidence. Two missed crossings are documented in the held-back synthetic videos.
- [**TraceEdge**](https://github.com/diegomera1/traceedge) · Comparing TypeScript and Rust/WASM under the same HTTP workload. The median and p95 tell different stories.
- [**FieldOps Mobile**](https://github.com/diegomera1/fieldops-mobile) · SwiftUI and SQLite for offline inspections, retries and conflict resolution in an iOS simulator.

**Integration labs** · [EdgeDesk SLA](https://github.com/diegomera1/edgedesk-sla) calculates support deadlines across time zones with Java and Spring Boot. [StayPilot Reconcile](https://github.com/diegomera1/staypilot-reconcile) compares payment references and amounts with C# and ASP.NET Core. [See both walkthroughs](https://diegomera1.github.io/portfolio-web/review/#labs-title).

The eight applications and two labs are **in development**. They use synthetic data. I defined the use cases and acceptance criteria. Codex assisted with implementation, tests and documentation. The [portfolio source](https://github.com/diegomera1/portfolio-web) includes both languages, diagrams, transcripts and verification reports.

## A small example you can run

[**EventProof MCP**](https://github.com/diegomera1/eventproof-mcp) checks five synthetic camera-event queries. Two detections with the same track ID count once. Missing labels require an explicit statement of uncertainty. The example runs locally using Python 3.10 or newer and the standard library.

```sh
git clone https://github.com/diegomera1/eventproof-mcp.git
cd eventproof-mcp
python3 eventproof.py demo
python3 -m unittest discover -s tests -v
```

[13 regression tests](https://github.com/diegomera1/eventproof-mcp/blob/0ab03019f33960aa3bf15897af3652d276defebc/tests/test_eventproof.py) · [CI result](https://github.com/diegomera1/eventproof-mcp/actions/runs/49182599577)

## En español

Trabajo en desarrollo de software, DevOps e integración de sistemas. Vivo en Ecuador y estoy disponible para trabajo remoto internacional. En la [guía de revisión](https://diegomera1.github.io/portfolio-web/es/revision/) puedes seguir tres decisiones técnicas y contrastarlas con grabaciones, código y pruebas.

- [**StayPilot**](https://github.com/diegomera1/staypilot/blob/main/README.es.md) protege la ocupación de una habitación mediante una restricción en PostgreSQL.
- [**EdgeDesk**](https://github.com/diegomera1/edgedesk/blob/main/README.es.md) comprueba que una empresa no pueda abrir o modificar los tickets y adjuntos de otra.
- [**AtlasAI**](https://github.com/diegomera1/atlasai/blob/main/README.es.md) distingue una cita textual de una respuesta respaldada por evidencia y registra las abstenciones.

El [catálogo en español](https://diegomera1.github.io/portfolio-web/es/proyectos/) incluye también colaboración en tiempo real, automatización, visión, rendimiento y una aplicación móvil. Los [laboratorios de Java y .NET](https://diegomera1.github.io/portfolio-web/es/revision/#labs-title) tienen sus propios resultados. Las demostraciones usan datos sintéticos. Los proyectos siguen en desarrollo y se prepararon con asistencia de IA.

## Study archive · Prácticas

<details>
<summary>All 14 academic revisions · Las 14 prácticas revisadas</summary>

Each link opens a tested review branch with setup instructions. The default branches retain the original submissions. Codex assisted with these updates. The examples use local fixtures.

| Area | Reproducible work | Local checks |
| --- | --- | --- |
| C# · .NET 10 | [Maximum](https://github.com/diegomera1/Tarea1/tree/review/dotnet-10) · [Ten exercises](https://github.com/diegomera1/DiegoMera3A/tree/review/dotnet-10) · [Adapter](https://github.com/diegomera1/PatronAdapter/tree/review/dotnet-10) · [Queues](https://github.com/diegomera1/EstructuraDeDatos/tree/review/dotnet-10) · [LINQ](https://github.com/diegomera1/Ejercicio3/tree/review/dotnet-10) · [Ride summaries](https://github.com/diegomera1/AporteCorregido/tree/review/dotnet-10) | 49 scenarios in Linux containers |
| Flutter Web | [Inbox](https://github.com/diegomera1/practice4/tree/review/flutter-demo) · [Directory](https://github.com/diegomera1/autonomo1am2/tree/review/flutter-demo) · [Picker](https://github.com/diegomera1/CupertinoPicker/tree/review/flutter-demo) · [Offline map](https://github.com/diegomera1/google-flutter/tree/review/flutter-demo) · [Postcards](https://github.com/diegomera1/publicwaifu/tree/review/flutter-demo) | 16 tests and five web builds |
| Python | [Iris classification](https://github.com/diegomera1/ActividadesIA/tree/review/reproducible-notebooks) · [Simulated purchases](https://github.com/diegomera1/ActivitysIA/tree/review/reproducible-notebooks) | 9 notebooks executed from fresh kernels |
| HTML, CSS and JavaScript | [Interactive C# examples](https://github.com/diegomera1/PracticaInterfaces/tree/review/accessible-web) | 4 Playwright tests including keyboard and axe checks |

La rama principal conserva la entrega original de cada ejercicio. Cada enlace abre la versión actualizada, con instrucciones en ambos idiomas, datos de práctica y pruebas locales. Las revisiones se hicieron con asistencia de Codex.

</details>

---

<sub>The Andean cover was generated for this profile with OpenAI’s image tool. Application screenshots and recordings come from local runs.</sub>
