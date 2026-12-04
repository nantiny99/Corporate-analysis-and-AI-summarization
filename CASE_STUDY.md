# Company Summary Assessment

## What a good summary is for this team, and why

The purpose of this exercise is to help a team screen companies without reading every field of a lengthy corporate record. A useful summary should explain what the company does, who owns it, how its financial position has changed, and whether its legal history or company status needs further attention. It should be quick to read, but not at the expense of accuracy.

I defined four review criteria: factual accuracy (35%), coverage of important information (30%), usefulness for a screening decision (20%), and clarity (15%). The weights are my evaluation design, not OneCredit's official grading rubric. I also tracked material errors separately because a wrong claim amount or ownership statement could mislead a reviewer even when the rest of the summary reads well.

The summaries are intended to identify questions for due diligence, not to approve suppliers, assign creditworthiness, or replace legal and financial verification.

## What you built

I used a single Jupyter notebook to inspect the dataset, generate company summaries with three language models, record basic performance measures, review selected outputs, and export one set of summaries for the supplied FastAPI viewer. The three models received the same company records and the same summarization instructions so that differences were less likely to be caused by prompt changes. Each completed response was saved to a JSONL file, allowing interrupted API runs to resume without discarding earlier results.

The supplied dataset contains **50 synthetic companies across 11 industries**. Of these, **48 are active and 2 are winding up**. Financial history is uneven: 38 companies have three financial years, 4 have two, 5 have one, and 3 have none. **18 companies have litigation records**. Based on the latest available financial information, 11 companies report net losses, 11 have negative operating cash flow, and 12 show a revenue decline where comparison is possible. These groups overlap and are not automatic indicators of a failed supplier.

I tested three models:

| Model | API used | Completed summaries |
| --- | --- | ---: |
| Gemini 3.1 Flash-Lite | Google Gemini API | 50 of 50 |
| GPT-OSS 120B | Groq API | 50 of 50 |
| Qwen 3.8 27B | Groq API | 50 of 50 |

All **150 summaries** were produced for the same 50 company IDs. They are saved separately as `summaries/v1.jsonl`, `summaries/groq_gptoss120b.jsonl`, and `summaries/qwen.jsonl`. The notebook also exported `summaries/best_model.jsonl` for the existing FastAPI viewer. That viewer reads saved Markdown summaries and displays versions side by side; it does not run the LLMs itself.

## How you know whether it's good

I checked that each output file contained one nonempty summary for each of the 50 source company IDs. This establishes coverage and file compatibility, **not** that the content is factually accurate.

I compared output length and the API timing records as supporting measures. Gemini generally produced shorter narrative summaries, Qwen was also relatively concise, and GPT-OSS often used longer tables. For the recorded API calls, the median times were **2.63 seconds for Gemini (45 logged calls)**, **2.99 seconds for GPT-OSS (45 calls)**, and **2.00 seconds for Qwen (50 calls)**. The log does not cover every request equally and can be affected by retries and network conditions, so these timings are descriptive rather than a controlled latency benchmark.

I also ran three automated critical-fact checks on every summary: whether winding-up status was mentioned when applicable, whether missing financial statements were acknowledged, and whether a company with litigation was incorrectly described as having none. The results were:

| Model | Checks passed | Flagged for review |
| --- | ---: | ---: |
| Gemini 3.1 Flash-Lite | 48/50 | 2 |
| GPT-OSS 120B | 49/50 | 1 |
| Qwen 3.8 27B | 50/50 | 0 |

Gemini was flagged for missing-financial-data wording in `SYN-000333` and possible litigation contradiction in `SYN-000674`. GPT-OSS was flagged for the winding-up wording in `SYN-000545`. These are text-pattern checks: a flag needs a source review, and a pass does not verify every amount, ownership statement or legal claim. Qwen's 50/50 here should not be interpreted as 100% factual accuracy.

