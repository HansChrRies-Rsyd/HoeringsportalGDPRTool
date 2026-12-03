---
name: secure-error-handling-and-logging
description: "Implementer eller review sikre error responses og diagnostic logging. Brug ved exception handling, API errors, audit/security events, telemetry eller logging af sensitive flows."
---

# Formål

Give clients stabile og ikke-lækkende fejl, mens drift får struktureret, korrelerbar og tilstrækkelig telemetry uden secrets eller unødvendig persondata.

# Scope

## In scope

- Exception mapping, client-facing errors og correlation identifiers.
- Structured logging, security/audit events og log injection.
- Sensitive data filtering og operational diagnostics.

## Out of scope

- At logge hele payloads som default.
- At bruge logging som erstatning for authorization eller validation.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.

# Workflow

1. Klassificer fejl i expected/domain, validation/auth, dependency og unexpected/internal.
2. Definer stabil client error contract uden stack trace, SQL, secrets eller intern topology.
3. Log intern fejl med correlation/request context og minimal nødvendig data.
4. Sanitize/encode untrusted data i logs og undgå control-character/log injection.
5. Definer security/audit events og severity ud fra operationsbehov.
6. Test representative error paths og verificer faktisk log/output.

# Beslutningsregler

- Returner ikke raw exception/stack trace til untrusted clients.
- Log aldrig credentials, session tokens, encryption keys eller unødvendig sensitive data.
- Correlation ID må ikke være en auth secret og skal kunne spores end-to-end uden at afsløre identity unødigt.
- For HTTP APIs kan RFC 9457 bruges til machine-readable errors, hvis projektets contract tillader det.
- Logging failure må normalt ikke nedtage kerneflowet; security/audit requirements kan dog kræve fail-closed i specifikke flows og skal være dokumenteret.

# Guardrails

- Gennemfør reviewet read-only som udgangspunkt. Implementer ikke findings, medmindre brugeren eksplicit beder om rettelser.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.
- Udfør ikke irreversible eller produktionsrettede handlinger uden eksplicit autorisation, dokumenteret recovery-plan og tilstrækkelig evidens for konsekvensen.

# Usikkerhed og stopbetingelser

- Stop hvis organisationens audit/log retention policy er nødvendig for et security-critical flow men ikke kendt.
- Stop ved forslag om at logge secrets/full sensitive payload for debugging.

# Validering

- Client responses indeholder ikke intern/sensitiv diagnostic detail.
- Representative logs er inspiceret for redaction, structure og correlation.
- Error tests dækker expected og unexpected paths.

# Output

Lever `Error contract`, `Logging events`, `Sensitive-data controls`, `Correlation`, `Tests` og eventuelle policy unknowns.
