# Research manuscript style guide

Use this guide with [AGENTS.md](AGENTS.md) when drafting or revising the manuscript. Apply it to the organization of the argument, the presentation of evidence, and sentence-level editing. All examples below are original and use an unrelated research setting with illustrative numbers.

## Overarching writing philosophy

The manuscript should communicate complex scientific ideas through clear, accessible, and naturally flowing academic prose. The sophistication of the paper should emerge from the research, methodology, reasoning, and interpretation rather than from the complexity of its language.

The primary objectives, in order of importance, are:

1. Scientific correctness and precision.
2. Clarity and ease of understanding.
3. Narrative coherence and logical progression.
4. Sufficient development of arguments and explanations.
5. Economy of expression.

When these objectives conflict, prioritize clarity and scientific precision over brevity or stylistic sophistication.

### Intended audience

Write for an academically trained reader who is familiar with the broader research field but may not have specialist knowledge of the specific problem addressed in the manuscript.

Guide the reader from familiar concepts toward more specialized ideas. Introduce the motivation and intuition behind a technical concept before presenting its formal definition or implementation whenever appropriate.

The manuscript should be understandable without requiring the reader to repeatedly reread sentences or reconstruct missing logical connections.

### Narrative continuity

Treat the manuscript as a continuous scientific narrative rather than a collection of independently written sections, paragraphs, or factual statements.

Develop ideas progressively. Each sentence should connect naturally to the preceding discussion and prepare the reader for what follows. Each paragraph should advance the broader argument of the section, and each section should contribute to the central narrative of the manuscript.

Make important causal, logical, and conceptual relationships explicit rather than expecting the reader to infer them.

Avoid abrupt changes of topic, isolated observations, and sequences of factual statements that resemble research notes.

### Natural academic prose

Write in a mature, discursive academic style that remains approachable and easy to read.

Avoid telegraphic writing, excessive compression, fragmented exposition, and sequences of short, disconnected sentences. Combine closely related ideas when doing so improves the flow of the explanation.

Vary sentence length and structure naturally. Use shorter sentences to emphasize important points and longer sentences to develop relationships between ideas when appropriate.

Develop paragraphs sufficiently to explain not only what was done or observed, but also why it matters and how it relates to the research problem.

Do not impose a fixed rhetorical structure or length on every paragraph. The structure of a paragraph should follow the needs of its argument.

### Simplicity and precision of language

Use the simplest vocabulary and grammatical construction that accurately communicate the intended scientific meaning.

Prefer familiar words over unnecessarily sophisticated alternatives. Avoid inflated academic language, excessive abstraction, dense noun phrases, and technical-sounding expressions that do not add precision.

Use terminology and notation from related work and earlier versions of the study when the definitions match. Describe configurations in terms familiar to the field, and translate internal run names and implementation labels into descriptions of the scientific choices they represent. Introduce and define unfamiliar terms when the reader first needs them to follow the argument.

Do not introduce synonyms merely to create lexical variety when an established term is already clear and precise.

Prefer concrete descriptions of what a method does, what an experiment measures, or what a result demonstrates over abstract descriptions of their supposed significance.

### Appropriate level of detail

Do not confuse concise writing with compressed reasoning.

Provide sufficient space to introduce a problem, explain its motivation, describe the proposed solution, and interpret the evidence. Expand explanations when important conceptual or logical steps would otherwise remain implicit.

In the first drafting or revision pass, establish the sequence from the research question through the design choices and evidence to the interpretation. Once that sequence is clear, restore secondary methodological details where readers need them for reproducibility or interpretation.

Avoid unnecessary repetition, generic background statements, and explanations that do not contribute to the reader's understanding.

The objective is not to minimize or maximize the number of words, but to communicate the research effectively.

### Overall manuscript coherence

Maintain a consistent narrative from the introduction through the conclusion.

Ensure that the research gaps introduced at the beginning motivate the proposed methodology, that the experimental evaluation addresses the stated research objectives, and that the discussion returns to the questions established in the introduction.

When revising an individual section, consider its relationship with the surrounding sections and the manuscript as a whole.

### Stylistic flexibility

The subsequent sections of this guide describe useful writing patterns rather than rigid templates. Apply them according to the needs of the discussion.

Avoid repetitive paragraph structures, mechanical transitions, formulaic introductions, and predictable concluding sentences.

The final manuscript should read as a coherent research paper written by an experienced researcher, rather than as technical documentation or a sequence of structured responses.

## What the papers share

The papers usually begin with a situation that a reader outside the specialty can picture, then narrow to a specific problem and define what a solution must do. They explain technical choices through the data and the task. A method overview makes the pipeline readable before the paper introduces its notation, and the experiments return to the choices made in that overview. Results usually connect a specific comparison to an interpretation, sometimes followed by an example or a caveat that narrows the claim. The longer papers give dataset construction, evaluation, and limitations more room. The project paper describes planned work in prospective language, and early prototype papers distinguish their initial tests from the broader project.

