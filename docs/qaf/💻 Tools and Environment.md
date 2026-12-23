# 💻 Tools and Environment

*Tools and platforms should support efficient, reproducible, and sustainable development, analysis, and delivery.*

**Success Criteria:** Tools and environment are fit for purpose, stable, reproducible, and support best practice.

* **RED:** Tools unsuitable or unstable, preventing good practice
* **AMBER:** Tools adequate but lacking in some key aspects.
* **GREEN:** Tools and environment fully support modern, reproducible development.
* **NA:** Only if project involves no development.

### Good Practice Guidance

| MSC | Good Practice |
| --- | --- |
| MUST | <ul><li>When setting up a project environment, confirm that it supports:<ul><li><strong>Functional needs</strong> – the concrete features and tools required to build, test, and deliver your model / analysis.</li><li><strong>Non-functional needs</strong> – the qualities that determine how well the environment works in practice, such as performance, robustness, auditability, and compliance.</li></ul></li><li>Refer to the [checklist](./%F0%9F%92%BB%20Tools%20and%20Environment.md) below.</li></ul> |
| MUST | Members of development team have the required permissions and are able to access and use all platforms / tools that they need. |
| MUST | Know how to log, track and escalate issues with your development environment. |
| SHOULD | <ul><li>Plan ahead for the full lifecycle of the project. Anticipate how tooling and platform requirements may evolve over time, from initial exploration through development and into production deployment. Identify any dependencies early and ensure that the necessary capabilities will be in place when needed.</li><li>This may involve mapping out a migration path, for example from scratch or prototype environments, to development platforms, and finally to production systems, with appropriate checks and controls at each stage</li></ul> |
| SHOULD | Identify any dependencies on other teams and the service level agreements (SLAs) governing turnaround times for tool / platform support and/or development. |
| SHOULD | Utilise platforms that conform to current NHSE / D&A platform and tech strategy (e.g. 'FDP by default') |
| SHOULD | Prefer tools that are well-supported and commonly used, avoiding reliance on niche skills. |
| SHOULD | <ul><li>Where incorporating dependencies, prefer use of well-maintained, open-source, and platform-agnostic tools / packages.</li><li>Consider platform longevity and whether future migration may be needed.</li></ul> |
| COULD | Continually review the suitability of your tools and environment through the project lifecycle, optimising where you can and sharing found good practice with other project teams. |

#### Checklist for tools & platform functionality

| MSC | Checklist |
| --- | --- |
| MUST | Tools and platforms must support the following:<ul><li>Code development environments that accommodate the tools and languages being adopted.</li><li>Delivery of outputs in the required formats and locations.</li><li>Connection to required data sources.</li><li>Adequate memory, storage, and compute for all stages of the project.</li><li>Implementation of agreed coding standards.</li><li>Collaborative development, including pair programming, peer review, and shared environments to enable parallel working on the code base.</li><li>Testing and debugging without risk of impacting production systems.</li><li>Management of packages, dependencies, and environments, ensuring reproducibility and stability across development and production.</li><li>Transition from prototyping to production-quality code (e.g. moving from notebooks to tested, version-controlled scripts).</li><li>Secure handling of data and credentials.</li></ul> |
| SHOULD | Tools and platforms should support the following:<ul><li>Modern code development practices, ideally including tools such as LLM code assistants or copilots.</li><li>Automated enforcement of coding standards, using tools such as autocomplete, linters, and integrated testing frameworks.</li><li>Reproducibility, transparency, and automation, for example via public or internal Git repositories, RAP (Reproducible Analytical Pipelines) standards, and support for pipelines, scheduled jobs, triggers, and alerts.</li><li>Robust testing practices, including unit testing, integration testing, test data management, and automated test execution as part of CI/CD pipelines.</li><li>Collaboration features such as code review, version control workflows, and integrated documentation.</li><li>Monitoring and observability, including tools to track performance, detect errors, and support ongoing maintenance.</li></ul> |

#### Further resources

Further guidance on environment configuration is available in the Government Analysis Function’s ‘Duck Book’:

* [High-level checklist](https://best-practice-and-impact.github.io/qa-of-code-guidance/checklists.html)
* [Detailed configuration guidance](https://best-practice-and-impact.github.io/qa-of-code-guidance/configuration.html)