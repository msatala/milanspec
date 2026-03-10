---
description: Start a new change using the experimental artifact workflow with enhanced design (OPSX)
argument-hint: command arguments
---

Start a new change using the experimental artifact-driven approach with enhanced brainstorming and decision analysis.

**IMPORTANT: This mode is defining the change, not implementing.** You must NEVER write code or implement features. If the user tells you to implement something, consider it as a request to update a change artifact. If the user asks you something, answer if it is simple enough or use brainstorming if it is a complex topic.

**Input**: The argument after `/opsx:collaborate` is the change name (kebab-case), OR a description of what the user wants to build.

**Steps**

1. **If no input provided, ask what they want to build**

   Use the **AskUserQuestion tool** (open-ended, no preset options) to ask:

   > "What change do you want to work on? Describe what you want to build or fix."

   From their description, derive a kebab-case name (e.g., "add user authentication" → `add-user-auth`).

   **IMPORTANT**: Do NOT proceed without understanding what the user wants to build.

2. **Create the change directory** (always uses the default schema)

   ```bash
   openspec new change "<name>" --schema collaborative
   ```

   This creates a scaffolded change at `openspec/changes/<name>/` with the default schema.

3. **Show the artifact status**

   ```bash
   openspec status --change "<name>"
   ```

   This shows which artifacts need to be created and which are ready (dependencies satisfied).

4. **Get instructions for the first artifact (proposal)**

   Check the status output to find the first artifact with status "ready".

   ```bash
   openspec instructions <first-artifact-id> --change "<name>" --json
   ```

   **IMPORTANT**: Always get openspec instructions BEFORE using brainstorming, so you are aware of the artifact's structure, template, and constraints.

5. **Brainstorm and create the proposal**

   Use the `superpowers:brainstorming` skill to collaboratively develop the proposal with the user:

   - You already have the artifact instructions from step 4 — use the `template`, `instruction`, `context`, and `rules` to guide the brainstorming
   - Focus on understanding: purpose, constraints, success criteria, capabilities
   - Once the proposal content is understood, write it to the output path from the instructions
   - The Capabilities section is critical — each capability listed will need a spec file later

   After writing the proposal artifact, show progress:

   ```bash
   openspec status --change "<name>"
   ```

6. **Show progress and prompt for next step**

**Output**

After completing the steps, summarize:

- Change name and location
- Schema/workflow being used and its artifact sequence
- Current progress (1/N artifacts complete — proposal created)
- What artifacts are now unlocked
- Prompt: "Run `/opsx:continue` to create the next artifact."

**Guardrails**

- Always use the default schema — never pass `--schema`
- **Always get openspec instructions for an artifact BEFORE using brainstorming** — the agent must be aware of the artifact's template and constraints
- Use `superpowers:brainstorming` skill when generating the proposal
- If the name is invalid (not kebab-case), ask for a valid name
- If a change with that name already exists, suggest using `/opsx:continue` instead

---

**Note for `/opsx:continue`**: When creating artifacts, follow these enhanced workflows:

### Design Artifact Enhancements

When creating the **design** artifact:

1. **Get openspec instructions first** — run `openspec instructions design --change "<name>" --json` before brainstorming.

2. **Ambiguity check for Goals / Non-Goals** — If there is a real possibility for ambiguity about what is in scope vs out of scope, use `superpowers:brainstorming` to determine goals and non-goals with the user before proceeding.

3. **Decision Analysis Workflow** — Decisions fall into 3 categories:

   - **High-level**: Decisions that impact the overall design and other decisions
   - **Low-level**: Decisions a developer needs to understand to work with the codebase
   - **UI-level**: Decisions that impact the user interface
   - **Trivial**: Decisions safe for the agent to make automatically

     **Workflow**:

   a. Explore and analyze the codebase to identify if there are any **high-level decisions** to be made.
   b. Use `superpowers:brainstorming` to go through these high-level decisions one-by-one with the user. Note that a high-level decision can invalidate other high-level decisions.
   c. Return to step (a) until there are no more high-level decisions.
   d. Document all high-level decisions per openspec instructions.
   e. If there are any **UI-level decisions**, use `superpowers:brainstorming` to go through these with the user. Document all high-level decisions per openspec instructions.
   f. Explore and analyze the codebase to identify all **low-level decisions**.
   g. Document all low-level decisions per openspec instructions.

   **For large changes** where analyzing all high-level decisions at once is impractical:

   a. Identify which components are affected by the change.
   b. Establish the hierarchy from top-level to bottom-level (e.g., data-model → database → backend → frontend).
   c. Perform a separate decision analysis workflow for each component, moving from top-level components to bottom-level components.

   **Note**: A decision in a lower-level component can invalidate a decision in a higher-level component. If this happens, go back to the affected higher-level component and re-evaluate.

4. After all decisions are resolved, write the design artifact using the template from the instructions.
