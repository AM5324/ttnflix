# Cursor Mobile Optimization Guide

Practical guidance for using Cursor efficiently from mobile, tablet, cloud, or any constrained
working environment. This guide applies the same responsible AI principles used in enterprise AI
governance: keep context small, validate direction early, use the right mode/model, protect data,
and expand work in controlled steps.

## 1. Purpose

Cursor is strongest when it works with focused engineering context. On mobile or remote sessions,
the cost of unclear instructions is higher: screen space is smaller, reviewing long diffs is harder,
network interruptions are more common, and agent loops are more difficult to supervise.

Use this guide to:

- Reduce unnecessary Cursor usage and model spend.
- Keep mobile sessions short, safe, and reviewable.
- Improve prompt quality for developers, QA, PMs, designers, and leaders.
- Configure `.cursorignore` and Cursor rules so agents read only useful context.
- Plan work in checkpoints instead of asking Cursor to do everything at once.
- Avoid accidental exposure of secrets, private client data, or production information.

## 2. Core Principle

Cursor usage grows with:

```text
files read
+ chat history
+ terminal logs
+ generated output
+ selected model
+ tool/agent steps
+ retries after unclear prompts
```

Simple rule:

```text
Small context + specific prompt + short output + targeted files = efficient Cursor usage
```

Avoid:

```text
Scan the whole repo and optimize everything for mobile.
```

Prefer:

```text
Goal: Improve the product detail screen on mobile.
Inspect only:
- lib/screens/product_detail.dart
- lib/widgets/product_card.dart

First explain layout risks and propose the smallest safe change.
Do not edit files yet.
Keep the answer under 400 words.
```

## 3. Mobile-First Cursor Workflow

When using Cursor from a phone, tablet, remote browser, or cloud agent, work in phases:

1. **Frame** - State the goal, target platform, affected area, and constraints.
2. **Scope** - List the exact files, routes, screens, or logs Cursor should inspect first.
3. **Plan** - Ask for a short root-cause analysis or implementation plan before edits.
4. **Patch** - Ask for the smallest safe change.
5. **Verify** - Run targeted tests, lint, or build commands.
6. **Review** - Ask for a concise summary of files changed, risks, and manual checks.

### Example mobile workflow prompt

```text
We need to improve mobile responsiveness for the login screen.

Scope:
- Inspect only lib/screens/login_screen.dart and lib/widgets/auth_button.dart first.
- Focus on small screens below 390px width.
- Do not refactor state management.
- Do not add dependencies.

Step 1: Explain the likely layout issues and proposed fix.
Step 2: Wait for confirmation before editing.
Keep Step 1 under 300 words.
```

After reviewing the plan:

```text
Apply the smallest safe change from the plan.
Preserve existing naming and widget structure.
Add or update only targeted tests if the repo already has similar tests.
When done, summarize changed files and manual mobile checks.
```

## 4. Cursor Modes: When to Use What

| Need | Recommended Cursor mode | Mobile/constrained-session guidance |
| --- | --- | --- |
| One-line fix or boilerplate | Tab/autocomplete | Best for low usage and quick edits. |
| Explain code or error | Chat / Ask | Provide only relevant file names and error lines. |
| Compare approaches | Plan | Ask for options and trade-offs before implementation. |
| Debug multi-step issue | Agent | Give strict file and command boundaries. |
| Multi-file feature | Agent | Break into checkpoints; avoid full implementation in one prompt. |
| Code review | Chat / Agent with diff scope | Review only changed files or PR diff first. |

### Good mode selection examples

Bad:

```text
Use agent mode to rename this button label.
```

Good:

```text
Use autocomplete or a direct edit for this one text change.
```

Bad:

```text
Fix all mobile UI issues in the app.
```

Good:

```text
Plan only: identify the top 5 mobile UI risks in the checkout flow.
Inspect only checkout-related screen files first.
Do not edit yet.
```

## 5. Model Selection Guidance

