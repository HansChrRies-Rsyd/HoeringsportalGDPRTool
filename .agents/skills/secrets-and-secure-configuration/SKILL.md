---
name: secrets-and-secure-configuration
description: "Implementer eller review håndtering af secrets og sikker environment-specific configuration. Brug ved credentials, API keys, tokens, connection strings, certificates eller config med sikkerhedsimpact."
---

# Formål

Holde secrets ude af source, logs og artifacts, begrænse access, understøtte rotation og sikre at config defaults ikke svækker sikkerheden.

# Scope

## In scope

- Secret storage/delivery, least privilege, rotation/revocation og placeholders.
- Environment-specific configuration og sikre defaults.
- Accidental secret exposure i commits, logs eller build artifacts.

## Out of scope

- Valg af enterprise secret manager uden organisationskrav.
- At behandle ikke-sensitive config som secrets uden grund.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.

# Workflow

1. Klassificer config-værdier som secret/sensitive/non-secret ud fra reel konsekvens.
2. Find alle write/read/log/build paths for relevante secrets.
3. Brug project/platform secret mechanism og inject ved runtime/build uden at committe secret value.
4. Begræns access scope og dokumenter rotation/revocation path.
5. Ved mistænkt exposure: behandl secret som kompromitteret; revoke/rotate og fjern fra history/artifacts efter organisationens incident-process.
6. Valider at tests/examples bruger placeholders eller test credentials uden production access.

# Beslutningsregler

- Hardcod aldrig production secrets eller realistiske credentials i source, tests, docs eller examples.
- Maskering i Git-history er ikke nok efter exposure; credential skal normalt revoke/rotate.
- Secrets må ikke skrives til application logs, error responses eller telemetry.
- Environment variables er en transportmekanisme, ikke automatisk en sikker secret store; følg platformens threat model.
- Default config må ikke silently disable auth/TLS/validation i production.

# Guardrails

- Gennemfør reviewet read-only som udgangspunkt. Implementer ikke findings, medmindre brugeren eksplicit beder om rettelser.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.
- Udfør ikke irreversible eller produktionsrettede handlinger uden eksplicit autorisation, dokumenteret recovery-plan og tilstrækkelig evidens for konsekvensen.

# Usikkerhed og stopbetingelser

- Stop før visning, kopiering eller transmission af et faktisk secret.
- Eskalér mistænkt production credential exposure som incident i stedet for blot code cleanup.

# Validering

- Secret scanning/config tests er kørt hvis tilgængeligt.
- Source/build/log paths indeholder ikke secret values.
- Rotation/revocation og access scope er dokumenteret for high-impact secrets.

# Output

Rapporter `Secret/config`, `Storage/delivery`, `Exposure paths`, `Rotation/revocation`, `Checks` og eventuelle incidents/owner decisions.