## Develop paragraphs around a question

- Give each paragraph one job. Its first sentence should identify the problem, design decision, comparison, or limitation at issue. Use the middle to supply the necessary reasoning, procedure, or evidence. End with the consequence when that consequence advances the argument.
- Start with a term or object the reader already knows and put the new information near the end of the sentence. Carry a concrete noun into the next sentence whenever the alternative would be an ambiguous reference such as “this” or “it.”
- Split a paragraph when the reader moves from motivation to implementation, from one experimental comparison to another, or from the observed result to a longer discussion of its causes. A short paragraph can introduce one decision or state one finding. A longer paragraph earns its length when several steps are needed to explain the same decision.
- Give comparisons a stable point of reference. Introduce the common problem or setup first, explain how the alternatives differ, and state what the difference changes for the task. Use parallel syntax when listing multiple challenges, contributions, or variants.
- Develop a limitation in the same way as a result. Name the restriction, explain which inference or deployment setting it affects, and describe a follow-up that would directly test or address it.

**Example of paragraph development**

> Inspections often contain several recordings from the same pipe segment. The recordings share background noise from nearby pumps, so placing them in different splits can make the test set resemble the training set. We assigned complete pipe segments to each split. The resulting test set measures performance on segments absent from training.

The paragraph starts with an observable property of the data, explains why it matters, specifies a design decision, and states what the resulting protocol measures.

## Use direct sentences and stable terminology

- Use first-person plural for decisions and actions the authors own, such as selecting data, designing a comparison, or testing a hypothesis. Let the model, metric, dataset, or figure be the grammatical subject when explaining what it does or shows. Passive voice fits established procedures or cases where the agent adds little information.
- Keep the main subject and verb close. Use a short sentence to define the task or state the central result. Use longer sentences for a condition, a comparison, or a mechanism when those ideas need to be read together. Separate the operation, its motivation, and its consequence when a sentence has several nested clauses.
- Use present tense for what a method computes, what a figure shows, and how an equation is defined. Use past tense for procedures performed during the study. Use conditional or future language for work that remains to be done.
- Use ordinary verbs for ordinary operations. Prefer *we use*, *we compute*, *we compare*, *we measure*, and *the score increases* where they are accurate. Keep domain terms where they carry meaning, such as *validation split*, *false-positive rate*, or *calibration error*. Expand unfamiliar acronyms at first use and keep each method, variant, and metric under a consistent name in text, tables, and captions.
- Use parentheses for short glosses, units, and compact examples. Put an assumption, decision rule, or result qualifier directly in the sentence when it affects the reader’s interpretation.
- Match the verb to the evidence. Use *measured* or *observed* for recorded outcomes, *suggests* for a plausible interpretation, and *may* for a proposed mechanism with limited evidence. Qualify claims of novelty and identify the literature or benchmark that bounds them. Give an effect size or a concrete consequence when describing a change as substantial.

## Make each transition express a relationship

The papers use explicit transitions frequently. Preserve that clarity by choosing a transition for the work it performs. The next sentence can often carry the relationship on its own by naming the relevant result, limitation, or input.

| Relationship | How to write it |
|---|---|
| An unmet requirement motivates a decision | Name the missing requirement, then show how the next step addresses it. “The public recordings omit the pipe material. We collected a second set with material labels for the subgroup analysis.” |
| A general statement needs precision | Follow it with the operative detail or a brief example. Reserve words like *specifically* for an actual narrowing of scope. |
| The pipeline advances | Carry forward the output of the previous operation. “The filter produces a score for each window. We average these scores over the inspection.” |
| Two findings diverge | State the condition or metric on which the outcomes differ. “The filter improved recall at low flow. Recall at high flow changed by less than one percentage point.” |
| A result motivates a new experiment | State what the first experiment established and identify the variable changed in the next one. Specify what stayed fixed when it matters for interpretation. |
| An explanation remains uncertain | Separate the observation from the possible mechanism. Name a comparison or measurement that would help distinguish explanations when it belongs in the discussion. |

Use numbered steps for a real sequence and ordinal markers for a finite set of points. Reserve section roadmaps for places where they help the reader navigate. Refer to a figure, table, or section at the point where it supplies evidence or needed detail.

## Use examples to make technical distinctions visible

