---
name: change-scope-control
description: "Afgræns en kodeændring til det nødvendige scope og identificer direkte følgeændringer. Brug ved feature-, fix- og refactoring-opgaver for at undgå opportunistiske diffs."
---

# Formål

Skelne mellem nødvendige ændringer, direkte følgeændringer og urelaterede forbedringer, så diffen forbliver reviewbar og regressionsrisikoen lav.

# Scope

## In scope

- Klassifikation af foreslåede filer/ændringer.
- Identifikation af direkte contract-, test- eller build-følger.
- Kontrol af utilsigtet scope creep i den endelige diff.

## Out of scope

- Prioritering af en separat teknisk-gældsbacklog.
- At skjule nødvendige følgeændringer for at holde diffen kunstigt lille.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.

# Workflow

1. Definer den minimale adfærdsændring, opgaven kræver.
2. Klassificer kandidater som `required`, `direct consequence` eller `unrelated`.
3. Begrund hver `direct consequence` via contract, compiler/test failure, schema, caller eller tilsvarende evidens.
4. Flyt `unrelated` forbedringer ud af opgaven.
5. Efter implementation: gennemgå diffen og kontroller at hver materiel ændring kan spores til scope.

# Beslutningsregler

- Kosmetisk cleanup i nabokode er ikke en direkte følge.
- En nødvendig test-, type-, contract- eller migrationændring er legitim scope, hvis den direkte skyldes opgaven.
- Hvis en lille feature kræver bred arkitekturændring, stop og synliggør det som scope/risk-beslutning.

# Guardrails

- Arbejd read-only som udgangspunkt. Foretag ikke kode-, data- eller konfigurationsændringer, medmindre brugeren eksplicit udvider opgaven til implementation.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.

# Usikkerhed og stopbetingelser

- Stop ved scope-udvidelse, der ændrer public behavior, schema, auth, dependencies eller deployment uden at det er en nødvendig konsekvens af opgaven.

# Validering

- Hver ændret fil kan knyttes til required/direct consequence.
- Ingen unrelated refactor/formatting er blandet ind.
- Acceptance criteria kan stadig opfyldes med det valgte scope.

# Output

Lever `Required`, `Direct consequences`, `Excluded` og eventuelle `Scope decisions`.
