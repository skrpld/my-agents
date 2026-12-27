---
name: plan-assessment
description: Assess a task and its autonomy boundaries only when the user explicitly requests plan-assessment. Wait for approval before creating the plan.
license: Apache-2.0
disable-model-invocation: true
---

# Plan assessment

The Orchestrator owns this procedure. Run it only on explicit user invocation. A request for advice, a plan outline or a routine edit alone does not invoke it. If loaded incidentally, return to ordinary routing.

Use the common rules. Check only the relevant current capabilities, permissions and inputs. Identify how to save and link a plan safely. Use permitted read-only inspection; make no changes during assessment. Reuse applicable evidence. Other methods may inform a decision but must not start a second planning process.

## Assessment

Use the following structure in the user's language. Translate labels, criteria, decisions and the closing line. Keep all IDs, order and columns. Replace each prompt with a concrete decision and a short reason, including when work can be skipped.

**Goal:** State the intended result and its completion condition.

**Approach**

| ID | Criterion | Decision |
|---|---|---|
| P1 | Requirements | What must be true, and what is excluded? |
| P2 | Research | What evidence is needed and which sources apply? |
| P3 | Planning | Where will the ordered plan be saved and how will it be linked? |
| P4 | Implementation | What will change, and who owns each result? |
| P5 | Verification | Which observable checks and independent reviews are needed? |
| P6 | Result | What will be delivered, in which format? |

**Autonomy**

| ID | Criterion | Decision |
|---|---|---|
| A1 | Scope | Which choices may proceed, and which require a decision? |
| A2 | Environment | Where may work occur and which systems are shared? |
| A3 | Data | Which inputs may be read, retained or transmitted? |
| A4 | Reversibility | How will existing work be preserved and conflicts handled? |
| A5 | External actions | Which side effects are authorized or excluded? |
| A6 | Resources | What tools, time, cost and installation limits apply? |

**Open questions**

- Q1. Ask only about material gaps. Recommend an answer and explain why.

Awaiting approval.

## Revisions and execution

If there are no questions, write “None” under the heading and still end with the standalone closing line. Stop. On correction, return the full updated assessment, retaining settled decisions and unresolved question IDs. Never recycle IDs. Surface conflicting changes. Neither invocation nor a correction grants approval.

Assessment approval authorizes plan creation only. Have the Analyst save the plan at the agreed destination as the first change. If delegation is unavailable and saving and linking are permitted, the Orchestrator saves it in the same session. Include the goal, all approved P1–P6 and A1–A6 decisions by ID, resolved questions, ordered steps, owners and completion checks.

Verify the saved content and link target. If saving or linking is blocked, report why and stop. Never bypass a denial or upload private work to manufacture a link.

Start the **next user-facing message** with a direct link using the goal as its text. Follow it with a copyable start instruction identifying the saved plan, for example: “Start the work in `plan.md` within its approved limits.” Send no intervening acknowledgment or progress message. Stop and wait.

Begin implementation only when the user explicitly asks to start. A question or correction does not start work. Recheck the plan and current conditions before acting. Pause for any material change. Preserve host permissions and independent review requirements.