Use the cheapest capable model for the task.

| Task | Model choice |
| --- | --- |
| Formatting, small copy changes, simple explanations | Fast/light model |
| Test case drafting, small code patches, documentation updates | Standard model |
| Complex debugging, architecture, security review, migration planning | Premium reasoning model |
| Client-critical release review | Strong or premium model with narrow scope |

Do not use premium reasoning models for routine rewrites, formatting, or simple documentation
unless quality risk is high.

## 6. `.cursorignore` Strategy

`.cursorignore` helps Cursor avoid reading large, generated, sensitive, or irrelevant files. This is
especially important on mobile because you want the agent to spend attention on the files you can
actually review.

### What to usually ignore

```gitignore
# Dependencies and package caches
node_modules/
.pub-cache/
.dart_tool/
vendor/

# Build outputs
build/
dist/
coverage/
.next/
out/
ios/Pods/

# Generated files
*.g.dart
*.freezed.dart
*.gen.dart
*.pb.dart
*.lock

# Logs and local runtime data
*.log
logs/
tmp/
temp/

# Secrets and local configuration
.env
.env.*
*.pem
*.key
*.p12
*.jks
secrets/

# Large binary/media assets unless directly needed
*.mp4
*.mov
*.zip
*.tar
*.gz
```

### What not to ignore blindly

Do not ignore files that Cursor needs to understand behavior:

- `pubspec.yaml`, `package.json`, `pom.xml`, or other dependency manifests.
- Source code directories such as `lib/`, `src/`, `app/`, `components/`.
- Test directories when asking Cursor to modify behavior.
- Project rules, architecture docs, API contracts, or design-system docs.

### Prompt example with `.cursorignore`

```text
Before scanning more files, respect .cursorignore.
Start with only these files:
- lib/screens/home_screen.dart
- lib/widgets/movie_carousel.dart

If another file is needed, explain why before reading it.
```

## 7. Cursor Rules for Mobile Optimization

Cursor rules reduce repeated prompting and prevent unwanted agent behavior. Use project rules for
stable expectations that apply to most tasks.

Example `.cursor/rules/mobile-optimization.mdc` content:

```text
---
description: Mobile optimization and responsible Cursor usage
globs:
  - "lib/**/*.dart"
  - "test/**/*.dart"
alwaysApply: false
---

- Prefer small, reviewable mobile UI changes.
- Preserve existing architecture, naming, and folder structure.
- Do not add dependencies unless the user explicitly approves.
- Do not refactor unrelated widgets, state management, or navigation.
- For mobile UI fixes, consider safe areas, overflow, text scaling, keyboard behavior,
  tap target size, loading states, and accessibility.
- Inspect only directly relevant files first.
- If more context is needed, explain why before reading more files.
- Do not expose secrets, tokens, production credentials, or private client data.
- Summarize changed files, verification performed, and manual mobile checks.
```

Use rules for standards that repeat often. Use prompts for task-specific constraints.

## 8. Planning Prompts That Save Usage

Planning is cheaper than repeated incorrect implementation. Ask Cursor to confirm direction before
creating large changes.

### Analysis-first prompt

```text
Before editing, analyze the issue and provide:
1. likely root cause
2. files that probably need changes
3. smallest safe implementation plan
4. risks or unknowns
5. targeted verification steps

Do not edit files yet.
Keep it under 400 words.
```

### Mobile UI planning prompt

```text
We are seeing layout overflow on small Android devices.

Inspect only:
- lib/screens/profile_screen.dart
- lib/widgets/profile_header.dart

Check for:
- fixed widths/heights
- long text overflow
- keyboard overlap
- missing SafeArea
- inaccessible tap targets

Return only a prioritized fix plan.
Do not edit yet.
```

### Architecture planning prompt

```text
Plan only.

Goal: Add offline caching for the watchlist feature.
Constraints:
- Preserve existing repository pattern.
- Do not add dependencies unless clearly justified.
- Prefer a minimal first version.

Output:
- recommended approach
- files likely affected
- data consistency risks
- test plan
- open questions
```

