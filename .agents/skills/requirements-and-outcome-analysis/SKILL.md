---
name: requirements-and-outcome-analysis
description: "Omsæt en udviklingsforespørgsel til et verificerbart outcome, krav og acceptkriterier. Brug før implementation, når krav er uklare, komplekse eller risikofyldte."
---

# Formål

Sikre at coding-agenten løser det rigtige problem ved at adskille outcome, funktionelle krav, kvalitetskrav, constraints, antagelser og acceptance criteria.

# Scope

## In scope

- Funktionelle og ikke-funktionelle krav.
- Actors, brugerrejser, forretningsregler, edge cases og negative scenarios.
- Testbare acceptance criteria og kendte antagelser.

## Out of scope

- Arkitekturvalg, hvis flere designs kan opfylde kravene.
- Implementation eller opfindelse af forretningsregler, der ikke er dokumenteret.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.

# Workflow

1. Formuler det tilsigtede outcome i bruger-/systemtermer uden at låse det til en implementation.
2. Identificer actors, inputs, outputs, state changes og eksterne afhængigheder.
3. Udled eksplicitte funktionelle krav og relevante quality attributes som security, reliability, performance og accessibility.
4. Saml uklarheder og antagelser; verificer dem mod issue/spec/repository, hvis muligt.
5. Formuler acceptance criteria med observerbar adfærd og relevante negative cases.
6. Marker hvilke krav der kræver produktejer, domæneejer eller anden menneskelig beslutning.

# Beslutningsregler

- Skeln mellem krav og foreslået implementation.
- Et acceptance criterion skal kunne verificeres gennem observerbar adfærd, test eller eksplicit manuel vurdering.
- Inferer ikke business rules fra eksisterende kode alene, hvis koden kan være den fejl, opgaven skal rette.
- Dokumenter konflikter mellem issue, spec, eksisterende tests og runtime-adfærd i stedet for skjult at vælge en kilde.

# Guardrails

- Arbejd read-only som udgangspunkt. Foretag ikke kode-, data- eller konfigurationsændringer, medmindre brugeren eksplicit udvider opgaven til implementation.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.

# Usikkerhed og stopbetingelser

- Stop ved modstridende autoritative krav, hvis valget vil ændre brugeradfærd, data eller public contract.
- Stop hvis et centralt begreb eller outcome har flere plausible betydninger, som ikke kan afgøres af repository-kontekst.

# Validering

- Hvert materielt krav har mindst et verifikationskriterium.
- Antagelser og unresolved decisions er tydeligt adskilt fra bekræftede krav.
- Kravsanalysen dikterer ikke unødigt en bestemt teknisk løsning.

# Output

Lever et kort `Outcome contract` med: outcome, actors, funktionelle krav, quality attributes, acceptance criteria, antagelser og uafklarede beslutninger.