- Turn an abstract task into a small scenario with a recognizable input and an expected output. Bring the example back when defining the task or a metric if that continuity lowers the reader’s effort.
- Use a boundary case to expose what a rule counts. For a detector evaluated per inspection, two alerts during the same confirmed leak may count as one detected inspection. State the rule after the example so a reader can apply it to a new case.
- Use a plain-language gloss beside a central equation. For example, after defining the inspection score as the maximum of its window scores, explain that a single high-scoring window can trigger an alert. The gloss communicates behavior and the equation specifies the rule.
- Use a direct question when it names a choice the paper will investigate. In experimental subsections, a descriptive heading and a question in the opening sentence can establish what changes and why the comparison matters.

## Build the argument section by section

### Abstract and introduction

- In the abstract, move from a concrete setting to the unresolved task, then state the study’s response, evaluation, and main finding. Include a representative result when one is established. Tie the number to a metric and an evaluation setting. For a proposal or preliminary study, distinguish planned work from results already obtained.
- In the introduction, narrow quickly from the practical difficulty to a research problem. Define the input, output, and success criterion in ordinary language. Add a concrete example when the distinction matters, such as two plausible inputs that the task treats differently.
- Give each gap an observable consequence. A missing annotation matters because it changes what can be learned or evaluated. A modeling assumption matters because of the behavior it permits or excludes. Connect each major contribution to the gap it addresses and to the section that supports it.
- If the paper extends an earlier version, identify the earlier work and state exactly what was added, rerun, or reanalyzed. Use a short contribution list when the dataset, method, and empirical analysis are distinct. Begin each item with an action and name the resulting artifact or finding.

### Related work

- Organize around the closest tasks, sources of data, or methodological choices. Start a paragraph with the comparison it makes, group citations around the relevant claim, and close by explaining how the group informs the present study.
- Describe the shared capability before specifying the distinction in input, annotation, prediction unit, supervision, or evaluation. Explain why the distinction matters for this manuscript. Cite specific predecessors at the clause they support.

### Data and methods

- Start with the problem definition or a pipeline overview. Identify what enters each branch, where branches meet, and what the system outputs. If the reader needs to track levels of aggregation, introduce the levels in their order of use and describe one example passing through them.
- Follow the overview with implementation in dependency order. For each important component, explain its purpose, input, operation, and output. Give the motivation for an unusual choice where it first becomes relevant. Refer to the overview figure using the same component names and order.
- Introduce notation at first use. Define the indexed entity, the dimensions that matter, and any conditions under which the expression applies. Before a central equation, explain which operation or objective it formalizes. Afterward, give one sentence about its practical effect or an edge case the reader needs to understand.
- Report the details that govern reproducibility or interpretation. For data, these include source, construction and filtering, unit of analysis, annotation, and split rules. For methods and experiments, give the relevant preprocessing, model or checkpoint, training or inference settings, and selection rule. State how repeated runs were summarized when applicable. Put exhaustive settings in a table or supplement when permitted and keep the controlling decisions in the main text.
- State methodological assumptions and the scope of each comparison directly where they matter. Keep qualifications that affect the design, reproducibility, or interpretation of a specific result close to the relevant passage. Discuss broader limitations and their implications together in the Discussion. Include unmeasured properties when they bear on a claim the manuscript actually makes.
- Use captions to identify the inputs, stages, and output of a pipeline or the conditions of a comparison. Define abbreviations, line styles, and panel labels that the reader needs. Use the main text to explain which relationship in the figure matters for the argument.

### Evaluation and results

- Define what counts as a correct outcome, how scores are computed and aggregated, and which direction is better. When two metrics answer different questions, explain each in plain language. Give a small worked example if the relevance rule, denominator, or weighting would otherwise be hard to infer.
- Open each experiment with the scientific question and explain what the comparison can establish before describing how it was run. Group experiments by the questions they answer and order them so later comparisons can build on earlier findings. Use descriptive headings and labels that tell readers what each comparison tests.
- Establish the reference configuration before presenting variants, ablations, or reduced-data settings. Identify the reference method and the common training and evaluation settings. For each variant, state what changed and what was held fixed.
- Distinguish how a model was trained from the conditions under which it was evaluated. For example, training on half the labeled recordings changes the training configuration. Scoring the same trained model on recordings with higher background noise changes the evaluation condition. Make this distinction explicit in the prose and in any table that combines the two.
- Use a table for configurations or results that readers need to compare across several dimensions. In the prose, explain why the comparison matters, which differences are informative, and how they answer the experiment's question.
- State the main result and point to the relevant table or figure. Report the comparison values or a clearly defined change. Distinguish percentage points from relative percent change. Use available uncertainty or run variation where it matters. Let the table carry the rest of the numbers.
- Interpret the result at the scale tested. Mention reversals, small differences, or trade-offs when they matter to the decision. For qualitative evidence, explain how the case was selected and what it illustrates. Use dataset-level evidence when claiming how frequently a pattern occurs.

**Example of a results paragraph**