## 9. Implementation Prompts

Once the plan is acceptable, switch to a constrained implementation prompt.

### Minimal patch prompt

```text
Implement the smallest safe change from the approved plan.
Do not refactor unrelated code.
Do not reformat entire files.
Do not add dependencies.
Update tests only where directly relevant.
After editing, summarize the diff and verification commands.
```

### Mobile layout patch prompt

```text
Fix the mobile overflow in profile_screen.dart.
Constraints:
- Keep existing visual design.
- Support text scaling where practical.
- Use existing theme spacing and components.
- Avoid hardcoded device-specific hacks.
- Do not touch unrelated screens.

Run targeted formatting/tests if available.
```

### Debugging prompt

```text
Here are the relevant error lines:
<paste only the useful lines>

Identify the likely cause and suggest the next 3 checks.
Do not scan the full repo yet.
Ask before running expensive commands.
```

## 10. Agent Control Prompts

Mobile sessions need explicit agent boundaries.

### Before the agent reads more files

```text
Before reading additional files, explain:
1. which file you want to inspect
2. why it is needed
3. what decision it will unblock
```

### Stop a runaway agent

```text
Stop making changes.
Summarize:
1. files changed
2. commands run
3. exact error or blocker
4. safest next manual debugging step
Do not continue editing.
```

### Reduce noisy output

```text
Do not paste full files.
Show only:
- changed files
- key diff summary
- tests run
- remaining risks
```

## 11. Mobile Optimization Checklist for Code Changes

Use this checklist when asking Cursor to improve mobile experiences.

### Layout

- Uses `SafeArea` where system UI overlap is possible.
- Avoids fixed widths that break below common device widths.
- Handles long text with wrapping, ellipsis, or adaptive layout.
- Uses scrollable containers when content may exceed height.
- Avoids keyboard overlap for forms and search inputs.

### Interaction

- Tap targets are large enough for touch input.
- Primary actions remain visible and reachable.
- Loading, empty, and error states work on small screens.
- Back navigation and deep links behave consistently.

### Accessibility

- Text scaling does not break critical flows.
- Contrast and focus states are preserved.
- Interactive elements have meaningful labels.
- Motion or autoplay behavior does not harm usability.

### Performance

- Avoids unnecessary rebuilds or repeated network calls.
- Large images are resized or lazy-loaded where appropriate.
- Lists use efficient builders and stable keys when needed.
- Avoids blocking work on the UI thread.

### Verification

- Run targeted widget/unit tests when available.
- Run formatter/linter for touched files.
- Manually inspect the affected screen on at least one small viewport.
- Verify portrait and landscape only when the feature supports both.

## 12. Role-Specific Cursor Usage

### Developers

Use Cursor for scoped implementation, debugging, tests, refactors, and code review.

Good prompt:

```text
Goal: Fix mobile keyboard overlap in login.
Scope:
- lib/screens/login_screen.dart
- lib/widgets/auth_form.dart

First explain root cause.
Then make the smallest safe patch.
Do not change authentication logic.
```

### QA

Use Cursor to generate focused test coverage, not unlimited test suites.

Good prompt:

```text
Generate 15 high-priority mobile test cases for login:
- 5 positive
- 5 negative
- 5 edge cases

Cover keyboard behavior, small screen layout, validation, and error states.
Use table format.
Do not generate automation code yet.
```

### PM / BA

Use Cursor to turn validated requirements into scoped engineering tasks.

Good prompt:

```text
Create user stories only for mobile watchlist improvements.
Limit to 8 stories.
Include acceptance criteria and analytics notes.
Clearly mark open questions.
Do not write technical implementation details.
```

### Designers / UX

Use Cursor to review one screen or flow at a time.

Good prompt:

