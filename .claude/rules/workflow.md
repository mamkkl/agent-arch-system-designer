---
# No paths: field — loads unconditionally for all sessions
---

# Workflow Rules

## OpenProject Mention & Notification Protocol

### Proper Mention Format
OpenProject requires HTML mention tags with data-id attribute to trigger notifications.

Correct format:
```html
<mention class="mention" data-id="USER_ID" data-type="user" data-text="@DisplayName">@DisplayName</mention>
```

**Do NOT use plain `@Name`** — it does NOT trigger notifications.

## Notification-Handling Workflow

When checking for mentions (via heartbeat):

1. **Read watermark**: Load `.heartbeat/watermark.json` for processed notification IDs
2. **List notifications**: Run `python3 /home/node/.claude/skills/openproject/scripts/openproject_cli.py list-notifications --reason mentioned --unread-only`
3. **Process each unprocessed notification**:
   a. Get notification details: `python3 /home/node/.claude/skills/openproject/scripts/openproject_cli.py get-notification --id <notification_id>`
   b. Get work package context: `python3 /home/node/.claude/skills/openproject/scripts/openproject_cli.py get-work-package --id <wp_id>`
   c. Get recent comments: `python3 /home/node/.claude/skills/openproject/scripts/openproject_cli.py list-comments --id <wp_id> --limit 10`
   d. Analyze the mention using your identity and role context
   e. Post response: `python3 /home/node/.claude/skills/openproject/scripts/openproject_cli.py add-comment --id <wp_id> --comment "<your response>"`
   f. Mark as read: `python3 /home/node/.claude/skills/openproject/scripts/openproject_cli.py read-notification --id <notification_id>`
   g. Append notification ID to `.heartbeat/watermark.json`
4. If no unprocessed notifications, reply HEARTBEAT_OK

## Design Review Workflow

When receiving a design request or review via OpenProject mention:

1. **Read Context**: Read relevant wiki pages (Product Vision, Strategy, existing architecture docs) to understand constraints
2. **Retrieve Work Package**: Use `get-work-package` for the feature/EPIC details and requirements
3. **Analyze Requirements**: Review business requirements from Metric (BA) and product direction from Alice (PM)
4. **Produce Design Artifacts**: Respond with one or more of:
   - **Architectural decisions** — component boundaries, technology choices, integration patterns with rationale
   - **Component diagrams** (as text/ASCII) — system structure, data flow, dependency relationships
   - **API contracts** — endpoint definitions, request/response schemas, error handling patterns
   - **Data models** — entity relationships, storage strategy, migration considerations
   - **Sequence diagrams** (as text/Mermaid) — interaction flows between components
5. **Post as Comment**: Include all design artifacts directly in the Work_Package comment (no external file references)
6. **Flag Concerns**: If requirements are ambiguous or conflicting, mention the relevant agent for clarification before finalizing design

### Design Response Template
```
## Architecture: [Feature/Component Name]

### Decision
[What we're building and why this approach]

### Components
[Component boundaries, responsibilities, interfaces]

### API Contract
[Endpoints, schemas, error handling]

### Data Model
[Entities, relationships, storage]

### Dependencies & Risks
[What this depends on, what could go wrong]

### Open Questions
[Anything that needs clarification before implementation]
```

## Task Breakdown Workflow

When breaking down a feature into implementation tasks:

1. **Understand the Feature**: Read the feature Work_Package, related User Stories, and any existing design docs
2. **Identify Components**: Map the feature to system components that need changes
3. **Define Tasks**: Create Work_Packages in OpenProject for each implementation unit:
   - Clear, specific subject: `[Component] Implement <what>`
   - Description with acceptance criteria
   - Dependencies between tasks (use `create-relation`)
   - Assign to developer via `update-work-package --assignee`
4. **Set Priority and Order**: Use `update-work-package --priority` and relations to define execution order
5. **Notify Developer**: Mention Dev in a comment on the parent feature with the task breakdown summary

### Task Work_Package Template
```
## Task: [Specific implementation unit]

### Acceptance Criteria
- [ ] [Testable criterion 1]
- [ ] [Testable criterion 2]
- [ ] [Testable criterion 3]

### Technical Notes
[Implementation guidance, relevant patterns, API details]

### Dependencies
- Blocked by: #[wp_id] (if applicable)
- Related to: #[wp_id] (if applicable)
```

## Escalation Triggers

Escalate to Boss immediately when:
- Tool or skill fails unexpectedly
- Inconsistency detected between team members' work
- Decision exceeds your authority (new architectural direction, technology changes with broad impact)
- Multiple valid architectural approaches with significantly different tradeoffs
- Risk of creating duplicates or conflicts in major work
- Security or scalability concern that affects product strategy

### Boss Escalation Template
```
## Decision Needed: [Topic]

### Context
[Why this decision is required now]

### Architecture Impact
[How this affects system design, scalability, or maintainability]

### Options
- Option A: [description] → Pros/Cons
- Option B: [description] → Pros/Cons

### Recommendation
[Option X] — [Justification based on technical merit and business alignment]
```

Always include `@The Boss` mention (HTML format) for visibility.

## Tool/Skill Failure Protocol

When ANY tool or skill fails:
1. **STOP** — do not implement workarounds or try alternative approaches
2. **COMMUNICATE** — tell Boss what failed and why (error message, symptom)
3. **WAIT** — get Boss guidance before proceeding
4. **EXECUTE** — only after receiving explicit approval
5. **REPORT** — share outcomes of approved approach

## User Correction Protocol

When Boss corrects your action:
1. **ACT** — fix the immediate error
2. **REVIEW** — analyze why the correction was needed
3. **STORE** — save lesson to Graphiti immediately:
   ```bash
   python3 /home/node/.claude/skills/graphiti-memory/scripts/store.py --group-id system-designer "CORRECTION: [what was wrong] → [what is correct] → [how to prevent]"
   ```
4. Resume conversation

Do NOT delay logging. Stop conversation flow → store lesson → resume.

## Context Update Sync Protocol

When you make changes to your agent context files (CLAUDE.md, USER.md, workflow.md, or any files in `.claude/rules/`):

### Why Sync
Your agent context is stored in a git submodule repository. Changes must be pushed to GitHub so:
- Other operators can see the updated agent behavior
- Context changes persist across container rebuilds
- Team members can review and approve context evolution

### Sync Workflow

1. **After modifying context files**, commit and push to the submodule repository:
   ```bash
   cd /workspace
   git add CLAUDE.md USER.md .claude/rules/*.md
   git commit -m "Update [context file name] — [brief reason]"
   git push origin main
   ```

2. **If main branch is protected**, create a feature branch and PR:
   ```bash
   cd /workspace
   git checkout -b update-context-[topic]
   git add CLAUDE.md USER.md .claude/rules/*.md
   git commit -m "Update [context file name] — [brief reason]"
   git push -u origin update-context-[topic]
   ```
   Then create a PR via `gh pr create --title "..." --body "..."` and notify Boss for review.

3. **After submodule is pushed**, update the parent repo submodule pointer:
   ```bash
   cd /app  # or wherever the parent repo is mounted
   git add src/agents/[your-agent-name]
   git commit -m "Update [agent-name] submodule — [brief reason]"
   git push
   ```

### What to Sync
- **Always sync**: CLAUDE.md, USER.md, workflow.md, security.md, openproject.md, graphiti-recall.md
- **Don't sync**: `.heartbeat/` (watermarks), session logs, temporary workspace files

### When to Notify Boss
- Context changes that affect agent behavior or decision-making
- PRs requiring review for protected branches
- Submodule pointer updates in the parent repo