For the human-review exercise I selected five companies representing different situations: Teguh Kirana Freight (settled plaintiff-side litigation), Jaya Prima Travel (losses and negative cash flow), Global Pacific Perunding (no financial statements), Cahaya Golden Systems (winding-up status and multiple legal cases), and Unity Global Trading (revenue growth accompanied by weaker profit and negative free cash flow). I reviewed the same five company IDs for each model, giving **15 recorded review entries**.

### Recorded human-review results

The uploaded `human_reviews.json` contains the following results. Scores are averages on a five-point scale. A material-error flag of 0 means no material error was marked *in that review file*.

| Model | Accuracy | Coverage | Usefulness | Clarity | Weighted score / 5 | Marked material errors |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Gemini 3.1 Flash-Lite | 4.0 | 4.0 | 4.0 | 4.0 | 4.0 | 0 |
| GPT-OSS 120B | 4.0 | 4.0 | 4.0 | 4.0 | 4.0 | 0 |
| Qwen 3.8 27B | 4.0 | 4.0 | 4.0 | 4.0 | 4.0 | 0 |

**These ratings are identical across all 15 entries. They do not establish that any model is more accurate or useful than the others.** The notebook exported **Gemini 3.1 Flash-Lite** after the recorded review scores and error flags tied. `best_model.jsonl` contains its 50 summaries. This is an operational selection, not evidence that Gemini is the most accurate model. In fact, Qwen passed more of the limited automated checks, though that result alone does not establish overall superiority.

### Source-based issue found

A closer check of Cahaya Golden Systems (`SYN-000545`) shows why the human review should be revisited. The original company record has four **pending defendant-side** cases with claim amounts of RM40,100, RM690,500, RM606,600, and RM1,165,200, totaling **RM2,502,400**. Gemini's summary instead states that the pending claims total **RM1.34 million**. GPT-OSS also misstates pending-case details and amounts in its summary. Qwen mentions some significant claims but does not supply the complete aggregate. The claims are allegations or pending amounts, **not confirmed liabilities**.

The recorded `material_error` flag for Cahaya was nevertheless 0 for all three models. This inconsistency means the review flags and scores should be corrected through another source-based pass before presenting the selection as final. I have not treated the recorded zero flags as proof of error-free outputs, and I have not claimed that all 50 summaries were manually fact-checked.

### What the results support

All three models completed the requested summarization task over the full dataset. Their outputs differ in length and presentation, and the focused source check found material risks in numerical and legal descriptions. The current human scores cannot distinguish the models. A defensible final selection needs more detailed claim-level checks or documented reasons for the review ratings, especially for complex litigation cases.

## What you'd do next, and how you'd keep improving it

My first improvement would be a small Python preprocessing step for facts that can be computed reliably. It would calculate revenue changes, identify individual majority shareholders only when their holdings exceed 50%, and total legal claims by **case status and company role**. The model would then write the explanation from those calculated figures, rather than performing arithmetic itself.

I would next revisit the five-company review, correct missed material-error flags, and record a short explanation for each score. I would inspect all automated flags against the original records and distinguish genuine omissions from wording differences. After that, I would expand the source-based checks to a larger sample of the 50 companies, especially those with winding-up status, no financial statements, negative cash flow, or complicated litigation. This would give a more meaningful comparison than the current tied scores. I would also monitor summary length, formatting consistency, missing information, generation failures, and API performance across repeated runs.

If used beyond this exercise, the system should always preserve the source records, prompt, model identifier, summary version, and review notes. Any actual supplier decision would still require checking the relevant corporate, financial, and legal documents. The dataset supplied for this assessment is synthetic, and the current results should not be interpreted as a production validation.

**Use of tools:** Gemini, GPT-OSS and Qwen generated the company summaries. ChatGPT assisted with notebook development, troubleshooting and drafting. Model outputs and review notes were checked against the supplied assessment files; limitations and unresolved scoring inconsistencies are reported above.