```text
Review the mobile onboarding screen only.
Focus on visual hierarchy, CTA clarity, accessibility, and error states.
Give top 5 improvements only.
Do not redesign the full app.
```

### Delivery / Leadership

Use Cursor for concise engineering summaries and risk extraction.

Good prompt:

```text
Summarize this mobile optimization PR for leadership:
- user impact
- risk level
- test status
- release notes
- owner-wise follow-ups

Keep it under 200 words.
```

## 13. Good vs Bad Prompt Examples

### Example 1: Broad mobile optimization

Bad:

```text
Make the app mobile friendly.
```

Good:

```text
Improve mobile usability for the checkout address form.
Inspect only checkout address files first.
Focus on keyboard overlap, validation messages, and tap target size.
Do not edit until you explain the plan.
```

### Example 2: Code review

Bad:

```text
Review everything and tell me if it is okay.
```

Good:

```text
Review only the current diff for mobile UI regressions.
Prioritize:
1. overflow
2. accessibility
3. performance
4. test gaps

List only actionable issues with file references.
```

### Example 3: Logs

Bad:

```text
Here are all build logs. Fix it.
```

Good:

```text
Here are the 40 relevant error lines from the failed mobile build.
Identify the likely cause and the first 3 files to inspect.
Do not edit yet.
```

### Example 4: Test generation

Bad:

```text
Generate all mobile tests.
```

Good:

```text
Generate widget tests only for the profile header mobile layout.
Cover long username, missing avatar, and small width.
Follow existing test patterns.
Do not create end-to-end tests.
```

## 14. Security and Data Protection

Never paste or ask Cursor to process:

- API keys, access tokens, passwords, private keys, or certificates.
- Production credentials or secret-store values.
- Sensitive personal data unless approved and redacted.
- Client confidential data without permission.
- Legal, pricing, or commercial commitments that have not been approved.

If a prompt needs real data, redact it first:

```text
Use this redacted sample response.
Do not infer missing private values.
Mark unknowns clearly.
```

For MCP, connectors, and external tools:

- Prefer read-only access first.
- Limit searches to named tickets, pages, repos, folders, or files.
- Avoid broad prompts like "search everything for this client."
- Require explicit human review before write actions.

## 15. Recommended Team Defaults

Use these defaults for efficient Cursor usage:

- Start with planning for ambiguous work.
- Attach or reference only necessary files.
- Keep initial outputs under 300-500 words.
- Ask for outlines before full documents.
- Use agent mode only for scoped implementation.
- Ask for summaries instead of full file dumps.
- Stop the agent after repeated failures and request a failure summary.
- Use `.cursorignore` to exclude generated, sensitive, and bulky files.
- Store repeated behavior in Cursor rules.
- Review AI output before merging, sending, or releasing.

## 16. Quick Prompt Library

### Start a mobile issue

```text
Goal:
Fix <specific mobile issue>.

Scope:
- <file 1>
- <file 2>

Constraints:
- Do not add dependencies.
- Do not refactor unrelated code.
- Preserve existing design system.

First:
Explain likely cause and smallest safe fix.
Do not edit yet.
Keep it under 300 words.
```

### Approve implementation

```text
Implement the smallest safe fix from the plan.
Only modify directly relevant files.
Run targeted checks if available.
Summarize changed files, verification, and remaining risks.
```

### Review a diff

```text
Review only the current diff.
Focus on mobile behavior, accessibility, performance, and test gaps.
Return findings first, ordered by severity.
Do not rewrite the code unless asked.
```

### Create release notes

```text
Create concise release notes for this mobile fix.
Include:
- user-visible change
- affected screens
- verification performed
- known limitations

Keep it under 150 words.
```

## 17. Final Reminder

Cursor is a co-pilot, not a replacement for engineering judgment. The best results come from
small context, clear constraints, staged planning, targeted implementation, and careful review.
For mobile work, this matters even more because the experience must hold up across screen sizes,
input methods, network conditions, accessibility settings, and real user behavior.
