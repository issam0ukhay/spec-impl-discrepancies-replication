# Coding guide: spec–code discrepancies raised in review (RQ1)

**Version:** 0.6.1 (2026-12-12), used for the RQ1 sample of 341 PRs.
**Unit of analysis:** one *discussion unit* from `data/discussion_units_all.csv`: a PR-level comment (a conversation comment, or the text of a submitted review), or a file-level or hunk-level review thread (the first comment with all its replies).
**Question answered for each unit:** *Does a comment say that a specification and what the repository implements (code, tests or configuration) disagree?*

---

## 1. Definitions

**Specification.** A file that SpecMine labels as a spec (`is_spec = 1`) or as part of a spec folder (`is_specdir = 1`), shown in the unit as file category `spec` or `spec_folder`, and the items inside it (requirements such as `FR-004`, scenarios, success criteria, user stories, tasks such as `T012`, decisions, constraints). Typical files: `spec.md`, `plan.md`, `tasks.md`, `design.md`, `data-model.md`, `research.md`, `contracts/*`, `checklists/*`, and OpenSpec `proposal.md`, `design.md`, `tasks.md` and `specs/**/spec.md`. Each unit lists the spec files of its PR.

**Not specification:** README and other documentation (`docs/*.md`), generated reports, the PR description, agent or path instructions (`AGENTS.md`, `CLAUDE.md`), issues and tickets, code comments and docstrings.

**Implementation.** Everything the repository runs or ships: source code, tests, build and CI files, configuration (YAML, JSON, env files, manifests, schemas, deployment files), and the behaviour they produce.

**Discrepancy.** A comment says that the specification (what it states, or what it clearly implies) and the implementation or configuration of the repository disagree, in either direction: the code or configuration does not do what the spec says, or the spec does not describe what the code or configuration does (stale spec).

**Stale reference.** A comment says that a spec refers to another spec, a document or another non-code file of the repository (a path, folder, file or link) that no longer exists or has moved: the spec was not updated after the repository changed. A stale reference to code, tests or configuration (a source path, function, command or setting) is not a stale reference in this sense: it is a `DISCREPANCY`.

**Reviewer.** Anyone who comments on the PR except its author, person or bot. We record only the login of who raised the discrepancy (`raised_by`).

---

## 2. Labels (one per unit)

| Label | Use when | Example (paraphrased) |
|---|---|---|
| `DISCREPANCY` | A comment says a spec and the implementation or configuration disagree | "The spec says the 25 MB limit applies, but the handler accepts 50 MB." / "FR-007 requires retries to be configurable, but the timeout is hard-coded in `config.yaml`." / "Task T012 is checked but the endpoint is not implemented." / "spec.md still describes the old flow; the code now does Y." |
| `STALE_REFERENCE` | A spec refers to another spec, a document or another non-code file (path, folder, file, link) that no longer exists or has moved (see "Stale reference") | "These references point to `openspec/changes/add-x/`, which has been archived; update them to `openspec/changes/archive/...`." |
| `SPEC_ONLY` | A problem in the specification alone, **including two specs (or two parts of one spec) contradicting each other**: ambiguity, wording, missing sections, a disputed value, spec vs spec, spec vs agent instructions | "This requirement is ambiguous." / "plan.md says four components but spec.md says two." |
| `CODE_ONLY` | A problem in code, tests, configuration or non-spec documentation, with no claim that it disagrees with a spec | "Race condition here." / "The docs describe the old CLI output." |
| `NONE` | No issue: approvals, thanks, questions without a claim, summaries and walkthroughs, CI or coverage reports | "LGTM." / "## Walkthrough ..." |
| `UNCLEAR` | Cannot decide from the text (it is not clear which "requirements" are meant, or the text is cut) | Should be rare |

---

## 3. Decision rules

