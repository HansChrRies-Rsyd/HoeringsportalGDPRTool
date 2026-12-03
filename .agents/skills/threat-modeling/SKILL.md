---
name: threat-modeling
description: "Udfør en letvægts, struktureret threat model for en feature eller systemgrænse. Brug ved nye trust boundaries, sensitive data, auth, uploads, integrations eller væsentlige designændringer."
---

# Formål

Identificere realistiske threats og mitigations tidligt ved at beskrive systemet, hvad der kan gå galt, hvad der skal gøres, og om controls er tilstrækkelige.

# Scope

## In scope

- Assets, actors, trust boundaries, entry points og data flows.
- Abuse cases/threats, eksisterende controls, mitigations og residual risk.
- Prioritering efter plausible consequence og exploit path.

## Out of scope

- Penetration testing eller sårbarhedsscanning.
- At erklære systemet sikkert eller compliant alene på baggrund af en threat model.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.

# Workflow

1. Definer scope, assets og security objectives.
2. Skitsér data flows, entry points, actors og trust boundaries ud fra faktisk design.
3. Spørg systematisk hvad der kan gå galt; brug fx STRIDE som heuristic, ikke som facit.
4. For hver relevant threat: beskriv precondition, attack path, impact og eksisterende controls.
5. Foreslå konkrete mitigations og hvor de skal håndhæves.
6. Registrer residual risk, assumptions og hvilke threats der kræver specialist-/menneskelig vurdering.

# Beslutningsregler

- Trusler skal knyttes til en konkret asset/boundary/flow; undgå generiske checklister uden systemrelation.
- Prioriter design-controls og server-side enforcement frem for kun detection.
- Threat model skal opdateres, når trust boundaries eller data flows ændres materielt.
- En manglende mitigation er ikke automatisk `Critical`; severity skal bygge på plausibel exploitability og impact.

# Guardrails

- Arbejd read-only som udgangspunkt. Foretag ikke kode-, data- eller konfigurationsændringer, medmindre brugeren eksplicit udvider opgaven til implementation.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.
- Udfør ikke irreversible eller produktionsrettede handlinger uden eksplicit autorisation, dokumenteret recovery-plan og tilstrækkelig evidens for konsekvensen.

# Usikkerhed og stopbetingelser

- Stop hvis systemets data flows eller trust boundaries ikke kan fastlægges tilstrækkeligt.
- Eskalér residual risk med stor organisatorisk/juridisk konsekvens til ansvarlig owner.

# Validering

- Alle identificerede threats kan spores til en konkret systemflade.
- Mitigations har en enforcement point og en verificeringsmetode.
- Assumptions og residual risk er synlige.

# Output

Lever en kompakt tabel: `Asset/boundary`, `Threat/abuse case`, `Existing control`, `Mitigation`, `Verification`, `Residual risk`.
