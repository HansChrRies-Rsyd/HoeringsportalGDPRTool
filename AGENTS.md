# Repository instructions

Read `prompt.md` for development rules and `systembeskrivelse.md` for authoritative product requirements before material changes. Keep them consistent with implemented behavior.

## Resume efficiently

- Read `docs/technical/STATUS.md` first when resuming work. Use its links to inspect only files relevant to the current task; do not rescan the whole solution merely because time has passed or a new conversation started.
- Treat the status as a dated handoff, not proof of current code, database or process state. Verify affected files and expand inspection only when needed.
- Update the status after meaningful work with completed changes, observed checks, remaining work and useful paths. Keep it short and exclude secrets and personal data.

## New module work branches

- When the user asks to start implementing a new business module, complete any required model recommendation and wait for approval first. Before changing module code or documentation, inspect Git status and the current branch.
- Reuse a checked-out branch dedicated to that same module. Otherwise fetch `origin/main`, create a uniquely named `feature/<module-slug>` branch from the current `origin/main`, and work on that branch. Never implement a new module directly on `main` or an unrelated branch.
- Preserve uncommitted work and other active module branches. If the current worktree is not clean or is on another active module branch, create a separate, uniquely named sibling worktree for the new module branch after checking that its destination does not exist; do not stash, reset or overwrite the existing work. If a safe branch or worktree cannot be created, explain the obstacle before implementation.
- Tell the user the branch name and working directory. Push the branch when a commit is ready for collaboration or a pull request. Do not merge an unfinished module into `main`.
- For planning-only requests, do not create a branch unless the user explicitly asks for one.

## No agent access to deployed environments

- Never attempt to log in to, connect to, query, or run commands on the project's test, staging or production environments, including their servers, databases, APIs, administration portals, cloud consoles, monitoring, logs and remote desktops. This includes read-only access through shell, browser, apps or connectors; available credentials do not change the rule. Do not use another service as a bridge to inspect these environments.
- Troubleshoot problems in those environments only by interviewing the user and examining local code plus information the user chooses to provide. Ask focused questions and request redacted error messages, logs or configuration details when needed. The user performs checks in deployed environments.
- Local development systems and external services, including GitHub, may be used. This permission does not extend to the project's deployed environments. If a target's relationship to a deployed environment is unclear, clarify before accessing it. A routine deployment or debugging request does not waive the deployed-environment ban; only an explicit change to this standing rule by the user can alter it.

## Stack and structure

- Backend: .NET SDK 10.0.400, ASP.NET Core, EF Core 10, SQL Server.
- Frontend: Angular 22.1.6, Node 24 LTS, npm 11, Bootstrap 5.3.8.
- Dependency direction: `Focus.Api` -> `Focus.Application` / `Focus.Infrastructure` -> `Focus.Domain`. Domain must not depend on infrastructure or ASP.NET Core.
- EF Core owns the Focus schema through Code First migrations.
- User-facing text and application documentation are Danish. Code and technical documentation are English.

## Validation commands

- Build .NET sequentially: `dotnet build Focus.sln --no-restore --disable-build-servers --verbosity minimal -m:1 -p:BuildInParallel=false`.
- If the running API locks output assemblies, either stop only `Focus.Api.exe` when required or build the API to `C:\bls\Github\focus\.buildcheck\` with `-p:OutDir=C:\bls\Github\focus\.buildcheck\`.
- Domain tests: `dotnet test tests/Focus.Domain.Tests/Focus.Domain.Tests.csproj --no-restore --disable-build-servers --verbosity minimal -m:1 -p:BuildInParallel=false`.
- From `src/Focus.Web`: `npm.cmd run build` and `npm.cmd test -- --watch=false`.
- Angular build/test may require normal host execution on Windows because sandboxed process spawning can fail with `EPERM`.

## Data and security

- Never commit connection strings, credentials, temporary passwords, tokens, or personal data.
- Local development uses User Secrets. The current local SQL Server may require `Encrypt=False`; production connections must use validated encryption.
- Use ASP.NET Core password hashing and framework security primitives. Do not implement custom cryptography.
- Enforce authorization and ownership server-side. UI visibility is not a security control.
- Only system administrators edit user details, including initials and names, directly. Users maintain their own remarks and profile picture through the profile; no name proposals or supervisor approval. Credentials use their separate security flows. Deletion remains deactivation and later anonymization.
- Use the relevant installed security, data-integrity, migration, testing, and documentation skills for material changes.
- Anonymized accounts use Initials ANON and empty Email; identifier uniqueness excludes Anonymized rows. Login queries must exclude anonymized rows. Scheduled anonymization uses Retention.DisabledUsers and documented ID exclusions; preserve transactional picture/history cleanup and audit. See docs/technical/personal-data-lifecycle.md.
- User/role writes through `FocusDbContext` append transactional audit events. Never bypass SaveChanges for ordinary user mutations or edit/delete audit rows. Expired audit deletion goes only through `dbo.PurgeExpiredAuditEvents`; see `docs/technical/audit-log.md`. Do not roll back the audit migration by dropping history.

## Documentation

- Maintain developer/AI documentation under `docs/technical/` in English, except `docs/technical/module-development.md`, which is a Danish guide for the project owner.
- Maintain human-readable application documentation under `docs/application/` in Danish.
- Update documentation in the same change whenever setup, architecture, contracts, operations, or user-visible behavior changes.
