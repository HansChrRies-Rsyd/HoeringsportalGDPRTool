---
name: data-modeling
description: "Design eller review logiske datamodeller, keys, relations og constraints. Brug ved nye entities/tables, domain invariants eller schemaændringer før migrationen designes."
---

# Formål

Omsætte domain concepts og invariants til en forståelig datamodel med stærk integritet, tydelige keys og bevidste normaliseringsvalg.

# Scope

## In scope

- Entities/value concepts, keys, relationships, cardinality og constraints.
- Nullability, uniqueness og domain invariants på data layer.
- Normalization/denormalization og lifecycle/privacy impact.

## Out of scope

- Physical migration execution; brug `database-migration-safety`.
- Index/performance tuning uden workload evidence.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.

# Workflow

1. Find domain terminology, authoritative business rules og eksisterende schema conventions.
2. Identificer entities, identifiers, relationships og invariants uafhængigt af UI-formen.
3. Definer keys, foreign keys, uniqueness, nullability og check constraints, hvor databasen kan håndhæve dem.
4. Normaliser for klarhed/integritet; denormaliser kun med dokumenteret workload/consistency strategy.
5. Vurder lifecycle, deletion/retention og sensitive-data impact.
6. Review konsekvens for queries, API contracts og migration før implementation.

# Beslutningsregler

- Brug database constraints til invariants, der skal holde uanset application code, når DB-teknologien kan udtrykke dem sikkert.
- Synthetic/surrogate keys og natural keys er designvalg; følg domain og repository conventions frem for en universel regel.
- Denormalization kræver en konsistens-/update-strategi og konkret performance/read-model behov.
- Nullability skal udtrykke domain semantics, ikke blot ORM-defaults.

# Guardrails

- Gennemfør reviewet read-only som udgangspunkt. Implementer ikke findings, medmindre brugeren eksplicit beder om rettelser.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.
- Udfør ikke irreversible eller produktionsrettede handlinger uden eksplicit autorisation, dokumenteret recovery-plan og tilstrækkelig evidens for konsekvensen.

# Usikkerhed og stopbetingelser

- Stop hvis centrale domain invariants eller entity identity er uafklaret.
- Stop hvis modellen kræver retention/deletion-policy for sensitive data, som ikke er besluttet.

# Validering

- Model og constraints kan udtrykke kendte invariants.
- Representative create/update/delete cases og uniqueness/cardinality edge cases er gennemgået.
- Migration- og query-impact er identificeret, men ikke skjult i modeling-opgaven.

# Output

Lever `Model`, `Keys/relations`, `Constraints/invariants`, `Normalization decisions`, `Lifecycle/privacy` og `Migration/query implications`.
