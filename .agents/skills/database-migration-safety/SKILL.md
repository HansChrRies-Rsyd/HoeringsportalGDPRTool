---
name: database-migration-safety
description: "Design eller review schema migrations for compatibility, locking, large data og recovery. Brug ved enhver database schemaændring, især i produktions- eller rolling-deployment miljøer."
---

# Formål

Gøre schemaændringer deploybare uden unødvendig downtime, datatab eller version incompatibility ved at bruge database-/tool-specifik evidens.

# Scope

## In scope

- DDL/schema change, expand-migrate-contract, nullability/defaults og index creation.
- Rolling deployment compatibility, lock/rewrite risk og migration scripts.
- Rollback/forward-fix strategy og representative dry-run.

## Out of scope

- Store data backfills; brug `data-migration-and-backfill`.
- Direkte production execution uden eksplicit release-autorisation.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.

# Workflow

1. Identificer database engine/version, migration tool og deployment model.
2. Inspect generated migration/DDL; antag ikke at ORM migration er sikker fordi den genereres.
3. Vurder backward/forward compatibility mellem old/new app-versioner og schema.
4. Vurder engine-specific locks, table rewrite, transaction support, defaults/nullability og data volume.
5. Brug expand-migrate-contract i flere releases, når en breaking change ikke kan være samtidig kompatibel.
6. Separér large backfill fra schema step og defer destructive cleanup til efter reconciliation.
7. Test migrationen på repræsentative data; dokumenter recovery/forward-fix og deployment order.

# Beslutningsregler

- Database behavior er engine/version-specifikt; verificer DDL semantics i officiel dokumentation/tool output.
- Undgå `DROP`, rename eller `NOT NULL`/type changes med data impact som one-step breaking deploy, medmindre compatibility og lock risk er dokumenteret acceptable.
- Runtime auto-migration fra application startup må kun bruges, hvis projektets deployment policy eksplicit accepterer dens concurrency/permission/recovery-risiko.
- Production migration identity skal have mindst nødvendige privileges og være adskilt fra normal application identity, hvor platformen understøtter det.

# Guardrails

- Gennemfør reviewet read-only som udgangspunkt. Implementer ikke findings, medmindre brugeren eksplicit beder om rettelser.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.
- Udfør ikke irreversible eller produktionsrettede handlinger uden eksplicit autorisation, dokumenteret recovery-plan og tilstrækkelig evidens for konsekvensen.

# Usikkerhed og stopbetingelser

- Stop hvis engine/version/data size eller rolling-deployment model er ukendt og kan ændre sikker migration path.
- Stop ved destructive step uden backup/recovery eller forward-fix strategi og eksplicit approval.

# Validering

- Generated SQL/DDL er reviewet.
- Migration er testet fra relevant current schema med repræsentative data.
- Old/new application compatibility og deployment order er verificeret.
- Post-migration integrity checks er defineret.

# Output

Lever `Migration phases`, `Compatibility`, `Lock/rewrite risk`, `Data impact`, `Recovery`, `Validation` og `Production stop gates`.
