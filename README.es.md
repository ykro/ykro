[English](README.md) · Español

Soy Adrián Catalán (alias `ykro`). Trabajo en arquitectura cloud, inteligencia artificial aplicada e ingeniería de software agéntica, y creo cursos online y series técnicas en video. Si quieres conversar sobre sistemas de IA en producción, fine-tuning de modelos pequeños o educación técnica, escríbeme a `adriancatalan@gmail.com`. También escribo en [Substack](https://ykro1.substack.com/) y publico material técnico en [YouTube](https://www.youtube.com/@AdrianCatalan).

Trabajo como Principal AI Architect y Forward Deployed Engineer (FDE) en [potenzIA](https://www.potenzia.tech/), donde me integro directamente con equipos de ingeniería para llevar sistemas cloud-native y de IA generativa de prototipo a producción. También dirijo el [Innovation Lab](https://github.com/ykro/innovation-lab) y los postgrados en Diseño y Desarrollo de Software (PDDS) y Emprendimiento e Innovación Tecnológica (PEIT) en Universidad Galileo, y soy Google Developer Expert (GDE) desde hace más de diez años.

## Proyectos

- Construí [Tzij](https://github.com/ykro/tzij), un traductor neuronal español ↔ k'iche' que combina Gemma 4 E4B afinado con LoRA, recuperación híbrida BM25 + vectorial y decodificación Minimum Bayes Risk sobre GPUs L4 en Cloud Run con escala a cero.
- Construí [Escudo](https://github.com/ykro/escudo), una arquitectura de referencia de seguros vehiculares diseñada para agentes que expone las mismas capacidades desde una app Android (AppFunctions), una tienda WebMCP y un servidor MCP, delegando flujos a socios vía A2A con aprobación biométrica humana.
- Construí [Encargo](https://github.com/ykro/encargo), un agente autónomo de compras sobre Cloud Run y Vertex AI que contrasta tiendas web opacas con tiendas listas para agentes mediante perfiles UCP, feeds schema.org y mandatos de pago AP2 firmados con Passkeys.
- Construí [Cover Letter (Rango)](https://github.com/ykro/coverletter-gemma), un asistente de carta de presentación y negociación salarial con arquitectura de cerebro dividido: mantiene los datos salariales en el navegador y en un modelo privado Gemma 4 E2B / Qwen 3.5 2B vía Ollama en Cloud Run protegido por IAM, enviando solo un payload redactado a Gemini.
- Mantengo [AI Native Dev](https://github.com/ykro/ai-native-dev), laboratorios y harnesses prácticos para desarrolladores que adoptan coding agents, servidores MCP, contratos y evaluación determinista.

## Últimos cursos online

Además de estos cursos, publico demos y charlas en [YouTube](https://www.youtube.com/@AdrianCatalan).

- [AI Native Dev (AI Native Campus)](https://ai-native-campus.vercel.app) — **Gratis**, a tu ritmo (31 clases y 4 proyectos con evaluación automática) sobre ingeniería de software agéntica.
- [De piloto a producción: Forward Deployed Engineer con IA](https://www.udemy.com/course/de-piloto-a-produccion-forward-deployed-engineer-con-ia/?referralCode=52930E9932E37F8EDFCB) (Udemy) — Flujos de trabajo de un FDE, desde el descubrimiento con clientes hasta despliegues de IA en producción.
- [Crea tu backend con FastAPI y Python asistido por IA](https://www.udemy.com/course/backend-fastapi-con-ia/?referralCode=50F0FCA08C8B60ED1771) (Udemy) — APIs, SQLite/PostgreSQL, autenticación, concurrencia y despliegue en la nube con coding agents.
- [Crea tu frontend con React y Next.js asistido por IA](https://www.udemy.com/course/frontend-react-nextjs-con-ia/?referralCode=D4B817AEF08F7E784FA2) (Udemy) — Aplicaciones modernas en React y Next.js construidas y verificadas con flujos asistidos por IA.
- [Apps Android que entiendes: Kotlin y Compose + IA](https://go.hotmart.com/J108434664R) (Hotmart) — Aplicaciones nativas en Kotlin y Jetpack Compose con manejo de estado y sincronización en la nube.
- [Clientes, no prompts: IA para equipos comerciales](https://go.hotmart.com/V108091152P) (Hotmart) — Flujos prácticos de IA aplicada para equipos de ventas y PyMEs.
- [Idea to App: crea tu idea con IA sin saber programar](https://adriancatalan.hotmart.host/idea-to-app) (Hotmart) — Cómo llevar una idea de producto a una aplicación web funcional usando herramientas de IA.
- [IA Generativa para Profesionales: Guía Práctica con Demos](https://www.udemy.com/course/iagen-profesionales-nocode/?referralCode=76BC7495C1ACB36F8515) (Udemy) — Guía práctica de IA generativa con demos en vivo para profesionales no técnicos.

## Field Guides

- [JAX & OpenXLA Field Guide](https://github.com/ykro/jax-openxla-field-guide) y [JAX & ML para Software Devs](https://github.com/ykro/jax-ml-for-software-devs-field-guide) — dos series abiertas en español basadas en código sobre `@jax.jit`, Flax NNX, Keras 3, post-training con GRPO y TorchTPU.
- [Servir modelos abiertos con vLLM y Gemma](https://github.com/ykro/vllm-for-software-devs-field-guide) — benchmarks y laboratorios sobre memoria KV-cache, cuantización INT4, continuous batching, salidas estructuradas y despliegues en GPU en Cloud Run.
- [Codelabs 2027](https://github.com/ykro/codelabs-2027) — talleres autoguiados de fine-tuning LoRA de Gemma 4, servidores MCP en Python y redacción local de PII en el navegador con WebGPU.
