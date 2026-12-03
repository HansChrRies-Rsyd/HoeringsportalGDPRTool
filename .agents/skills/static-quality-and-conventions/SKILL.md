---
name: static-quality-and-conventions
description: "Kør og håndhæv repositoryets eksisterende formatter, lint, typecheck, compiler og static-analysis regler. Brug efter code changes eller ved eksplicit kvalitetsoprydning."
---

# Formål

Brug deterministiske project-native checks som source of truth for style/type/static quality uden at opfinde nye conventions eller skabe massive unrelated diffs.

# Scope

## In scope

- Formatter, lint, typecheck, compiler warnings og configured static analysis.
- Lokale conventions, når de er dokumenteret eller entydigt etableret.
- Minimal rettelse af failures forårsaget af in-scope change.

## Out of scope

- Arkitektur/code-review findings, som ikke er udtrykt af disse checks.
- Indførelse af nyt formatter/linter regime uden eksplicit opgave.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.

# Workflow

1. Find repositoryets package/build configuration og authoritative commands.
2. Kør target formatter/lint/type/compiler/static checks på relevant scope, hvis værktøjerne understøtter det.
3. Klassificer failures som forårsaget af current change, pre-existing eller unresolved.
4. Ret kun in-scope failures med mindst mulig diff.
5. Kør check igen og inspect diff for mass formatting/generated changes.

# Beslutningsregler

- Project configuration vinder over modelens style preference.
- Generated/vendor code må ikke manuelt formatteres, medmindre projektet dokumenterer det.
- Undgå repo-wide auto-fix i en lokal opgave, hvis det skaber unrelated changes.
- Compiler/type errors må ikke suppresses med broad ignore/`any`/disable rules uden eksplicit og begrundet beslutning.

# Guardrails

- Foretræk den mindst invasive ændring, der fuldt ud opfylder opgaven og bevarer eksisterende kontrakter, medmindre opgaven eksplicit kræver redesign eller breaking change.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.

# Usikkerhed og stopbetingelser

- Stop før config/rule-disable, hvis det er en global policyændring og ikke nødvendig for opgaven.
- Rapporter pre-existing failures separat i stedet for at ændre scope automatisk.

# Validering

- Samme authoritative check er kørt efter rettelsen.
- Final diff indeholder ikke unrelated mass-formatting.
- Ingen rule suppression er introduceret uden begrundelse.

# Output

Rapporter `Checks run`, `Observed failures`, `Fixed in scope`, `Pre-existing/unresolved` og `Final status`.
