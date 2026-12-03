---
name: frontend-architecture
description: "Design eller review frontend-struktur for component ansvar, state, data fetching, routing, forms og side effects. Brug ved nye views/features eller større frontend-refactoring."
---

# Formål

Holde UI-komponenter fokuserede, state entydigt ejet og domain logic adskilt fra presentation, samtidig med at projektets framework-patterns respekteres.

# Scope

## In scope

- Component boundaries og composition.
- Local/shared/server state ownership, derived state og side effects.
- Data fetching, routing, forms og loading/error/empty states.

## Out of scope

- At indføre nyt state-management framework uden dokumenteret behov.
- Visuelt design/accessibility audit; brug `ux-and-accessibility`.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.

# Workflow

1. Find framework/version og eksisterende representative patterns i repositoryet.
2. Kortlæg UI responsibility, data source og authoritative state owner for den nye/ændrede feature.
3. Hold derived state beregnet fra source state frem for duplikeret synchronization, når frameworket tillader det.
4. Placér side effects og data fetching i projektets etablerede lifecycle/service pattern.
5. Hold domain/business invariants ude af rent presentation-layer, medmindre repositoryets architecture eksplicit placerer dem der som ekstra feedback.
6. Design loading, empty, error og stale states samtidig med happy path.
7. Valider component/integration behavior med projektets tests.

# Beslutningsregler

- Følg frameworkets og repositoryets faktiske patterns; overfør ikke React/Vue/Angular-regler mekanisk mellem frameworks.
- Undgå to writable sources of truth for samme state.
- Shared/global state skal have flere reelle consumers eller lifecycle-behov; brug ikke global store som default.
- Component extraction skal skabe et meningsfuldt ansvar eller genbrug, ikke blot reducere line count.
- UI validation kan forbedre UX, men authoritative business/security validation skal stadig ligge på server/domain boundary.

# Guardrails

- Gennemfør reviewet read-only som udgangspunkt. Implementer ikke findings, medmindre brugeren eksplicit beder om rettelser.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.

# Usikkerhed og stopbetingelser

- Stop hvis korrekt state ownership eller domain boundary afhænger af et uafklaret architecture decision.
- Verificer framework-specific behavior i officiel dokumentation, hvis eksisterende codebase ikke afgør det.

# Validering

- Ingen duplicate writable state eller hidden side-effect cycle er introduceret.
- Relevant component/integration test dækker loading/error/empty og changed behavior.
- Structure matcher eksisterende project pattern eller har dokumenteret begrundelse.

# Output

Lever `Component responsibilities`, `State/data flow`, `Side effects`, `UI states`, `Tests` og eventuelle architecture decisions.