**3.1 The test.** Label `DISCREPANCY` only if you can fill both sides from the comment: **X** = what a spec says or implies, and **Y** = what the code or configuration of the repository does (or does not do), with the comment saying Y ≠ X. If one side is missing, it is not a discrepancy. A side may be named rather than spelled out: a comment that explicitly says a named spec (or spec section) and a named part of the implementation (file, function, setting or feature) do not match is `DISCREPANCY`, even if it does not detail what each says (e.g. "a spec/design mismatch in `_hydrate_node()` … update the spec to describe the actual behavior", with the spec named). A vague claim that names neither side ("this might not match the spec", "please check against the requirements") stays `UNCLEAR`. The file the comment is attached to does not matter; what the comment says does.

**3.2 Spec vs spec is never a discrepancy.** If both sides are specifications (two spec files, two sections of one spec, spec vs tasks, proposal vs delta spec), or a spec vs documentation or agent instructions, the label is `SPEC_ONLY`, except for stale references (3.2a).

**3.2a Stale references.** When the comment says a spec points to a path, folder, file or link of another spec, a document or another non-code file that no longer exists or has moved, the label is `STALE_REFERENCE`. When the stale path or name is code, tests or configuration (e.g. "spec.md says the handler is in `src/api/upload.rs`, but it moved to `src/http/`"), the label is `DISCREPANCY` (3.1). A disagreement about content between two specs (not a broken path) stays `SPEC_ONLY`.

**3.3 Only what the comment says.** We never infer a discrepancy by reading the spec and the code ourselves. A code defect that happens to break a requirement but does not mention the spec is `CODE_ONLY`. A comment that uses the spec only to justify the code ("this is intentional, the spec requires it") is not a discrepancy.

**3.4 Tasks and checklists.** A task marked done that the comment says is not implemented (or implemented differently) is `DISCREPANCY`, and so is "this is implemented but the task is unchecked". A task list that is only incomplete, with nothing about the code, is `SPEC_ONLY`.

**3.5 Several findings in one unit.** Check every comment of a thread and every finding of a review summary. If any one is a discrepancy, the unit is `DISCREPANCY`. Otherwise use the first label that applies in this order: `UNCLEAR` > `STALE_REFERENCE` > `SPEC_ONLY` > `CODE_ONLY` > `NONE`.

**3.6 Bots.** Code only the findings; walkthroughs, summaries and boilerplate are `NONE`. A bot finding that meets 3.1 is `DISCREPANCY`, with the bot's login as `raised_by`.

**3.7 Who raised it.** `raised_by` is the login of the first reviewer who states the discrepancy. If only the PR author states it, label `DISCREPANCY` with the author's login; it is excluded from the RQ1 counts.

**3.8 PR level.** A PR contains a discrepancy comment if at least one unit is `DISCREPANCY` raised by someone other than the PR author. `UNCLEAR` counts as "no"; we report how many PRs would change if it counted as "yes". `STALE_REFERENCE` does not count as a discrepancy; PRs with one are reported separately.

---

## 4. Fields to fill for each unit (in this order)

| Field | Content |
|---|---|
| `spec_side` | For `DISCREPANCY`: what the spec says or implies (X), from the comment; otherwise empty |
| `code_side` | For `DISCREPANCY`: what the code or configuration does (Y), from the comment; otherwise empty |
| `evidence` | The exact sentence(s) supporting the label, copied verbatim (empty for `NONE`) |
| `raised_by` | For `DISCREPANCY`: login of the comment author who states it (rule 3.7); otherwise empty |
| `spec_artifact` | Spec file or item named (e.g. `spec.md §3.3`, `REQ-010`, `T012`), empty if none |
| `rationale` | One or two sentences explaining the decision |
| `label` | `DISCREPANCY`, `STALE_REFERENCE`, `SPEC_ONLY`, `CODE_ONLY`, `NONE`, `UNCLEAR` |
| `confidence` | 1 (guess) to 10 (certain) |

---

## 5. Examples

