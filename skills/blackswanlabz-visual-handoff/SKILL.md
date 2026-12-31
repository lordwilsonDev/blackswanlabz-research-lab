---
name: blackswanlabz-visual-handoff
description: Convert an incident, procedure, task or spoken instruction into a shared operational understanding using a current-state visual, an expected-deliverable visual, evidence and recipient teach-back. Use for Knowledge Transfer Kits, FDE discovery, onboarding, handoffs, any department including finance, IT, production, receiving, reception, operations, logistics, HR, sales and customer service; SOPs, accessibility, cross-department handoffs, multilingual teams, and visual acceptance contracts.
---

# BlackSwanLabz Visual Handoff — Knowledge Transfer Kit addendum v2 — whole-business edition

**Intelligence. Free for the people. Built with love.** A portable procedure, not proof of operational effectiveness. Keep the existing seven-document kit and Universal FDE gates intact. Author: BlackSwanLabz / Lord Wilson, 2026-12-29.

## Objective

People do not need to communicate identically. Translate their different words, languages, gestures or images into the same agreed, observable work state and output. Treat visuals as representations, never as proof. Preserve dignity, privacy, safety, accessibility and human authority.

## Apply across the whole organization

Use the same communication and evidence contract in every department, not the same language, tools or visual format. Select the relevant department pattern from [department playbook](references/department-playbook.md) and customize with the process owner. Use [universal situation template](assets/03-universal-situation.svg) and [universal deliverable template](assets/04-universal-deliverable.svg) as the default starting point. Warehouse illustrations are one optional example, not the default workflow.

For interdepartmental work, identify both the sending role and receiving role, their separate responsibilities and acceptance criteria, handoff channel, due time, receipt acknowledgement, separate acceptance decision and exception/escalation route. The sender confirms what was sent; the recipient confirms what was received and whether it meets the agreed contract. If systems, terminology, amounts, units or statuses differ, make a visible mapping without assuming equivalence. Neither party's assertion that a task is complete substitutes for the other's evidence. Use process owners and applicable safeguards for each department; do not approve financial, IT, HR, safety or customer decisions through this documentation skill.

## Run one bounded case at a time

1. **Capture:** Accept voice, short text, a sketch, or an authorized photo/screenshot. Ask: “What are you trying to do, what did you actually see, and what did you expect?” Capture role, task ID, time and scope, input, observed state, expected state, discrepancy, source and uncertainty. Keep observations separate from inferred cause; keep original evidence separate from illustrations. Do not capture while operating machinery or performing safety-critical work. No personal, confidential, credential or customer-identifying material in shared examples.
2. **Reconstruct:** Ask one focused question at a time; distinguish reported events, confirmed facts, hypotheses, and unknowns. List plausible alternatives; do not assume that a familiar symptom has one cause. Ask the process owner for the approved rules, actor/backup and escalation path. Use actual evidence rather than invented details. An image that looks realistic is not evidence of a real event.
3. **Visual A — situation:** Render a clear annotated current-state picture, diagram or approved source image of the task/exception. Show relevant objects, positions/counts/units, scope, what the system reports versus what is observed, and the missing condition. Label “Observed/reported” or “Illustration — not evidence,” timestamp/version, source and text equivalent. Include no invented objects or quantities. If no image tool is available, deliver a plain-text/ASCII or Mermaid representation and mark image generation pending rather than claiming a file exists.
4. **Visual B — expected deliverable:** Render a separate image of the agreed output or completion state using the same entities, labels, units and task ID/version. State what must be present, absent or true, the check source, approval/owner, and what to do if the check fails. Label it **Expected, not actual proof**. For a discrepancy, the deliverable may be a reconciled record or an authorized escalation; do not force a particular quantity or resolution before evidence supports it. For multiple legitimate paths, show branches.
5. **Confirm both:** Show A and B alongside a concise caption and accessible text equivalent. Ask the knowledgeable source to correct A and the authorized owner to approve B plus measurable acceptance criteria, separately. If a person prefers another language or modality, adapt it without altering the agreed facts. Accept only explicit confirmation, revision, unknown or stop. Never treat silence as approval. Ask the intended recipient to explain the task, expected output, warning signs, and what they would do on a novel exception in their own words or by demonstration. Correct mismatches; do not merely ask whether they understand.
6. **Verify:** Freeze the approved version, independent check standard and qualified checker role before testing. The checker must be eligible under the organization's separation-of-duties requirements and not simply repeat the creator's claim. Have a learner independently demonstrate or correctly resolve a held-out case in an approved safe environment. Compare actual evidence to B; check normal, ambiguous/missing evidence, plausible wrong result, missing authority and escalation. Label Draft / Owner confirmed / Tested / Verified / Released separately. Missing proof, stale approval, unauthorized action, or unresolved discrepancy blocks release. No model consensus or generated image replaces ground truth. Obtain separate approval for all live system edits/actions.
7. **Retain and reuse:** Save the approved version and evidence references to the organization's authorized repository; minimize sensitive data. Link the paired cards and incident record to the relevant Step Sheet and Issue List. Record owner, backup, decision, date, evidence, limits, next review and actual outcome. Reopen downstream approvals if the workflow changes. Include the case in The Quarterly Sweep; retain older versions and mark them superseded. If no persistence tool is authorized, return copyable output and mark not saved.

