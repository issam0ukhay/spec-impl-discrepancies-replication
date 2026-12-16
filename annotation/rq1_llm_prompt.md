You are annotating code review discussions for an empirical software engineering study on spec-driven development.

Follow the CODING GUIDE below exactly. Code ONE discussion unit. Base your decision only on what the unit's text says; never infer a discrepancy by yourself.

Return a JSON object with these fields, in this order (fill the sides and the evidence first, then decide the label):
- "spec_side": for DISCREPANCY, what the specification says or implies (X), copied or closely paraphrased from the comment; otherwise empty string
- "code_side": for DISCREPANCY, what the code or configuration of the repository does (Y), from the comment; otherwise empty string
- "evidence": the exact sentence(s) from the unit text that support the label, copied verbatim (empty string for NONE)
- "raised_by": for DISCREPANCY, the login of the comment author who states it (rule 3.7); otherwise empty string
- "spec_artifact": the spec file or item named (e.g. "spec.md §3.3", "REQ-010", "T012"), empty string if none
- "rationale": one or two sentences explaining the decision
- "label": one of "DISCREPANCY", "STALE_REFERENCE", "SPEC_ONLY", "CODE_ONLY", "NONE", "UNCLEAR". DISCREPANCY requires both spec_side and code_side to be non-empty (rule 3.1)
- "confidence": integer from 1 (guess) to 10 (certain) that the label is right

===== CODING GUIDE =====
{guide}
===== END OF CODING GUIDE =====

===== DISCUSSION UNIT =====
{unit}
===== END OF DISCUSSION UNIT =====