| Unit | Label | Why |
|---|---|---|
| uno#23486, Copilot on `spec.md` ([link](https://github.com/unoplatform/uno/pull/23486#discussion_r3444244368)): "The spec says duplicate-name registration logs … both owning assemblies, but the registry implementation only logs the colliding name/uri." | `DISCREPANCY` (Copilot) | X = log both assemblies; Y = logs only the name |
| webspatial-sdk#1137, thread on code ([link](https://github.com/webspatial/webspatial-sdk/pull/1137#discussion_r3127304947)): "`useLayoutEffect` fires bottom up … However, spec mentions … parent onSpatialContentReady MUST run before child" | `DISCREPANCY` | A MUST of the spec that the code breaks |
| agent-eval-harness#88, PR comment ([link](https://github.com/fullsend-ai/agent-eval-harness/pull/88#issuecomment-4603393552)): "The spec mentions 'For CLI runners, merged into the subprocess env dict' but I don't think the implementation does that yet." | `DISCREPANCY` | Spec text vs missing implementation |
| cube-harness#297, review ([link](https://github.com/The-AI-Alliance/cube-harness/pull/297#pullrequestreview-4200489148)): "`evaluation_id` field description is stale … But the implementation uses `Path(output_dir).name` directly." | `DISCREPANCY` | Stale spec relative to the code |
| elasticstack#2076, github-actions[bot] ([link](https://github.com/elastic/terraform-provider-elasticstack/pull/2076#pullrequestreview-4037083622)): "`REQ-010`'s scenario says `config_json` … should fail during API-request build, but the current implementation rejects it earlier via schema validation" | `DISCREPANCY` (github-actions[bot]) | Requirement scenario vs code behaviour |
| adt-cli#119, Copilot on `discrepancy_report.md` ([link](https://github.com/abapify/adt-cli/pull/119)): "`openspec/.../spec.md` explicitly allows inline credentials … The discrepancy here seems specifically about the extra `~/.adt` auth-store resolution path" | `DISCREPANCY` (Copilot) | Attached to a non-spec file, but names the spec and says the implementation goes beyond it |
| adt-cli#119, threads on `discrepancy_report.md`: "Fix stale report date metadata"; "the CSRF handshake is already documented in `website/docs/…`" | `CODE_ONLY` | Report and documentation, no spec side |
| alkem-io/server#5834, on `spec.md` ([link](https://github.com/alkem-io/server/pull/5834)): "The given 25 MB limit is way above the maximum allowed …" | `SPEC_ONLY` | Disputes a spec value, nothing about the code |
| client-web, on `plan.md`: "This line says four shared components, but the technical-context section still states 'Two new shared CRD components'" | `SPEC_ONLY` | Spec vs spec (3.2) |
| client-web#9941, on `spec.md`: "steps still reference the removed CRD toggle … conflicts with the new CRD-only runtime clarification … As per path instructions" | `SPEC_ONLY` | Spec vs other spec text and path instructions (3.2) |
| deep_causality#663, cubic-dev-ai[bot] on `openspec/notes/.../gap-three-resolution-4-chemistry-fidelity.md` ([link](https://github.com/deepcausality-rs/deep_causality/pull/663#discussion_r3518340409)): "Two references to `openspec/changes/add-finite-rate-ionization-network/` point to a path that does not exist … The directory has been archived" | `STALE_REFERENCE` | A spec note points to a spec folder that was moved (3.2a) |
| ncps#1330, on `spec.md` ([link](https://github.com/kalbasit/ncps/pull/1330#discussion_r3364496766)): "Replace the 'TBD' placeholder in the Purpose section" | `SPEC_ONLY` | Incomplete spec |
| uno#23486, github-actions[bot] on code ([link](https://github.com/unoplatform/uno/pull/23486#discussion_r3431718846)): "The spec says the design targets single-threaded WASM …, but consumers on the desktop/mobile Skia hosts will use threads and will hit it." | `CODE_ONLY` | The code follows the spec; the claim is a race condition, not a spec–code mismatch |
| WebComPy#136, github-actions[bot] ([link](https://github.com/kniwase/WebComPy/pull/136#issuecomment-4374321815)): "This is acceptable per spec but still a minor code quality concern." | `CODE_ONLY` | Spec used as justification (3.3) |
| OpenSpec#424, on `docs/experimental-release-plan.md` ([link](https://github.com/Fission-AI/OpenSpec/pull/424#discussion_r2655533682)): "Documentation shows 'Created .claude/skills/...' but actual code outputs files with checkmark prefix" | `CODE_ONLY` | Documentation vs code, not a spec |
| client-web#9552, coderabbitai "## Walkthrough …" | `NONE` | Summary, no finding |

