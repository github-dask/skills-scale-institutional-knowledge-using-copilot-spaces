# OctoAcme — Project Management Processes (Overview)

This README gives a concise overview of the project management processes used by OctoAcme and points to the canonical process documents in the repo (docs/). Use these notes to onboard quickly and find the detailed guidance.

Summary
- Purpose: Deliver customer-focused features iteratively with clear ownership, predictable delivery, and measurable outcomes.
- Scope: Applies to cross-functional projects that deliver product features, services, or integrations.

Core practices
- Iterative delivery: Break work into small, testable increments and ship frequently.
- Clear ownership: Each project has a named Project Manager (PM) and Product Lead (PdM).
- Data-informed decisions: Define success metrics up-front and measure outcomes.
- Psychological safety & continuous improvement: Run retrospectives and track action items.

Team rhythm & ceremonies
- Daily standups (15 min) for progress, blockers, and dependencies.
- Weekly delivery sync to surface progress and risks.
- Sprint/milestone demos and end-of-sprint retrospectives.
- PM + PdM weekly alignment.

Key artifacts & where to find them
- Project One-pager / Charter — docs/octoacme-project-initiation.md
- Planning guidance & Backlog templates — docs/octoacme-project-planning.md
- Execution & tracking practices — docs/octoacme-execution-and-tracking.md
- Release & deployment checklist — docs/octoacme-release-and-deployment.md
- Risk management & communication templates — docs/octoacme-risks-and-communication.md
- Retrospective & continuous improvement guidance — docs/octoacme-retrospective-and-continuous-improvement.md
- Roles and persona summaries — docs/octoacme-roles-and-personas.md

Pull Requests & CI expectations
- Small PRs where possible (<= 400 lines).
- Include a linked issue and acceptance criteria in PR descriptions.
- Automated tests, linters, and security scans must pass in CI before requesting reviews.
- Require at least one approval before merging (team policy may set stricter rules).

Getting started
1. Read the Project One-pager template (docs/octoacme-project-initiation.md) to learn how projects are initiated.
2. Use the planning and execution docs to structure kickoff, backlog, and release planning.
3. Add process-specific artifacts to .copilot/ to expose them to Copilot Spaces if you want assistant support.

Where to propose changes
- To suggest changes to these process docs, open an issue using the "Add Content to Project Management Process Docs" template in .github/ISSUE_TEMPLATE/.
- See the issue template for the information we need to review and accept updates.

Contact / ownership
- Maintained by the Project Management community (see repo contributors).
- For questions about a specific project's processes, contact the project's PM or the Product Lead.
