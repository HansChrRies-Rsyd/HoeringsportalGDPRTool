---
name: data-integrity-and-transactions
description: "Design eller review write paths for transactions, concurrency, idempotency og invariants. Brug ved create/update/delete, race conditions eller koordinering mellem database og eksterne services."
---

# Formål

Bevare domain invariants under concurrency og partial failure ved at definere korrekt atomic boundary, isolation/locking og idempotency.

# Scope

## In scope

- Transaction boundaries, isolation, constraints og concurrency control.
- Optimistic/pessimistic locking og lost-update prevention.
- Idempotency og consistency mellem DB og external side effects.

## Out of scope

- Distributed ACID antagelser på tværs af uafhængige services.
- Database migration design.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.

# Workflow

1. Definer invariants og hvilke state changes der skal være atomare.
2. Identificer concurrent actors og mulige anomalies: lost update, write skew, duplicates, stale read eller double-submit.
3. Vælg database transaction/isolation/locking strategy ud fra engine semantics og contention.
4. Brug database constraints som sidste integritetsgrænse, hvor relevant.
5. For external side effects: definer idempotency og brug fx outbox/saga/compensation, når en enkelt transaction ikke kan omfatte begge systems.
6. Test concurrent/retry/partial-failure scenarios.

# Beslutningsregler

- Antag ikke at default isolation beskytter mod alle domain anomalies; verificer engine semantics.
- Retries skal kun genkøre operations sikkert, når operationen eller idempotency layer tillader det.
- Hold transactions så korte som correctness tillader; undgå network calls inde i DB transaction uden dokumenteret behov.
- En external API call og DB commit er ikke automatisk atomic; design explicit consistency.

# Guardrails

- Gennemfør reviewet read-only som udgangspunkt. Implementer ikke findings, medmindre brugeren eksplicit beder om rettelser.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.
- Udfør ikke irreversible eller produktionsrettede handlinger uden eksplicit autorisation, dokumenteret recovery-plan og tilstrækkelig evidens for konsekvensen.

# Usikkerhed og stopbetingelser

- Stop hvis invarianten eller allowed conflict resolution er uafklaret.
- Stop hvis en løsning forudsætter distributed transaction semantics, som platformen ikke dokumenterer.

# Validering

- Concurrent tests eller deterministic simulation dækker relevant anomaly.
- DB constraints/invariants er testet på failure path.
- Retry/idempotency behavior er demonstreret for duplicate request/event.

# Output

Lever `Invariant`, `Atomic boundary`, `Concurrency hazards`, `Isolation/locking`, `Idempotency/external consistency`, `Tests`.