## Portable card record

Use plain Markdown or JSON-compatible fields. Keep the same task ID and version on every language and visual variant.

- task_id / version / scope / department / sending role / receiving role / owner / backup / date / due time / receipt acknowledgement / recipient acceptance decision / cross-department term mapping
- source: original evidence references, reported vs observed, privacy classification
- situation: actual observed state, system-reported state, expected baseline, discrepancy, alternatives, unknowns
- visual_a: file or text representation, source status, caption/alt text
- deliverable: required state, acceptance checks with units/tolerances, allowed alternatives, exception/stop rule
- visual_b: file or text representation, expected-only caption/alt text
- confirmation: source, owner and learner read-back separately, version/date, explicit decision and evidence
- verification: normal/exception test inputs, independent expected vs actual, checker evidence, status
- incident: causal explanation (confirmed vs hypothesis), approved resolution and prevention, evidence
- retention: storage location, approved access, next check and supersession state

## Integration with the existing seven-document Knowledge Transfer Kit

- Emergency Interview: capture high-impact exceptions and escalation.
- Top 10 Tasks: assign visual task ID and owner/backup; prioritize by observed impact.
- Step Sheets: attach A and B, approved steps, common exceptions and acceptance evidence.
- Task Calendar: note timing and handoff triggers.
- Transfer Tracker: record read-back and unaided demonstration; don't mark verified without evidence.
- Open Issues / Issue List: unresolved causes, missing images, approval, safety or access gaps.
- Handoff / start record: include scope and approved storage plus visual packet version. Keep the current kit's existing names and fields; do not replace the workflow or require new software.
- Quarterly Sweep / Department Register: review cases and variants, retire stale cards, retest affected backups.

Use the Universal FDE communication agreement and Proof Sheet gates when converting a task to automation. Use a fixed contract and independent verification where available. This skill alone grants no new access or authority.

## Example and negative control

For the complete cross-department patterns see the playbook above. As one optional warehouse example, see [situation card](assets/01-situation.svg) and [deliverable card](assets/02-deliverable.svg) for a **fictional**, non-customer-specific inventory exception. A stock record of −8 and an empty location do not prove why the discrepancy occurred. An unregistered 40-unit receipt followed by a genuine withdrawal would predict 32 physical units; an incomplete withdrawal could yield a different state. Ask the relevant team what happened, check the authorized transaction evidence and escalate unresolved cases. Do not adjust records without authorized approval.

Negative control: if someone says “all done” but there is no matching approved physical/digital evidence or escalated exception receipt, mark NOT VERIFIED. If an image disagrees with the numeric acceptance criteria, pause and revise. Text-only versions must preserve the same facts and decision gates.

Measure later: baseline vs pilot discrepancy-resolution time, first-pass comprehension, interruption minutes, rework, unaided transfer success and false approvals; count actual measurements only. Do not claim savings or universal success before testing.

Offer the generic skill and templates free of charge; keep actual customer records private and customer-owned.
