# Diego Mera

**Software engineer · Full-stack development, DevOps and applied AI**  
Ecuador · Open to international remote roles · Spanish and English (B2)

I build web applications and connect systems through APIs. As a technical lead, I designed a platform that connected an ERP and payroll system to plant equipment. My work has included a React PWA, API integrations and remote ERP access through Cloudflare.

## [EventProof MCP](https://github.com/diegomera1/eventproof-mcp) · Public project

Could a camera assistant count one person twice and still quote a valid clip? EventProof checks time windows, distinct tracks and citations against synthetic events. It also tests whether the assistant acknowledges missing evidence.

The Python demo starts an MCP server over stdio, sends JSON-RPC requests and compares a correct answer set with a deliberately flawed one. It runs locally with the standard library and synthetic data.

[13 regression tests](https://github.com/diegomera1/eventproof-mcp/blob/0ab03019f33960aa3bf15897af3652d276defebc/tests/test_eventproof.py) · [Passing CI run](https://github.com/diegomera1/eventproof-mcp/actions/runs/49182599577) · [Run the demo](https://github.com/diegomera1/eventproof-mcp#quick-start)

## Portfolio · In development

| Project | What the local tests check |
| --- | --- |
| **StayPilot** · Rails, PostgreSQL, React | Two simultaneous requests for one room produce one reservation and one conflict. |
| **EdgeDesk** · TypeScript, Workers, D1, R2 | A user from one organization cannot read, modify or download another organization’s tickets and attachments. |
| **AtlasAI** · Python, retrieval, MCP | A citation can quote the right document and still give the wrong measurement. The evaluator checks both the evidence and the answer. |
| **FieldOps** · SwiftUI, Workers | An offline inspection survives a restart. A retry after a lost response records the change only once. |

These projects use synthetic data. Codex assisted with implementation, tests and documentation. The repositories remain private during review.

<details>
<summary><strong>En español</strong></summary>

Soy ingeniero de software en Ecuador y estoy disponible para trabajo remoto internacional. He trabajado en desarrollo web, DevOps y liderazgo técnico. Diseñé una plataforma que integró el ERP y la nómina con equipos de planta. Participé en el desarrollo de una PWA en React y habilité el acceso remoto al ERP con Cloudflare.

**[EventProof MCP](https://github.com/diegomera1/eventproof-mcp)** comprueba si un asistente cita el clip correcto, evita contar dos veces la misma trayectoria y reconoce cuándo faltan datos. La demo de Python usa eventos sintéticos. Puedes [ejecutarla localmente](https://github.com/diegomera1/eventproof-mcp#quick-start) y revisar [las pruebas](https://github.com/diegomera1/eventproof-mcp/blob/0ab03019f33960aa3bf15897af3652d276defebc/tests/test_eventproof.py).

**Portafolio en desarrollo.** Las pruebas locales cubren reservas simultáneas en StayPilot, aislamiento entre empresas en EdgeDesk, citas y unidades de medida en AtlasAI y sincronización sin conexión en FieldOps. Uso datos sintéticos y asistencia de Codex para programar, documentar y probar estos proyectos. Los repositorios se mantienen privados durante la revisión.

</details>
