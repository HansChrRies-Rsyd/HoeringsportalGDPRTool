---
name: environment-and-reproducibility
description: "Gør development/build/test environment reproducerbart fra clean checkout. Brug ved onboarding, setup-fejl, CI/local drift eller når toolchain/lockfiles/environment variables ændres."
---

# Formål

Minimere hidden local state og „works on my machine“ ved at pinne/registrere nødvendige tool versions, dependencies og setup commands uden at hardcode secrets.

# Scope

## In scope

- SDK/runtime/package-manager versions, lockfiles og local services.
- Environment variable names/defaults/examples uden secrets.
- Documented setup/build/test/start commands i AGENTS/README.

## Out of scope

- At tvinge Docker/containerization på projekter uden behov.
- At committe machine-specific absolute paths eller credentials.

# Nødvendig kontekst

- Læs den nærmeste relevante `AGENTS.md` og eventuelle `AGENTS.override.md` før arbejdet.
- Find kun den repository-kontekst, der er nødvendig for opgaven; udvid søgningen, hvis runtime-registrering, configuration, generated code, consumers eller dynamiske afhængigheder kan ændre konklusionen.
- Brug projektets egne manifests, versionsfiler, tests, linters, build-kommandoer og dokumenterede conventions som første kilde til projektspecifikke fakta.

# Workflow

1. Start fra clean-checkout mental/modelled state og find authoritative manifests/version files.
2. Identificer alle required runtimes, package managers, system tools og services.
3. Brug committed version/lock mechanisms, hvor ecosystemet understøtter det.
4. Dokumenter environment variable names og safe example values; secrets refereres til secret mechanism.
5. Kør documented setup/build/test/start flow i et så rent environment som praktisk muligt.
6. Opdater `AGENTS.md`/README med stabile repo-fakta og commands, ikke denne skill.

# Beslutningsregler

- Lockfile og package manager skal passe sammen; regenerer ikke med vilkårlig nyere tool version.
- Globale machine dependencies skal dokumenteres eller automatiseres; de må ikke være implicitte.
- Environment examples må ikke indeholde production secrets.
- Brug repositoryets valgte environment strategy; container/VM/native er et project choice.

# Guardrails

- Foretræk den mindst invasive ændring, der fuldt ud opfylder opgaven og bevarer eksisterende kontrakter, medmindre opgaven eksplicit kræver redesign eller breaking change.
- Gæt ikke projektspecifikke fakta. Klassificer væsentlige påstande som bekræftede, sandsynlige eller usikre, og indhent mere evidens ved høj konsekvens.
- Påstå aldrig, at en test, scanner, build eller anden kontrol er bestået, medmindre resultatet faktisk er observeret.
- Følg eksplicitte repository-regler, medmindre de strider mod brugerens aktuelle opgave eller en sikkerheds-/dataintegritetsgrænse. Stop ved en konflikt, der ikke kan løses sikkert.
- Undgå opportunistiske ændringer uden for scopet.

# Usikkerhed og stopbetingelser

- Stop hvis reproduktion kræver private artifact access/credentials, der ikke er tilgængelige; dokumenter dependency frem for at omgå security.

# Validering

- Setup fra clean/reasonably isolated environment er faktisk afprøvet, når muligt.
- Build/tests/start commands er observeret.
- Dokumentation matcher exact versions/commands.

# Output

Rapporter `Prerequisites`, `Exact versions`, `Setup`, `Environment variables`, `Commands verified`, `External prerequisites`.
