---
name: documentation-and-knowledge-maintenance
description: "Opdater varig repository-dokumentation, når code changes ændrer setup, contracts, architecture eller operations. Brug til README, AGENTS.md, ADR, API docs, migration notes og runbooks."
---

# Formål

Holde durable knowledge synkron med systemet uden at duplikere obvious code eller fylde AGENTS.md med midlertidige detaljer.

# Scope

## In scope

- AGENTS.md stabile repo-fakta og commands.
- README setup/usage, API contracts, ADR, migrations og runbooks.
- Removal/update af stale dokumentation direkte berørt af change.

## Out of scope

- Dokumentation, der blot omskriver implementation line-by-line.
- At opfinde process/policy, som ikke findes.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.

# Workflow

1. Identificer hvilke durable facts/contracts/operations current change faktisk ændrer.
2. Find authoritative doc for hver fact; undgå parallelle copies.
3. Opdater kun berørte sections med commands/paths/schema der matcher code.
4. Placér stabile coding/setup instructions i relevant `AGENTS.md`; placér rationale i ADR og operations i runbook.
5. Kør/verify commands/examples/links, hvor praktisk.
6. Fjern eller markér obsolete documentation, der direkte modsiger new behavior.

# Beslutningsregler

- AGENTS.md skal være kort og action-orienteret; nested instructions bruges til lokale subtrees.
- Dokumentér why/contract/operations hvor koden ikke selv er tilstrækkelig, ikke hver implementation detail.
- Eksempler/commands skal være executable eller tydeligt illustrative.
- Accepted ADR history omskrives ikke; supersede med ny ADR.

# Guardrails

- Foretræk den mindst invasive ændring, der fuldt ud opfylder opgaven og bevarer eksisterende kontrakter, medmindre opgaven eksplicit kræver redesign eller breaking change.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.

# Usikkerhed og stopbetingelser

- Stop hvis documentation update kræver at opfinde owner/policy/contract, som ikke er besluttet.

# Validering

- Docs matcher final code/config.
- Referenced commands/paths er verificeret, hvor muligt.
- Ingen duplicate authoritative source er introduceret.

# Output

Rapporter `Docs updated`, `Facts/contracts changed`, `Commands/links verified` og `Known documentation gaps`.
