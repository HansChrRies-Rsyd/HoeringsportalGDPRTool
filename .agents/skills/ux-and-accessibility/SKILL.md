---
name: ux-and-accessibility
description: "Review og implementer UI mod brugeropgaven og relevante WCAG 2.2-principper. Brug ved forms, navigation, interactive controls, feedback states eller andre brugerfladeændringer."
---

# Formål

Sikre at UI kan forstås og betjenes med keyboard og assistive technologies, og at states, labels og feedback understøtter den faktiske brugeropgave.

# Scope

## In scope

- Semantic structure, keyboard/focus, names/labels/instructions og status/error feedback.
- Contrast/visual states, target/input behavior og responsive reflow, hvor relevant.
- Automated accessibility checks plus manuel/assistive-tech verification proportionalt med risiko.

## Out of scope

- Fuld juridisk accessibility compliance-erklæring uden scoped audit.
- Generel visuel branding redesign.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.

# Workflow

1. Identificer user task, target users og berørte interaction states.
2. Brug native semantic HTML/control før custom ARIA, når web platformen kan udtrykke behovet.
3. Kontroller keyboard order, focus visibility/management og ingen keyboard traps.
4. Kontroller accessible name, labels, instructions, errors og programmatic status updates.
5. Kontroller contrast, zoom/reflow, target/input og responsive behavior relevante for komponenten.
6. Kør eksisterende automated a11y tests og udfør nødvendig manuel keyboard/screen-reader check.

# Beslutningsregler

- ARIA må ikke bruges til at genimplementere semantics, som native element allerede giver bedre.
- Color alene må ikke bære nødvendig information.
- Dynamic errors/status skal kunne opdages uden kun visuel observation.
- Automated scanner kan ikke bevise WCAG conformance; manuelle checks er nødvendige for relevante success criteria.
- Fokus skal flyttes bevidst ved dialogs/routes/errors, ikke tilfældigt ved hver render.

# Guardrails

- Gennemfør reviewet read-only som udgangspunkt. Implementer ikke findings, medmindre brugeren eksplicit beder om rettelser.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.

# Usikkerhed og stopbetingelser

- Stop ved krav om formel WCAG/legal conformance, hvis audit scope/target level og ansvarlig owner ikke er defineret.
- Stop hvis custom widget behavior ikke kan verificeres mod relevant WAI/WCAG guidance.

# Validering

- Keyboard-only flow er gennemført for changed interaction.
- Automated a11y check er observeret, hvis projektet har det.
- Labels/errors/status/focus er verificeret i rendered UI; formel conformance påstås ikke uden audit.

# Output

Lever findings eller implementation summary per user flow: `Barrier`, `WCAG/semantic rationale`, `Fix`, `Manual/automated verification`, `Not assessed`.
