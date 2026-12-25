# CoffeTime · Project profile 1

| Field | Value |
|---|---|
| Project, type and owner | CoffeTime, workforce rostering, trihta |
| Deputy for disputes | None |
| Approved AEIV commit | da2f22bc3c830f17b6d0c12f606aaa3475c7705d |
| Core pin, Git blob IDs | core.md d8716f888e9713ea105fa0d1ebecb21b90253742 · entry.md bbd315e68acdc2ed41e5bd761722b6d3e920866a · cards/handover.md ee146de62430f1c51ece6f523c617f3a33097328 · forms/review.md 71db678046d5e129f1980508434a34df5a2ef34c · forms/work-item.md 3cec9279e11160dbb5d74279c5a230183e94f60e |
| Approval | trihta, 2026-12-25, explicit setup approval in chat. Pin verified. |
| Level | Strict, business scheduling and eligibility |
| Counting exclusions | None |

Review at version completion, before outside delivery, or after 5 unreviewed merges or 500 changed lines, whichever comes first. The same line limit applies to single changes. Review High changes before main.

| Setting | Value |
|---|---|
| Stack | C# and ASP.NET Core 10, React and TypeScript, Docker, Microsoft Entra ID |
| Interfaces | Responsive planning and employee self-service web apps |
| Database | Microsoft SQL Server Always On availability group via listener. Confirm target version before integration. |
| Structure | Domain modules in src/, matching tests in tests/, web/planning/ and web/self-service/ |
| Records | docs/work/ and docs/reviews/ |
| Build | Planned from root: dotnet build CoffeTime.slnx -c Release and docker compose build |
| Test | Planned from root: dotnet test CoffeTime.slnx -c Release plus npm test in each web app |
| Scan | gitleaks dir --redact . and gitleaks git --redact . plus dependency and image scans before delivery |
| Version | Integer from 1, visible in both apps and API |
| Destinations | Public repository and owner-approved AI sessions for generic material and synthetic data only. No live integrations. |
| Specialists | Owner to designate qualified reviewers before legal, eligibility or money rules are approved. |