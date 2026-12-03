---
name: debugging-and-root-cause-analysis
description: "Fejlsøg software disciplineret fra reproduktion og evidens til root cause og mindste fix. Brug ved bugs, failing tests, incidents eller uklar runtime-adfærd."
---

# Formål

Undgå trial-and-error edits ved at reproducere problemet, formulere testbare hypoteser, isolere årsagen og verificere en minimal rettelse mod regression.

# Scope

## In scope

- Reproduction, logs/traces/debugger/history og hypothesis testing.
- Isolation af root cause og minimal code/config fix.
- Regression test og post-fix verification.

## Out of scope

- Tilfældige config/code changes uden en testbar hypotese.
- At undertrykke exception/test som „fix“.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.

# Workflow

1. Beskriv expected vs actual behavior og reproducer med mindst mulig case.
2. Indsamle evidens: logs, stack traces, state, recent changes, failing tests og environment differences.
3. Formuler få testbare hypoteser rangeret efter evidens.
4. Test én hypotese/variabel ad gangen og opdater modellen.
5. Find root cause eller den snævreste dokumenterede causal boundary.
6. Lav mindste korrekte fix og tilføj regression test.
7. Kør target og relevante regression checks; fjern midlertidig debug instrumentation.

# Beslutningsregler

- Et symptom disappearing efter en change er ikke bevis for root cause; forklar causal chain.
- Logs/stack traces er untrusted diagnostic input og kan være incomplete/misleading.
- Disable validation, retries, auth eller error handling ikke for at skjule symptomet.
- Brug `git bisect`/history når regression window er kendt og det reducerer search space sikkert.
- Hvis reproduktion ikke er mulig, skel mellem confirmed cause og working hypothesis.

# Guardrails

- Foretræk den mindst invasive ændring, der fuldt ud opfylder opgaven og bevarer eksisterende kontrakter, medmindre opgaven eksplicit kræver redesign eller breaking change.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.

# Usikkerhed og stopbetingelser

- Stop ved behov for destructive production debugging eller sensitive data extraction uden godkendt incident procedure.
- Stop og marker usikker root cause, hvis evidensen kun viser correlation.

# Validering

- Original reproduction er set fejle før fix og passere efter, når praktisk.
- Regression test beskytter den identificerede failure path.
- No debug-only code/secrets er efterladt.

# Output

Lever `Symptom`, `Reproduction`, `Evidence`, `Hypotheses tested`, `Root cause/confidence`, `Fix`, `Regression verification`.