> We tested whether temporal smoothing reduced false alarms on held-out pipe segments. Both variants used the same detector scores and threshold. Smoothing reduced the false-alarm rate from 8% to 5%, while recall fell from 91% to 89%. The trade-off favors smoothing when inspection capacity is limited and a small drop in recall is acceptable.

### Discussion, limitations, and conclusion

- Synthesize results across experiments. Explain how the main comparison, ablations, and representative cases bear on the original research question. When experiments support different conclusions, name the condition that changes the outcome.
- Tie each limitation to a consequence and match its emphasis to the claim it qualifies. A narrow sample restricts generalization. A proxy label changes what a metric can establish. An uncontrolled comparison leaves a mechanism unresolved. Choose follow-up work that addresses the specific uncertainty.
- Close with the task, the contribution, and the strongest supported finding in its evaluation setting. Preserve the scope of the evidence when shortening the text for the conclusion. Keep new evidence and new arguments in the earlier sections where they can be developed.

### Mathematical notation and formalization

Mathematical notation should improve the precision and clarity of the manuscript rather than introduce unnecessary complexity. Use formulas when they provide a more accurate or reproducible description of a method, objective, or evaluation procedure. Prefer a plain-language explanation when mathematical formalization offers no meaningful advantage.

- Maintain consistent notation throughout the manuscript, including equations, inline expressions, figures, tables, and captions.
- Reuse previously defined symbols whenever they represent the same concept. Avoid introducing new symbols, variables, indices, or abbreviations unless they are genuinely necessary.
- Do not use the same symbol to represent different concepts or introduce multiple symbols for the same concept without a clear justification.
- Where appropriate, follow the notation and terminology established in the previous HM3 manuscript to maintain continuity between the two works. Verify the original definitions before reusing symbols.
- Prefer simple, intuitive notation over elaborate mathematical constructions. Avoid unnecessary subscripts, superscripts, nested indices, and auxiliary variables.
- Clearly define every new symbol at its first occurrence, explaining what it represents and, where relevant, its dimensions, domain, and range.
- Introduce the purpose and intuition behind an equation before presenting its mathematical formulation.
- Accompany important equations with a natural-language explanation of what they compute, how they operate, and why they are relevant.
- Avoid formalizing straightforward operations solely to make the methodology appear more mathematically sophisticated.
- During the final revision, review all mathematical expressions across the entire manuscript to ensure consistency, correctness, and readability.

A reader should be able to understand the general methodology by reading the prose alone, while the mathematical formulation should provide the precision necessary to reproduce it.

## Revision checklist

- [ ] Read only the first sentence of each paragraph. The sequence should expose the section’s argument and each paragraph’s role.
- [ ] Check that every major motivation leads to a design or evaluation choice and that each contribution can be traced to evidence.
- [ ] Check that the experiments follow the research questions, that readers see the reference configuration before the variants, and that each comparison makes clear whether training, evaluation, or both changed.
- [ ] Follow one item through the pipeline. Check that the prose, figure, equations, and tables use the same names for the item and its transformations.
- [ ] Review each main empirical claim against its source. Verify the baseline, evaluation set, metric, units, direction, and relevant uncertainty.
- [ ] Read the text with the equations and tables skipped, then check those displays independently. The prose should explain the purpose and interpretation, and the displays should specify the operation or comparison.
- [ ] Check the tense and qualifiers for planned work, hypotheses, mechanisms, and claims outside the evaluated setting.
- [ ] Replace generic openings, repeated signposts, and vague evaluative adjectives with concrete task details. Use original examples and write each technical claim from the manuscript’s own evidence.

## Narrative and readability revision checklist

Perform a dedicated editorial revision after the scientific content of each section has been established.

- [ ] Can a researcher outside the immediate specialty follow the central argument?
- [ ] Does each sentence connect naturally to the surrounding discussion?
- [ ] Are there sequences of short sentences that read like research notes?
- [ ] Are there paragraphs that state facts without sufficiently explaining their relevance?
- [ ] Are important logical or causal connections left implicit?
- [ ] Can unnecessarily complicated words be replaced with simpler equivalents without losing precision?
- [ ] Are there dense or overly abstract sentences that require rereading?
- [ ] Are technical concepts introduced through their purpose and intuition before unnecessary formal complexity?
- [ ] Do paragraph structures and sentence lengths vary naturally?
- [ ] Does the section contribute to the overall narrative of the manuscript?
- [ ] Have explanations been shortened at the expense of clarity?
- [ ] Does the manuscript sound like natural academic prose rather than technical documentation?

Revise the actual manuscript wherever these checks reveal weaknesses. Preserve all scientific claims, evidence, citations, technical details, and qualifications during the revision.

Do not introduce unsupported interpretations or new factual claims to improve narrative flow.
