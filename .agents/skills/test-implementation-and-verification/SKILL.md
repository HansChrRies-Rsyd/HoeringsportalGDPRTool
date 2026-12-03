---
name: test-implementation-and-verification
description: "Skriv og kør robuste automated tests for changed behavior i projektets eksisterende testframework. Brug ved feature/fix/refactor, når konkrete regression tests skal implementeres og verificeres."
---

# Formål

Implementere tests, der fejler ved realistiske regressioner og validerer observable behavior uden unødvendig coupling til implementation details.

# Scope

## In scope

- Unit/integration/contract/component/E2E tests i eksisterende testarkitektur.
- Fixtures/testdata, deterministic async/time behavior og relevante negative cases.
- Eksekvering og fortolkning af testresultater.

## Out of scope

- At omskrive production behavior for at få testen grøn, medmindre opgaven eksplicit er et bugfix.
- At erstatte real boundary med en mock, når boundary behavior er det, der skal testes.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.

# Workflow

1. Forstå acceptance criterion og den konkrete regression/failure, testen skal opdage.
2. Find nærmeste eksisterende testpattern og test harness.
3. Vælg assertions på observable outputs/state/side effects.
4. Implementer minimal fixture og undgå time sleeps/randomness/global shared state.
5. Lav mindst relevante positive, negative og boundary cases.
6. Kør target test; ved failure undersøg root cause før kode/test ændres.
7. Kør passende nærliggende regression suite.

# Beslutningsregler

- Testen skal kunne forklare hvilken regression den beskytter imod.
- Mocks/fakes skal ligge ved reelle boundaries og må ikke blot spejle implementationen.
- Brug deterministic clocks/schedulers/fakes frem for `sleep`, når frameworket tillader det.
- Ændr ikke expected values alene fordi implementationen nu producerer noget andet; verificer først desired behavior.
- Kald aldrig en test bestået uden observeret run.

# Guardrails

- Foretræk den mindst invasive ændring, der fuldt ud opfylder opgaven og bevarer eksisterende kontrakter, medmindre opgaven eksplicit kræver redesign eller breaking change.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.

# Usikkerhed og stopbetingelser

- Stop hvis expected behavior er i konflikt med spec/existing authoritative tests og konflikten ikke kan afgøres.
- Stop hvis testen kræver production credentials/data eller destructive external access.

# Validering

- Target test er set fejle mod den defekte path, når det praktisk og sikkert kan demonstreres, og passerer efter fix.
- Relevant regression suite er observeret.
- Ingen flaky time/network dependency er introduceret uden begrundelse.

# Output

Rapporter `Tests added/changed`, `Regression protected`, `Commands run`, `Observed results` og `Unverified areas`.
