# Blinded evaluation

Adapted from [pstack's evaluation playbook](https://github.com/cursor/plugins/blob/ddb8f8d2a0ba1b73f23431b5f03c80a3dfc6a108/pstack/skills/poteto-mode/playbooks/eval.md).

1. **Choose the comparison before running.** Fix the variants, tasks, exclusion rules, checks, and threshold for keeping instructions. Include a task where the guidance should stay inactive if unnecessary work is a risk. Reserve a short rubric for subjective judgments.
2. **Isolate each run.** Give each candidate a fresh workspace with ordinary project names, the selected instructions, and only the context a user would provide. Keep sibling variants, grading files, and revealing history out of reach. Avoid labels or prompts that identify the experiment, condition, or other candidates.
3. **Keep the task realistic.** Use the same user request and model settings across conditions. Ask for the deliverable. Avoid asking which skills the candidate used. Pilot the baseline to detect tasks that every candidate passes or fails.
4. **Run independent trials.** Use fresh sessions or isolated agents. Keep a record of all assigned trials, including failures and exclusions. Report the spread and treat differences within that spread as inconclusive.
5. **Grade without revealing the condition.** Run objective checks first. Show any independent judge anonymized outputs and the rubric. Use the same scale across variants. For pairwise judgments, reverse the order on a second pass, count reversals as ties, and check for a preference for longer answers.
6. **Check what candidates saw.** Inspect only authorized records from these runs for file reads, missing inputs, and leaks. Distinguish loaded instructions from files opened during the task. If the runtime lacks this evidence, flag the gap. Report results for all assigned runs before any subset that followed the protocol.
7. **Inspect the outputs yourself.** Reconcile disagreements with the judge, show blinded examples when human judgment matters, and apply the original decision rule. Report any missing controls that prevent a reliable conclusion.
