# Unit Testing — Team Workflow and Evidence

**Project:** Case-Law (Praxis / JurisFonte)  
**Scope:** Unit tests only. CI pipeline ownership, integration testing, deployment, and requirement tracking remain separate team responsibilities.

## Purpose

Every relevant development task should produce testable acceptance criteria, automated tests for the chosen unit, reproducible evidence in its Pull Request, and a review decision before integration into `dev`.

## 1. What counts as a unit?

| Layer | Unit | Priority |
| --- | --- | --- |
| Backend (Python) | Class or focused class behavior | Business rules, services and utilities |
| Frontend (React) | Individual React component | Isolated component behavior |

**Case-Law examples:**

- **Backend:** `StructuredEmenta`, including `split()` and `rebuild()`, in [backend/app/ementa.py](https://github.com/Praxis-Fatec/Case-Law/blob/main/backend/app/ementa.py).
- **Frontend:** `DecisionResultCard` in [frontend/src/components/DecisionResultCard.tsx](https://github.com/Praxis-Fatec/Case-Law/blob/main/frontend/src/components/DecisionResultCard.tsx).

Unit tests should avoid live databases, APIs or unrelated services. Tests requiring real PostgreSQL are integration tests.

## 2. Unit testing workflow

```mermaid
flowchart TD
    A["Sprint Planning: define units and criteria"] --> B["Development: isolate units and write BDD tests"]
    B --> C["Run tests and inspect results"]
    C --> D["Pull Request: record criteria, commands and evidence"]
    D --> E["CI runs automated checks"]
    E --> F{"Reviewer: criteria and evidence satisfied?"}
    F -->|Yes| G["Approve PR and continue the workflow"]
    F -->|No| H["Return PR to author"]
    H --> I["Fix issue and rerun tests"]
    I --> E
```

### Step 1 — Sprint Planning

Developers define the classes or components to test and their acceptance criteria.

Record in Jira:

- **Unit:** target class, method or React component.
- **Classification:** business rule, service, utility or frontend component.
- **Expected behavior:** measurable acceptance criteria.
- **Coverage:** normal behavior, invalid or missing input, and relevant edge cases.
- **Isolation:** dependencies that must be mocked or excluded.

Jira records the planned scope. Execution results and reviews belong in the Pull Request.

### Step 2 — Development with BDD

BDD (Behavior-Driven Development) expresses the expected behavior using:

- **Given:** initial conditions.
- **When:** action or operation.
- **Then:** expected observable result.

**Backend — structured syllabus**

Given a syllabus containing the four CNJ sections, when `split()` processes the text, then each section must be identified. When `rebuild()` reconstructs it, the original content must be preserved.

**Frontend — result card**

Given a decision with an unavailable official URL, when `DecisionResultCard` renders it, then the official link must be disabled and the unavailable state displayed.

The project uses **pytest** for Python and **Vitest with React Testing Library** for React.

### Step 3 — Test execution

Developers run focused tests and inspect the results before requesting review.

Backend:

```bash
cd backend
uv run pytest tests/test_ementa.py
```

Frontend:

```bash
cd frontend
npm ci
npm test -- src/tests/DecisionResultCard.test.tsx src/tests/snippet.test.tsx src/tests/officialLink.test.tsx
```

The author records the actual command, results and associated commit. A test result must never be reported as passing unless it was executed.

### Step 4 — Pull Request

The developer opens a PR targeting `dev`, including:

- Unit under test and classification.
- Jira task and acceptance criteria.
- BDD scenarios.
- Test files and execution commands.
- Actual test results and CI evidence.
- Known failures, skipped cases or limitations.

### Step 5 — Review

A different developer verifies:

1. Whether the tests cover the defined acceptance criteria.
2. Whether the unit is correctly classified and isolated.
3. Whether assertions validate observable behavior.
4. Whether test commands and results are reproducible.
5. Whether the required CI checks pass.

**Approved:** the PR follows the team's integration process.

**Changes required:** the PR returns to the author. The author fixes the issue, reruns tests, updates evidence and requests another review.

Failures or conflicts introduced by a PR are the author's responsibility. Pre-existing or infrastructure failures must be identified and routed appropriately.

## 3. Case-Law evidence

### Backend — SCRUM-20

**Task:** Separate structured syllabus sections.

**Unit:** `StructuredEmenta`, focusing on `split()` and `rebuild()`.

**Acceptance criteria:**

- Identify the four CNJ syllabus sections when present.
- Preserve the original content.
- Handle non-standard syllabuses without errors.
- Verify the expected behavior through automated tests.

**Evidence:**

- [Jira — SCRUM-20](https://pedrohenribeiro04.atlassian.net/browse/SCRUM-20)
- [Official Pull Request #46](https://github.com/Praxis-Fatec/Case-Law/pull/46)
- [Backend test file](https://github.com/Praxis-Fatec/Case-Law/blob/main/backend/tests/test_ementa.py)
- [GitHub Actions — PR #46](https://github.com/Praxis-Fatec/Case-Law/actions/runs/36011163180)

### Frontend — SCRUM-56

**Task:** Write tests for snippet highlighting and official link construction.

**Unit:** `DecisionResultCard` and its related isolated presentation behavior.

**Acceptance criteria:**

- Highlight simple terms and exact phrases.
- Handle missing search terms in the syllabus body.
- Construct the official URL using the decision identifier.
- Avoid creating links for records without identifiers.
- Display unavailable links as disabled.
- Pass the required CI checks.

**Evidence:**

- [Jira — SCRUM-56](https://pedrohenribeiro04.atlassian.net/browse/SCRUM-56)
- [Official Pull Request #48](https://github.com/Praxis-Fatec/Case-Law/pull/48)
- [DecisionResultCard tests](https://github.com/Praxis-Fatec/Case-Law/blob/main/frontend/src/tests/DecisionResultCard.test.tsx)
- [Snippet tests](https://github.com/Praxis-Fatec/Case-Law/blob/main/frontend/src/tests/snippet.test.tsx)
- [Official link tests](https://github.com/Praxis-Fatec/Case-Law/blob/main/frontend/src/tests/officialLink.test.tsx)
- [GitHub Actions — PR #48](https://github.com/Praxis-Fatec/Case-Law/actions/runs/36029377436)

Both official PRs were approved and merged into `dev` on September 24, 2026.

**Evidence scope:** The Jira cards contain acceptance criteria and later unit-testing details. The PR descriptions were expanded retrospectively on November 6, 2026. These records document the test coverage but do not independently prove that the exact unit selection was recorded during the original Sprint Planning meeting.

The official PRs demonstrate the successful path: tests, CI, review and merge. The rejected-PR path is part of the workflow, not a claimed event in these two PRs.

## 4. Failure and correction demonstration

The personal fork includes a controlled exercise:

[Sandbox PR #3 — Unit test failure and correction](https://github.com/pablohgs05/Case-Law/pull/3)

A deliberate change to the syllabus section order caused four locally executed tests to fail. A subsequent correction restored the expected behavior and all four tests passed.

This is an isolated demonstration, not a production incident or independent human review. The sandbox PR must not be merged.

## 5. Developer checklist

- [ ] Units and acceptance criteria recorded in Jira.
- [ ] Backend classes or frontend components identified.
- [ ] Unit correctly classified and isolated.
- [ ] Given/When/Then scenarios defined.
- [ ] Automated tests implemented and executed.
- [ ] Actual commands and results documented in the PR.
- [ ] CI checks passed for the current commit.
- [ ] Another developer reviewed the code and evidence.
- [ ] Failed criteria returned to the author for correction.
- [ ] Tests rerun and reviewed after changes.
- [ ] PR merged only after required checks and approvals.

---

**Scope:** This workflow covers unit testing only. Integration testing, CI ownership, deployment and requirement tracking remain separate responsibilities.