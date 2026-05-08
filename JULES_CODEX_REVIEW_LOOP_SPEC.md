# Jules + Codex Automated Review Loop: Design & Implementation Spec

## 1. Executive Summary
This document explores the feasibility and outlines an implementation plan for a fully automated, agent-driven software development loop. The goal is to establish a continuous feedback cycle where **Jules** acts as the primary software engineer (writing code and opening Pull Requests), and **Codex (OpenAI)** acts as the automated reviewer.

**Feasibility:** **Highly Feasible.** The required primitives—LLM-driven code generation, GitHub webhooks, GitHub Actions, and PR review APIs—are mature and readily available. By combining an external orchestrator (your Custom App) with GitHub's event-driven architecture, we can achieve a highly autonomous loop.

## 2. Core Requirements
1. **Initial Trigger:** A custom app instructs Jules to begin a task.
2. **Review against Design Specs:** Codex must validate the code not just for general quality, but strictly against specified design documents (e.g., `REFACTOR_DESIGN_IMPLEMENTATION.md`).
3. **Automated Review:** Codex automatically reviews Jules's Pull Requests (PRs).
4. **Remediation Loop:** If Codex requests changes, Jules is automatically woken up to address the comments, modify the code, and push updates.
5. **Termination:** The loop repeats until Codex is satisfied and approves the PR.

---

## 3. Architecture & Components

The system relies on three main components communicating asynchronously:

1. **The Custom App (Orchestrator)**
   - Manages Jules's lifecycle.
   - Receives tasks from the user and dispatches them to Jules.
   - Listens for GitHub webhooks to know when Codex has finished a review.
2. **GitHub Repository**
   - The central source of truth. Hosts the code, the Design Documents, and the PRs.
3. **Codex Reviewer (GitHub Actions)**
   - A CI/CD workflow triggered on PR events.
   - Gathers the PR diff and referenced Design Documents.
   - Communicates with the OpenAI API (Codex/GPT-4) to perform the review.
   - Posts feedback directly to the PR using the GitHub API.

---

## 4. The End-to-End Workflow

### Step 1: Initialization & Execution
1. The user inputs a prompt into the **Custom App** (e.g., *"Implement the changes defined in `REFACTOR_DESIGN_IMPLEMENTATION.md`"*).
2. The App spins up a Jules agent session with this context.
3. Jules reads the codebase and the design document, implements the changes, commits the code, and opens a Pull Request on GitHub.
4. Jules ensures the PR description explicitly mentions the referenced design document (e.g., `Design-Doc: REFACTOR_DESIGN_IMPLEMENTATION.md`).

### Step 2: Codex Automated Review
1. The creation of the PR triggers a **GitHub Action** (`on: pull_request`).
2. A lightweight Python script within the Action executes:
   - Fetches the PR diff.
   - Parses the PR description to identify any `Design-Doc` references.
   - Fetches the content of those specific design documents from the repository.
   - Constructs a prompt for Codex:
     *"You are an expert code reviewer. Review the following PR Diff. You MUST ensure the changes strictly adhere to the following Design Document: [Doc Content]. Point out any deviations or bugs."*
3. The script sends this prompt to the OpenAI API.
4. The script parses Codex's response and uses the GitHub API to post line-by-line review comments or a general PR comment.
5. If Codex is satisfied, it approves the PR. If it finds issues, it requests changes.

### Step 3: Jules Remediation Loop
1. When Codex posts a review and "Requests Changes", GitHub fires a `pull_request_review` webhook to the **Custom App**.
2. The Custom App receives the webhook payload, noticing that PR #X requires updates.
3. The App "wakes up" Jules, passing the prompt: *"Codex has left review comments on PR #X. Please address them."*
4. Jules uses the `read_pr_comments` tool to digest the feedback.
5. Jules fixes the code and pushes the new commits to the same branch.

### Step 4: Iteration & Completion
1. Jules's new push triggers the `synchronize` event on the PR.
2. The GitHub Action fires again (Step 2), asking Codex to review the updated diff.
3. This loop repeats until Codex approves the PR.
4. Once approved, the Custom App notifies the user that the feature is ready to merge.

---

## 5. Handling Contextual Design Documents

To ensure Codex reviews against specific design documents (like `REFACTOR_DESIGN_IMPLEMENTATION.md`), we need a reliable handover mechanism between the user, Jules, and Codex.

**Proposed Implementation:**
1. **Metadata Tagging:** Instruct Jules (in the system prompt) to always append a metadata block to the bottom of the PR description when it opens a PR.
   ```text
   ### Context
   - Design-Doc: docs/REFACTOR_DESIGN_IMPLEMENTATION.md
   ```
2. **Reviewer Extraction:** The GitHub Action running the Codex review will use a regex to parse `Design-Doc: (.*)` from the PR body.
3. **Prompt Assembly:** The Action will dynamically read the target file(s) and inject them into the OpenAI system prompt. This guarantees Codex evaluates the PR through the lens of the user's specific architectural requirements.

---

## 6. Implementation Plan (Phased Rollout)

If we proceed with implementation, it should be done in three phases to ensure stability:

### Phase 1: The Codex Reviewer Action
- **Goal:** Get Codex reviewing human (or manual agent) PRs contextually.
- **Tasks:**
  - Create `.github/workflows/codex-review.yml`.
  - Write a Node.js or Python script that triggers on `pull_request` (`opened`, `synchronize`).
  - Implement the PR body parsing for `Design-Doc:`.
  - Integrate with the OpenAI API.
  - Format the LLM output into GitHub PR Comments.

### Phase 2: App Webhook & Jules Wake-up
- **Goal:** Connect the feedback loop back to the Custom App.
- **Tasks:**
  - Expose a webhook endpoint on the Custom App (`/api/webhooks/github`).
  - Configure GitHub to send PR review events to this endpoint.
  - Implement logic in the App to map the PR URL to an active/sleeping Jules session.
  - Trigger Jules with instructions to use the `read_pr_comments` tool.

### Phase 3: Loop Stability & Guardrails
- **Goal:** Prevent infinite loops and hallucination cascades.
- **Tasks:**
  - **Max Iterations:** Implement a hard cap on the loop (e.g., max 5 iterations). If Codex and Jules cannot agree after 5 rounds, escalate to a human reviewer.
  - **Cost Controls:** Monitor token usage on the GitHub Action side to prevent runaway API costs.
  - **Tool Verification:** Ensure Jules verifies tests pass before pushing remediation commits to avoid wasting Codex review cycles on broken builds.

## 7. Conclusion
The proposed architecture is entirely feasible and leverages the strengths of both agents. Jules handles the complex, multi-step navigation and code generation, while Codex acts as an isolated, stateless evaluator enforcing design document compliance. By relying on GitHub as the central state machine and webhooks for orchestration, the system is both robust and highly observable.
