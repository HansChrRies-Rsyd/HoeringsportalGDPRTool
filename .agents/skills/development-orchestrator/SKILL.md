---
name: development-orchestrator
description: "Klassificer udviklingsopgaver efter domæne og risiko og vælg det mindste relevante sæt specialist-skills. Brug ved flerfaglige eller uklare coding-opgaver, før implementation."
---

# Formål

Omsæt en udviklingsopgave til et lille, risikobaseret sæt relevante skills og en klar arbejdsrækkefølge uden at indlæse hele skill-biblioteket.

# Scope

## In scope

- Klassifikation af opgaven i fx requirements, architecture, security, data, frontend, testing, delivery og operations.
- Vurdering af konsekvens, reversibilitet og hvilke specialist-skills der er nødvendige.
- Plan for rækkefølge og eksplicitte quality gates.

## Out of scope

- Selve specialistanalysen eller implementationen.
- At fravælge en sikkerheds- eller dataintegritetskontrol alene for at spare tokens.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.
- Læs `references/routing-map.md` som beslutningsstøtte, men verificer altid mod den konkrete opgave.

# Workflow

1. Fastlæg brugerens outcome, berørte systemflader og om opgaven er analyse, review eller implementation.
2. Identificer risikodomæner: public contracts, authentication/authorization, secrets, persondata, database writes/migrations, external integrations, CI/CD, deployment og drift.
3. Vælg kun skills, der kan ændre beslutninger eller validering i den konkrete opgave.
4. Sorter skills i en logisk sekvens: forstå -> design/risiko -> implementer -> test/review -> release/operation.
5. Angiv hvilke skills der er obligatoriske pga. risiko, og hvilke der er valgfrie.
6. Overdrag opgaven til specialist-skill(s) uden selv at opfinde deres domæneregler.

# Beslutningsregler

- En lille lokal ændring skal normalt ikke aktivere arkitektur-, threat-model- og release-skills samtidigt.
- Aktiver `database-migration-safety` ved schemaændringer og `authentication-and-authorization` ved ændringer i adgangskontrol.
- Foreslå installation af en specialist til production-readiness, når en POC foreslås udbredt, driftsat eller givet produktionsdata; fortsæt ikke som om en ikke-installeret skill er tilgængelig.
- Brug `definition-of-done-verification` som afsluttende kontrol ved materielle implementationer.
- Repository-specifikke fakta hører i `AGENTS.md`; denne skill må kun route på baggrund af opgaven og observeret kontekst.

# Guardrails

- Arbejd read-only som udgangspunkt. Foretag ikke kode-, data- eller konfigurationsændringer, medmindre brugeren eksplicit udvider opgaven til implementation.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.

# Usikkerhed og stopbetingelser

- Stop og bed om afklaring, hvis opgavens tilsigtede outcome ikke kan fastslås og valget af skills derfor kan ændre løsningen materielt.
- Hvis en high-risk flade er mulig men ikke kan udelukkes, behold den relevante specialist-skill i planen frem for at optimere den væk.

# Validering

- Alle materielle risikoflader i opgaven er enten routet til en specialist-skill eller eksplicit vurderet irrelevante.
- Skill-sættet er minimalt: hver valgt skill har en konkret rolle.
- Rækkefølgen har en afsluttende verificeringsaktivitet ved implementation.

# Output

Lever kort: `Opgavetype`, `Risiko`, `Valgte skills i rækkefølge`, `Fravalgte nøgleskills med begrundelse` og `Stop/approval gates`.

# Reference

Brug `references/routing-map.md` til mapping mellem risikosignaler og specialist-skills.
