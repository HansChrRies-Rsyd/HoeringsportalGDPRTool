# focus routing map

Brug kun denne fil, når `development-orchestrator` er aktiv. Vælg det mindste installerede skill-sæt, der kan ændre beslutning eller validering.

| Signal i opgaven | Aktivér mindst | Overvej desuden |
|---|---|---|
| Uklare krav eller outcome | `requirements-and-outcome-analysis` | `task-decomposition-and-planning` |
| Flere moduler eller uklar blast radius | `task-decomposition-and-planning` | `architecture-guardrails`, `change-scope-control` |
| Nyt eller ændret API-contract | `api-contract-design` | `secure-web-coding`, `testing-strategy` |
| Authentication eller authorization | `authentication-and-authorization` | `threat-modeling`, `secure-web-coding` |
| Secrets eller credential-konfiguration | `secrets-and-secure-configuration` | `codex-safe-execution` |
| Persondata eller sensitive data | `secure-web-coding` | `secure-error-handling-and-logging`, `threat-modeling` |
| Schemaændring | `database-migration-safety` | `data-modeling`, `data-integrity-and-transactions` |
| Concurrency eller write-integritet | `data-integrity-and-transactions` | `testing-strategy`, `test-implementation-and-verification` |
| Frontend state, komponent eller navigation | `frontend-architecture` | `ux-and-accessibility`, `testing-strategy` |
| Fejl eller uklar runtime-adfærd | `debugging-and-root-cause-analysis` | relevant security/data/frontend-specialist |
| Pull request eller diff-review | `code-review` | specialist-skill for den berørte risikoflade |
| Toolchain, setup eller lokal/CI-afvigelse | `environment-and-reproducibility` | `static-quality-and-conventions` |
| Materiel implementation afsluttes | `definition-of-done-verification` | `code-review`, `documentation-and-knowledge-maintenance` |

## Ikke-installerede specialistskills

Foreslå installation, når opgaven konkret kræver et område, som ikke dækkes tilstrækkeligt, eksempelvis CI/CD, supply-chain security, API-versionering, performance, eksterne integrationer, feature flags eller store data-backfills. Installér dem ikke automatisk uden brugerens accept.

## Afslutning

Ved materiel implementation bruges `definition-of-done-verification` efter relevante tests og reviews. Orchestratoren erstatter ikke specialistens egne guardrails.
