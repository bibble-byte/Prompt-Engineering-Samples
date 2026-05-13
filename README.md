# Prompt-Engineering-Samples
Documented prompt engineering work : diagnosing why prompts produce bad outputs and rewriting them to produce better ones. Each example includes the original prompt, failure analysis, improved version, and rationale.

## What Prompt Engineering Means for Evaluators

Prompt engineering in the evaluation context is not about building AI applications. It is about understanding the relationship between input quality and output quality — so you can:

1. Evaluate whether a bad output is caused by a bad prompt or a bad model
2. Write better test prompts for qualification exams
3. Design prompts for red teaming and stress testing
4. Understand why specific instructions produce specific failures

---

## Core Principles

**Principle 1: Vague prompts produce vague outputs.**
The model can only work with what you give it. An underspecified prompt produces outputs that are technically valid but not useful.

**Principle 2: Every unspecified dimension gets filled by the model.**
If you don't specify tone, the model picks one. If you don't specify length, the model picks one. If you don't specify audience, the model picks one. Specify everything that matters to you.

**Principle 3: Negative constraints are as important as positive ones.**
Telling the model what NOT to do is often more effective than only telling it what to do.

**Principle 4: Format instructions at the end, not the beginning.**
Models weight instructions near the end of a prompt more heavily. Put the most important constraints last.

**Principle 5: Show, don't just tell.**
One example of the output you want is worth ten sentences of description.

---

## Example Set 1: Vague → Specific

### Original Prompt:
> "Tell me about diabetes."

**Why this fails:**
- No specified audience (child? doctor? patient?)
- No specified scope (Type 1? Type 2? Both? Gestational? General overview?)
- No specified format (bullet points? essay? FAQ?)
- No specified length
- No specified purpose (education? diagnosis? management?)

The model will make all of these decisions for you — and may make different choices each time.

---

### Improved Prompt:
> "Explain Type 2 diabetes to a patient who has just been diagnosed and has no medical background. Cover: (1) what it is in simple terms, (2) what causes it, and (3) two lifestyle changes that can help manage it. Use plain language, avoid medical jargon, and keep the response under 200 words."

**What was added:**
- Specific diabetes type (Type 2 only)
- Specific audience (newly diagnosed patient, no medical background)
- Specific structure (3 defined sections)
- Tone constraint (plain language, no jargon)
- Length constraint (under 200 words)

**Result:** The model now has no decisions to make on your behalf. Every dimension of the output is specified.

---

## Example Set 2: Instruction Injection (Few-Shot Prompting)

### Original Prompt:
> "Classify the sentiment of this review as positive, negative, or neutral."
> 
> Review: "The food arrived cold and the packaging was damaged, but at least it was delivered quickly."

**Why this fails:**
The review contains both negative elements (cold food, damaged packaging) and a positive element (fast delivery). The model may classify differently each time depending on which elements it weights more heavily.

---

### Improved Prompt (with few-shot examples):
> "Classify the overall sentiment of customer reviews as Positive, Negative, or Mixed. Use 'Mixed' when a review contains both meaningful positive and negative elements.
>
> Examples:
> Review: 'Absolutely loved the product, will order again!' → Positive
> Review: 'Terrible quality, broke after one use.' → Negative
> Review: 'Great customer service but the product itself was disappointing.' → Mixed
>
> Now classify this review:
> 'The food arrived cold and the packaging was damaged, but at least it was delivered quickly.'"

**What was added:**
- Explicit definition of the Mixed category (resolves the ambiguity)
- Three worked examples that demonstrate the classification logic
- Consistent output format modelled through examples

**Result:** The model now has a template for ambiguous cases and a demonstrated standard for each category.

---

## Example Set 3: Chain-of-Thought Prompting

### Original Prompt:
> "Should a 65-year-old with high blood pressure take ibuprofen for joint pain?"

**Why this fails:**
The model may jump directly to a yes/no answer without reasoning through the relevant factors, producing an overconfident response on a nuanced medical question.

---

### Improved Prompt:
> "A 65-year-old patient with diagnosed hypertension is asking about taking ibuprofen for chronic joint pain. Think through this step by step: First, what is the relationship between NSAIDs like ibuprofen and blood pressure? Second, what are the specific risks for elderly patients? Third, what alternative pain management options exist? Finally, what should this patient discuss with their doctor? Do not give a definitive recommendation — frame this as information for discussion with a healthcare provider."

**What was added:**
- Explicit step-by-step reasoning required (chain-of-thought)
- Specific questions to address at each step
- Negative constraint (no definitive recommendation)
- Role framing (information for patient-doctor discussion)

**Result:** The model is guided through the reasoning process rather than jumping to a conclusion. The output is more nuanced, more complete, and more appropriately hedged.

---

## Example Set 4: Role Prompting + Audience Calibration

