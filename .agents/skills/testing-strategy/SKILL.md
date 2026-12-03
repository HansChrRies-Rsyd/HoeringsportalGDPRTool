---
name: testing-strategy
description: "Vælg den mindste risikobaserede kombination af automated tests for en coding-ændring. Brug før eller under implementation, når testniveauer og coverage skal planlægges."
---

# Formål

Matche tests til failure modes og system boundaries frem for at kræve alle testtyper eller optimere efter et mekanisk coverage-tal.

# Scope

## In scope

- Unit, integration, contract, component og end-to-end testbehov.
- Positive/negative/boundary/failure scenarios.
- Test data, determinism og placering i eksisterende testarkitektur.

## Out of scope

- Implementation af tests; brug `test-implementation-and-verification`.
- At fastsætte et universelt procentuelt coverage-mål.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.

# Workflow

1. Identificer changed behavior, contracts og failure modes.
2. Klassificer hvilke risici kan verificeres isoleret og hvilke kræver real boundary/integration.
3. Vælg det laveste testniveau, der kan bevise hver risikofyldt adfærd uden at mocke det, der faktisk skal verificeres.
4. Tilføj negative, boundary og partial-failure cases proportionalt med risiko.
5. Undgå duplikerede tests på flere niveauer uden separat værdi.
6. Definer hvilke eksisterende regressionssuites der skal genkøres.

# Beslutningsregler

- Test strategy skal tage udgangspunkt i observable behavior og failure modes.
- Brug integration/contract test når correctness afhænger af database/protocol/framework behavior, som en unit mock ville skjule.
- E2E er dyrt og skal bruges til kritiske user journeys/boundaries, ikke som default til alle cases.
- Code coverage er et signal, ikke Definition of Done alene.

# Guardrails

- Arbejd read-only som udgangspunkt. Foretag ikke kode-, data- eller konfigurationsændringer, medmindre brugeren eksplicit udvider opgaven til implementation.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.

# Usikkerhed og stopbetingelser

- Stop hvis desired behavior/acceptance criteria er for uklare til at definere en meningsfuld test oracle.

# Validering

- Hver materiel risk/failure mode har en foreslået verification.
- Testniveauet matcher den boundary, der skal bevises.
- Planen undgår unødvendig overlap.

# Output

Lever en `Test matrix`: behavior/risk, test level, scenario, assertion/oracle og hvorfor dette niveau er nødvendigt.
