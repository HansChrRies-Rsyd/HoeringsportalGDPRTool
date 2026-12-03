---
name: api-contract-design
description: "Design eller review HTTP/REST/GraphQL og interne API-contracts for semantics, validation, errors, idempotency og compatibility. Brug ved nye eller ændrede endpoints/schemas."
---

# Formål

Skabe stabile og entydige contracts, der udtrykker domain semantics, validerer untrusted input og kan udvikles uden skjulte breaking changes.

# Scope

## In scope

- Request/response schemas, HTTP semantics/status codes, errors, pagination, idempotency og concurrency semantics.
- Validation, authorization boundary og compatibility.
- OpenAPI/schema artifacts, hvis projektet bruger dem.

## Out of scope

- Business logic implementation ud over hvad contractet kræver.
- At vælge REST vs GraphQL uden project context.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.

# Workflow

1. Find eksisterende API conventions, consumers og versioning policy.
2. Definer resource/operation semantics, inputs, outputs og side effects.
3. Vælg HTTP methods/status semantics eller tilsvarende protocol semantics korrekt.
4. Definer validation, error contract og authorization boundary.
5. Vurder idempotency, pagination, conditional requests/concurrency og retry behavior, hvor relevant.
6. Kontroller backward compatibility og opdater machine-readable schema/contract tests.

# Beslutningsregler

- Brug RFC 9110 semantics for HTTP frem for lokale antagelser.
- Brug et stabilt machine-readable error format; RFC 9457 er relevant for HTTP APIs, hvis projektet ikke allerede har et kompatibelt format.
- Breaking contract changes kræver eksplicit evolution/versioning plan.
- Authorization skal håndhæves server-side på den beskyttede resource/action; UI visibility er ikke en control.
- POST/retry-sensitive operations skal have tydelig idempotency-strategi, hvis clients kan retry.

# Guardrails

- Gennemfør reviewet read-only som udgangspunkt. Implementer ikke findings, medmindre brugeren eksplicit beder om rettelser.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.
- Udfør ikke irreversible eller produktionsrettede handlinger uden eksplicit autorisation, dokumenteret recovery-plan og tilstrækkelig evidens for konsekvensen.

# Usikkerhed og stopbetingelser

- Stop ved breaking change uden kendte consumers/migration path.
- Stop hvis data sensitivity eller authorization semantics ikke kan fastslås for et beskyttet endpoint.

# Validering

- Schema/spec og implementation er konsistente.
- Contract/negative tests dækker relevante status/error/auth cases.
- Backward compatibility er testet eller dokumenteret som bevidst breaking.

# Output

Lever contract-forslag eller findings med request/response, errors, auth, idempotency/pagination og compatibility. Angiv eksplicit breaking/non-breaking.