The PRs of these examples that are in the RQ1 sample (cube-harness#297, alkem-io/server#5834, adt-cli#119, claw-operator#161, ncps#1330, client-web#9941, deep_causality#663) are excluded from the evaluation of the LLM.

---

## 6. Change log

| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-12-10 | Draft for the pilot |
| 0.2 | 2026-12-10 | Spec = SpecMine `is_spec`/`is_specdir`; docs excluded; discrepancy tied to the file of the thread; `CODE_ONLY` covers non-spec docs |
| 0.3 | 2026-12-12 | Non-spec files count when the comment names a spec; several findings per review; implicit links not counted; "spec says X, code does Y" test |
| 0.4 | 2026-12-12 | Reviewers not classified (login only); one definition of "spec side"; stale only relative to the implementation; label order; PR-level counting; answer fields `spec_side`/`code_side` |
| 0.5 | 2026-12-12 | Simplified: one test (3.1) whatever the file; implementation explicitly includes configuration; what the spec clearly implies counts as X; spec vs spec is never a discrepancy (3.2); rules renumbered 3.1–3.8 |
| 0.6 | 2026-12-12 | After the discussion on deep_causality#663: new label `STALE_REFERENCE` (a spec points to another spec, document or non-code file that no longer exists or has moved; a stale code or configuration path stays `DISCREPANCY`); rule 3.2a; label order in 3.5; not counted as a discrepancy at PR level (3.8) |
| 0.6.1 | 2026-12-12 | After the discussion on WebComPy#186 (unit 16595): in 3.1, a side may be named rather than spelled out (named spec + named code part said not to match → `DISCREPANCY`); vague claims naming neither side stay `UNCLEAR` |

## RQ2 and RQ3 episode coding

The [v2 codebook](data/rq234_pilot_claude/rq2_rq3_codebook.json) defines the two-level labels for the episode forms. The [release report](audit/rq2_rq3_v2/README.md) records how the taxonomy was evaluated and applied across the corpus.

For RQ2, code the primary specification–implementation difference. Use **Missing case** for an unhandled scenario, **Missing check** for an absent guard or incomplete validation step, **Insufficient restriction** when a present rule permits a prohibited case, and **Missing update** when a required mutation is absent. Use **Outdated design** when the review-time evidence establishes a previous design and its replacement. Use **Removed item** for an identifiable item that previously existed. **Implementation approach** covers a different mechanism when the evidence establishes a difference alone.

For RQ3, code the responsible construct. A predicate, assignment, or call inside a method can be the primary construct. **Validation method** applies when the traversal, coverage, or validation algorithm is responsible. **Command invocation** applies to a shell or CLI operation across scripts, workflows, source code, and executable examples. Use the configuration categories when the surrounding declaration, schedule, job dependency, or template accounts for the discrepancy.

Record the review URL, the reviewed revision if known, the relevant specification text, and the implementation path or hunk. Treat a packet snapshot from a different revision as contextual evidence. Use **Unclear** when the evidence cannot establish the primary discrepancy or code construct. Retain unresolved protocol, applicability, and revision questions for manual validation.

### Human calibration through episode 40

The [human coding record](episode_lab/human_coding_1_40.json) retains the reviewer's decisions and the prior proposed pairs. The reviewer classified episode 6 as Missing case because a fixed status omits a scenario distinction, episode 21 as Method call for the title update, and episode 37 as Contract shape and Field declaration for a bundled change involving field names and field presence. Compare each new instance with its specific evidence before applying these interpretations.

The reviewer excluded episodes 9, 25, and 32. Episode 32 highlights the need to establish whether an example is an exhaustive interface contract. Episodes 35 and 36 carry a note that archived OpenSpec material was out of scope for that PR. Both are currently Include after the reviewer changed earlier Discuss decisions to Include. Retain the notes and review the authority of the particular requirement. New assessments marked Discuss require follow-up.
