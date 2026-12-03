---
name: task-decomposition-and-planning
description: "Opdel en coding-opgave i små, afhængighedsbevidste og verificerbare trin. Brug ved flerfilsændringer, komplekse features, migrationer eller opgaver med flere quality gates."
---

# Formål

Skabe en implementeringsplan, hvor hvert trin har klart formål, afhængighed og validering, så omarbejde og unødvendig kontekst reduceres.

# Scope

## In scope

- Dekomponering af kendt scope.
- Afhængigheder, sekvensering, checkpoints og test/validation pr. trin.
- Identifikation af irreversible eller high-risk trin.

## Out of scope

- At opfinde krav, arkitektur eller domain rules.
- Implementation af planen som del af planlægningen.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.

# Workflow

1. Bekræft outcome og acceptance criteria.
2. Kortlæg tekniske afhængigheder og find de trin, der kan valideres isoleret.
3. Placer contract/schema/security-beslutninger før kode, der afhænger af dem.
4. Del implementation i små coherent steps med eksplicit input, output og check.
5. Læg irreversible eller produktionsnære trin sent og bag approval/recovery gates.
6. Afslut med integration/regression/Definition of Done-verifikation.

# Beslutningsregler

- Små opgaver skal have små planer; undgå ceremoniel planlægning.
- Et trin må ikke afhænge af en beslutning, der først træffes senere.
- Planlæg tests omkring risikofyldt adfærd, ikke som en generisk afsluttende note.
- Hold database migration/backfill, application rollout og destructive cleanup som separate trin, når de kan have forskellig rollback-egenskab.

# Guardrails

- Arbejd read-only som udgangspunkt. Foretag ikke kode-, data- eller konfigurationsændringer, medmindre brugeren eksplicit udvider opgaven til implementation.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.

# Usikkerhed og stopbetingelser

- Stop hvis planen kræver et uafklaret breaking contract, datatab, security-policyvalg eller produktionsgreb.
- Stop hvis en nødvendig afhængighed ikke kan identificeres med rimelig sikkerhed.

# Validering

- Hvert trin har konkret DoD eller check.
- Afhængighedsrækkefølgen er konsistent.
- Planen indeholder ingen urelaterede forbedringer.

# Output

Lever en nummereret plan. For hvert trin: `Mål`, `Berørte områder`, `Afhængigheder`, `Validering` og eventuel `Approval/stop gate`.
