- Your comparison is a regex baseline versus a single model, Gemini 2.5 Flash. A pure keyword baseline is a fairly weak comparator, so the LLM finding more in 28 disagreement cases is not surprising. How will you show that your yearly trends come from the task and not from this particular model and prompt? For example, will you run at least one other LLM, such as an open-weight model, on the held-out set?

- In regards to parsing failure, is there any particular reason for that or some kind of dependency that you found (e.g. older PDFs are more difficult to parse, there is some kind of difficult file format etc.)?

- Since your main goal is to analyse reporting trends over time, will you evaluate classification performance separately for each year? If the system makes more errors on older papers than on newer ones, it could create artificial trends in compliance.

- On slide 10 all 28 disagreements go the same way - the LLM always gives a higher status than the rules. For the yearly trends, the important thing is whether this difference is the same in every year. Newer papers are longer and use more standard "Limitations"/"Ethics" wording, so the LLM may be more generous there. Will you check whether the LLM-vs-human error rate is similar across years, so that the trend is not created by the evaluator?

- You ran Gemini once per paper, but even at temperature 0 a borderline label can flip between runs, and with four levels many calls are borderline. Will you rerun a subset of papers to measure how often labels flip, and report that next to the agreement with the human labels?

- Compliance with the limitations section jumped after it became mandatory in 2022, but reporting might have been improving anyway. How will you show that the rule caused the change and not a general trend?

- Slide 10 says the 14 pilot papers are being double-annotated right now, but slides 11 and 12 already walk through Gemini's per-paper findings on those same papers. Are the annotators the same team members who have seen these outputs?

- You mention that PDF parsers fail silently, so parse failures will be marked as "uncertain" rather than non-compliant. How will you actually detect a silent parse failure?

- When a paper reuses multiple datasets or models and only lists licenses for some of them, how does your four-level rubric score that partial disclosure?

- In your pilot only one paper disclosed AI assistance. Since you only see what authors write, how will you tell apart papers where no AI was used from papers where AI was used but not reported?

- Two people will label the sample by hand as your ground truth. How will you measure their agreement, and what will you do when they disagree on a label?

- In your parsing step, you remove checklists and redact e-mails, yet Gemini 2.5 Flash still receives the full paper text including titles and authors. Since older EMNLP papers (2020–2024) were likely in its pre-training data while newer ones (2025–2026) were not, how will you prevent parametric memory from inflating scores on older papers and ensure consistent evaluation across all years?

- Your presentation mentions that only two of the six reporting criteria are mandatory from 2022 onwards, while the others are simply tracked. Why is it important to monitor reporting practices even when there is no formal requirement, and what could these trends tell us about how reporting norms develop over time?

- Since you are selecting 20 papers per year, how will you ensure that the sample reflects the balance between EMNLP and Findings papers, rather than over- or under-representing either category?

- You check that 83 of 84 Gemini quotes appear verbatim in the paper. That shows the quote exists, not that it supports the label: a sentence mentioning a GPU does not mean the compute budget is reported. Will the human annotation also check whether each quote justifies the score, and will you report how often it does not?

- At 9:21 Gemini marked a position paper's compute reporting as "not applicable." Is "not applicable" a separate label from "missing" in your human annotation rubric?

- Authors often place details like compute budgets and dataset licenses in the appendix rather than the main body. Does your PDF extraction pipeline keep the appendices, and does your rubric treat disclosures in the appendix the same as those in the main text?

- Conference policies can take effect after papers have already been submitted. How will you account for differences between submission dates and publication years to avoid incorrectly classifying papers as noncompliant with requirements introduced after submission?
