---
name: definition-of-done-verification
description: "Verificer om en coding-opgave faktisk er færdig ud fra acceptance criteria og observerede checks. Brug efter implementation eller før merge/release som afsluttende quality gate."
---

# Formål

Adskille „kode er skrevet“ fra „opgaven er verificeret“ ved at mappe krav til observerbar evidens og synliggøre resterende usikkerhed.

# Scope

## In scope

- Acceptance criteria, build/test/lint/type/static/security checks, diff review og relevante smoke tests.
- Status for coverage og checks, der ikke kunne udføres.
- Verifikation af dokumentation/migrations-/release-noter, når de er del af DoD.

## Out of scope

- At opfinde acceptance criteria efter implementationen.
- At rette failures automatisk under selve verifikationen.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.

# Workflow

1. Saml outcome, acceptance criteria og repositoryets Definition of Done.
2. Map hvert kriterium til en konkret test, check eller manuel observation.
3. Kør kun relevante repository-native checks og registrer faktisk resultat.
4. Gennemgå final diff for utilsigtede ændringer og manglende artifacts.
5. Klassificer resultatet som `Done`, `Not done` eller `Partially verified` uden at skjule unavailable checks.

# Beslutningsregler

- Et grønt build beviser ikke funktionel korrekthed, hvis acceptance criteria ikke er testet.
- Unavailable/skipped checks er ikke passes.
- Manuel eller visuel verification skal beskrive hvad der faktisk blev observeret.
- High-risk ændringer må ikke markeres `Done`, hvis et krævet safety/compatibility check mangler.

# Guardrails

- Gennemfør reviewet read-only som udgangspunkt. Implementer ikke findings, medmindre brugeren eksplicit beder om rettelser.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.

# Usikkerhed og stopbetingelser

- Brug `Partially verified`, hvis nødvendig evidens mangler men det resterende scope kan beskrives præcist.
- Stop før `Done`, hvis en required check fejler eller acceptance criterion ikke kan demonstreres.

# Validering

- Hvert acceptance criterion har en status og evidenskilde.
- Alle checks har status `passed`, `failed`, `skipped` eller `unavailable`.
- Final diff er gennemgået for scope og unintended effects.

# Output

Lever: `Verdict`, `Acceptance criteria evidence`, `Checks`, `Diff review`, `Ikke verificeret` og `Residual risk`.
