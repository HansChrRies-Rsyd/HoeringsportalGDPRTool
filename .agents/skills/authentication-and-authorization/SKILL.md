---
name: authentication-and-authorization
description: "Design, implementer eller review authentication, sessions/tokens og authorization. Brug ved login, identity, roles/claims/policies, ownership checks eller adgang til beskyttede resources/actions."
---

# Formål

Sikre at identity etableres korrekt, og at hver beskyttet server-side resource/action autoriseres med deny-by-default, least privilege og relevante negative tests.

# Scope

## In scope

- Authentication flow, sessions/tokens, claims og identity binding.
- Authorization policies, ownership/resource checks, roles/permissions og privilege boundaries.
- Session/token lifecycle, reauthentication og audit events, hvor relevant.

## Out of scope

- At fastsætte organisationens identity assurance/MFA-policy uden autoritativ kravkilde.
- Client-side visibility som sikkerhedscontrol.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.

# Workflow

1. Identificer identity provider/protocol/version og repositoryets autoritative auth boundary.
2. Adskil authentication fra authorization og kortlæg hvilke server-side actions/resources der er beskyttede.
3. Kontroller token/session validation inkl. issuer/audience/expiry/signature eller framework-equivalent.
4. Kontroller deny-by-default, least privilege og resource/ownership checks på hver relevant request.
5. Kontroller privilege transitions, session termination/revocation og sensitive reauthentication efter dokumenterede krav.
6. Skriv negative tests for anonymous, wrong user/tenant/role/ownership og stale/invalid credentials.

# Beslutningsregler

- Authorization skal udføres server-side for hver beskyttet request/action; UI-routing er ikke tilstrækkelig.
- Foretræk central policy enforcement og resource-/attribute-aware controls, når domainmodellen kræver det; brug ikke roller som eneste model af vane.
- Valider alle relevante token properties med framework/provider primitives; parse-only er ikke validation.
- Implementer ikke custom password hashing, token crypto eller session protocol uden et dokumenteret krav og specialistreview.
- Log security-relevante auth events uden credentials/tokens/sensitive payloads.

# Guardrails

- Gennemfør reviewet read-only som udgangspunkt. Implementer ikke findings, medmindre brugeren eksplicit beder om rettelser.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.
- Udfør ikke irreversible eller produktionsrettede handlinger uden eksplicit autorisation, dokumenteret recovery-plan og tilstrækkelig evidens for konsekvensen.

# Usikkerhed og stopbetingelser

- Stop hvis required identity assurance, tenant/resource ownership eller authorization policy er uafklaret.
- Stop ved custom cryptography/protocol design eller breaking identity migration uden eksplicit security architecture decision.

# Validering

- Positive og negative authorization tests dækker resource/action boundary.
- Token/session invalidation og expiry cases er testet, hvis relevant.
- Ingen protected action kan nås alene fordi UI skjuler/viser et element.

# Output

Lever `Authn model`, `Authz model`, `Protected resources/actions`, `Negative tests`, `Observed checks` og `Unresolved policy decisions`.
