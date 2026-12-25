<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/stellarator-mark-dark.svg">
    <img src="./assets/stellarator-mark-light.svg" alt="Stellarator" width="112">
  </picture>
</p>

<h1 align="center">Stellarator</h1>

<p align="center">
  <strong>Distribución abierta para desarrollo de software y operaciones con IA gobernada.</strong><br>
  Pensada para que bancos, gobierno e instituciones reguladas la adopten con tranquilidad.
</p>

<p align="center">
  <a href="https://stellarator-ai.org">stellarator-ai.org</a> ·
  <a href="https://stellarator-ai.org/security">Seguridad</a>
</p>

---

- **Stellarator Dev** gobierna los agentes que escriben código.
- **Stellarator Ops** gobierna los agentes que actúan en el negocio, a partir de una ontología que define qué objetos existen y qué acciones se permiten sobre ellos.

Stellarator integra piezas open source maduras en una distribución coherente, versionada y auditable, al estilo de una distribución Linux. Permite usar agentes de IA dentro del perímetro de la institución, con el modelo que cada equipo elija y con políticas que se aplican y se pueden demostrar.

> **Estado:** etapa temprana de diseño. La arquitectura y el gobierno del proyecto se están definiendo en abierto. Todavía no hay versiones para producción.

## Un núcleo, dos distribuciones

Stellarator Dev y Stellarator Ops comparten el mismo núcleo: ruteo entre modelos, políticas, identidad y auditoría. Una institución puede instalar una o las dos. El trabajo parte por el núcleo y Stellarator Dev; Stellarator Ops viene después.

## Componentes del núcleo y de Stellarator Dev

| Componente | Rol |
| --- | --- |
| **Lagrange** | Balance y ruteo entre modelos: locales, en la nube o propios, bajo una sola interfaz y con control de costos y cuotas. |
| **Faraday** | Perímetro y seguridad: identidad, políticas, filtrado de datos sensibles, auditoría y trazabilidad de cada interacción. |
| **Exocortex** | Experiencia de desarrollo, propia de Stellarator Dev: agentes de código, extensiones de IDE y la CLI `s9r`, conectados a Lagrange y Faraday. |

## Principios

- **Abierto de verdad.** Licencia Apache-2.0, contribuciones con DCO, sin núcleo cerrado ni funciones reservadas.
- **Agnóstico de modelo.** Funciona con modelos comerciales, abiertos o locales, incluso sin conexión a internet.
- **Cadena de suministro verificable.** Cada versión publica su SBOM y va firmada con Sigstore.
- **Gobierno por diseño.** Las políticas, la auditoría y la retención de datos son parte de la distribución, no un complemento.
- **Hecho para entornos regulados.** Alineado con la normativa chilena de protección de datos personales (Ley 21.719), ciberseguridad (Ley 21.663) y gestión de riesgo tecnológico de la CMF.

## Repositorios

| Repositorio | Contenido |
| --- | --- |
| [`stellarator`](https://github.com/stellarator-ai/stellarator) | Distribución: manifiestos de versión, documentación y releases. |
| [`s9r`](https://github.com/stellarator-ai/s9r) | CLI para instalar, configurar y operar Stellarator. |
| [`lagrange`](https://github.com/stellarator-ai/lagrange) · [`faraday`](https://github.com/stellarator-ai/faraday) · [`exocortex`](https://github.com/stellarator-ai/exocortex) | Un repositorio por componente. |
| [`governance`](https://github.com/stellarator-ai/governance) | Gobierno del proyecto, proceso de releases y guía de contribución. |

## Participa

- Lee la [guía de contribución](https://github.com/stellarator-ai/governance/blob/main/CONTRIBUTING.md) y el [código de conducta](https://github.com/stellarator-ai/governance/blob/main/CODE_OF_CONDUCT.md).
- Propón ideas y preguntas en [Discussions](https://github.com/orgs/stellarator-ai/discussions).
- Reporta vulnerabilidades de forma privada a **security@stellarator-ai.org**, nunca en un issue público.

---

<sub><strong>In English:</strong> Stellarator is an open, Linux-style distribution for governed AI in software development and operations, built so that banks, governments and regulated institutions can adopt it with confidence. Stellarator Dev governs coding agents and Stellarator Ops governs business agents through an ontology of permitted objects and actions, on a shared core. Apache-2.0 · model-agnostic · signed releases with SBOM.</sub>
