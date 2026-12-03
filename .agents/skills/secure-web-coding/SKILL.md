---
name: secure-web-coding
description: "Implementer eller review webkode mod relevante moderne web-security controls. Brug ved endpoints, forms, user input, sessions, data access, templates, uploads eller andre trust boundaries."
---

# Formål

Forebygge almindelige web-sårbarheder ved at håndhæve relevante controls på den rigtige boundary og verificere dem med tests/scanners, ikke kun checklist compliance.

# Scope

## In scope

- Access control, input validation, injection prevention, output encoding og secure defaults.
- Security configuration, cryptographic library use, exceptional conditions og sensitive data exposure.
- Security-relevante tests og static/dependency scanning, hvor tilgængeligt.

## Out of scope

- Fuld ASVS-certificering eller penetration test.
- At erstatte specialist-skills for auth, secrets, privacy eller supply chain ved dybe ændringer.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.

# Workflow

1. Kortlæg trust boundaries, external input og sensitive operations i den berørte kode.
2. Vælg kun security controls relevante for den faktiske change surface.
3. Kontroller server-side access control og deny-by-default behavior, hvor ressourcer er beskyttede.
4. Kontroller validation, parameterization/escaping/output encoding efter kontekst og sikre framework APIs.
5. Kontroller security configuration, crypto usage, error paths og sensitive data exposure.
6. Kør relevante tests/scanners og rapporter coverage og residual uncertainty.

# Beslutningsregler

- Brug parameterized queries/prepared APIs frem for string concatenation til SQL.
- Output encoding skal passe til sink/context; input validation er ikke en universel erstatning for output encoding.
- Access control skal verificeres på server-side resource/action boundary.
- Brug etablerede cryptographic libraries og project/platform primitives; implementer ikke egen crypto.
- Security headers, CSRF, CORS og cookie flags er relevante efter application architecture, ikke obligatoriske uden kontekst.
- ASVS kan bruges som verification reference, men skillen må ikke påstå ASVS compliance uden et eksplicit scoped assessment.

# Guardrails

- Gennemfør reviewet read-only som udgangspunkt. Implementer ikke findings, medmindre brugeren eksplicit beder om rettelser.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.
- Udfør ikke irreversible eller produktionsrettede handlinger uden eksplicit autorisation, dokumenteret recovery-plan og tilstrækkelig evidens for konsekvensen.

# Usikkerhed og stopbetingelser

- Stop ved uafklaret authorization model, cryptographic requirement eller high-impact trust boundary, der kræver specialist/designbeslutning.
- Stop hvis en foreslået shortcut fjerner en eksisterende security control uden dokumenteret erstatning.

# Validering

- Negative tests dækker relevante unauthorized/invalid/malicious inputs.
- Relevante static/dependency/security checks er kørt og observeret, hvis de findes.
- Ingen security finding lukkes alene fordi scanner er grøn.

# Output

Lever ved review findings med lokation, exploit/failure path, impact, evidens og fix. Ved implementation: kort security summary med controls og observerede checks.
