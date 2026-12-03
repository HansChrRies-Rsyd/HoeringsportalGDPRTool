---
name: architecture-guardrails
description: "Vurder og styr placering af ansvar, lagdeling, modulgrænser og dependency direction. Brug ved nye features, større refactorings eller arkitektur-review."
---

# Formål

Bevare en sammenhængende arkitektur, hvor responsibilities er tydelige, dependencies går i den tilsigtede retning og nye abstractions kun introduceres med konkret behov.

# Scope

## In scope

- Separation of concerns, cohesion/coupling, dependency direction og modulgrænser.
- Placering af domain logic, side effects og integration boundaries.
- Afvigelser fra dokumenterede architecture decisions.

## Out of scope

- At påtvinge en bestemt arkitekturstil uanset repositoryet.
- Større redesign uden eksplicit opgave eller dokumenteret problem.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.

# Workflow

1. Find eksisterende architecture docs/ADR og representative modules.
2. Identificer ansvar og dependency direction for de berørte components.
3. Kontroller om ny funktionalitet placeres på den eksisterende authoritative boundary frem for der hvor det er lettest.
4. Vurder coupling, cycles, hidden side effects og duplication af business rules.
5. Foreslå mindste arkitekturkorrektion; kræv ADR kun ved architecturally significant beslutning.

# Beslutningsregler

- Foretræk high cohesion og low coupling frem for kunstig layer-count.
- Business/domain invariants skal ligge på en authoritative boundary, ikke kun i UI.
- Introducer ikke interfaces, services eller abstractions „for en sikkerheds skyld“ uden mindst to konkrete behov eller en dokumenteret boundary.
- Eksisterende mønster vinder normalt over et nyt pattern, medmindre mønstret er selve problemet.

# Guardrails

- Gennemfør reviewet read-only som udgangspunkt. Implementer ikke findings, medmindre brugeren eksplicit beder om rettelser.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.

# Usikkerhed og stopbetingelser

- Stop hvis korrekt placering afhænger af et uafklaret ownership/domain-boundary valg.
- Stop hvis anbefalingen reelt er et systemredesign uden for opgaven.

# Validering

- Ingen ny dependency cycle eller ubegrundet boundary crossing.
- Responsibilities kan beskrives entydigt.
- Relevant build/tests/architecture checks er observeret, hvis de findes.

# Output

Lever `Observation`, `Architecture impact`, `Rule/ADR evidence`, `Recommendation` og eventuel `Decision needed`.