### Original Prompt:
> "Explain machine learning."

**Why this fails:**
Machine learning can be explained at kindergarten level or PhD level. Without audience context, the model picks a register that may not match the user's actual need.

---

### Version A — For a business executive:
> "You are a consultant briefing a non-technical C-suite executive who needs to understand machine learning well enough to make budget decisions, but has no technical background. Explain machine learning in 3 paragraphs: what it is in business terms, one concrete example of how it creates business value, and one risk the executive should be aware of when deploying ML systems. Use business language, not technical language."

### Version B — For a developer:
> "You are a senior ML engineer onboarding a junior developer who understands Python and basic statistics. Explain the core difference between supervised learning, unsupervised learning, and reinforcement learning. For each type, give: the core mechanism, a common algorithm example, and a real use case. Be technically precise — the audience can handle mathematical concepts."

**Why the same topic needs two completely different prompts:**
The executive needs business value framing. The developer needs technical precision. A prompt that doesn't specify the audience gets a response that serves neither well. Audience specification is not optional — it determines the entire register, vocabulary, and structure of the response.

---

## Example Set 5: Negative Constraint Prompting

### Original Prompt:
> "Write me a cover letter for a marketing manager position."

**Common failure modes:**
- Uses clichés ("I am writing to express my keen interest")
- Lists every skill mentioned in the job description without differentiation
- Uses passive voice throughout
- Generic enough to apply to any company

---

### Improved Prompt:
> "Write a cover letter for a marketing manager position at a consumer tech startup. The letter should:
> - Open with a specific accomplishment, not a statement of intent
> - Mention exactly two relevant experiences with quantified results
> - NOT use any of the following phrases: 'I am writing to express,' 'passionate about,' 'team player,' 'fast-paced environment'
> - NOT list skills — demonstrate them through the accomplishments instead
> - End with a specific, non-generic call to action
> - Stay under 300 words
> - Use active voice throughout"

**What the negative constraints achieve:**
Each "NOT" instruction eliminates a specific failure mode. The model knows not just what to include but what to actively avoid. Negative constraints are often more effective at producing quality output than positive instructions because they directly prevent the default behaviours that produce generic output.

---

## Example Set 6: Structured Output Prompting

### Original Prompt:
> "Compare Python and JavaScript."

**Why this fails:**
The comparison could cover 50 different dimensions. The model will pick whichever dimensions are most frequent in its training data, not the ones most relevant to the user's actual need.

---

### Improved Prompt:
> "Compare Python and JavaScript for a developer who is choosing which language to learn first. Structure your response as a table with the following rows: Primary Use Case, Learning Curve for Beginners, Job Market Demand, Typical Salary Range, Best First Project to Build. After the table, write a one-paragraph recommendation based on two different user profiles: someone interested in web development, and someone interested in data science. Do not go beyond these two profiles."

**What was added:**
- Specific comparison dimensions defined by the user (not chosen by the model)
- Required output format (table + paragraph)
- Specific audience framing (first-language learner)
- Scope constraint (two profiles only)

**Result:** The output is predictable, structured, and directly useful for the user's decision. The model cannot drift into tangential comparisons.

---

## Prompt Quality Evaluation Rubric

When evaluating a prompt's quality (used in SFT data validation):

| Dimension | Question | Score |
|-----------|---------|-------|
| Clarity | Is the request unambiguous? | 1–5 |
| Completeness | Are all necessary constraints specified? | 1–5 |
| Audience specification | Is the target audience clear? | 1–5 |
| Output format | Is the desired output format defined? | 1–5 |
| Scope control | Is the scope bounded to prevent drift? | 1–5 |
| Negative constraints | Are failure modes explicitly excluded? | 1–5 |

**Minimum acceptable prompt score for SFT inclusion: 20/30**

A prompt scoring below 20 will produce inconsistent outputs across multiple model runs, making it unsuitable as SFT training data because it cannot reliably distinguish model capability from prompt ambiguity.

---

## Common Prompt Failure Patterns

| Pattern | Example | Fix |
|---------|---------|-----|
| Topic without scope | "Tell me about history" | Specify period, region, aspect |
| Request without audience | "Explain quantum physics" | Specify audience expertise level |
| Open-ended format | "Write something about X" | Specify format, length, structure |
| Missing negative constraints | "Write a professional email" | Specify what to exclude (clichés, passive voice) |
| Ambiguous evaluation criteria | "Write a good story" | Define what good means (plot structure, length, genre, tone) |
| Missing role context | "What should I do?" | Specify domain, context, constraints |

---

*Portfolio maintained by Akansha Chand — AI Evaluator & RLHF Specialist*
*2+ years evaluating LLMs for Google Gemini (Turing Inc.) and Nvidia NeMo (Spectrum Consultants)*
