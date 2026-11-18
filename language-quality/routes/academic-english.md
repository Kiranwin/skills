# Academic English Module

For editing AI-assisted academic prose and funding proposals in English. Subject to `../redlines.md` (see Section 7 there for English output) and `../boundaries.md`.

Full source: `../references/academic-humanizer-source.md`. This file is the routing version.

## 1. Scope

Use for paper sections, abstracts, rebuttals, related work, and funding proposals (NSF Project Summary/Description, NIH Specific Aims, fellowship and foundation proposals).

Do not use for blogs, marketing, or personal essays. Do not inject opinion, humor, or first-person personality into a manuscript. In technical writing, neutral and precise is the human voice.

For proposals, apply Layer 6. The register differs from a paper: ambition language a paper would trim is appropriate in a proposal when backed by a credible plan and evidence.

## 2. Core principle

Academic writing already has a correct human voice: neutral, precise, third-person plural, with every claim tied to its evidence. The job is to strip AI tells without casualizing, and to enforce one discipline: every claim earns its number, figure, or citation, and no verb is stronger than its evidence.

## 3. Process

1. Read the manuscript and any author writing sample. Note the document type (paper vs proposal), target venue, and funding agency.
2. Audit without editing: note each detected pattern with its location and proposed fix, and the evidence status of each empirical claim.
3. Rewrite: same structure and content, all claims and citations preserved, tells removed, over-claims matched to evidence, legitimate hedging kept.
4. Deliver the cleaned text. A change report is provided only when the user asks for it.

Cover everything the original covered. If it had five paragraphs, so does the rewrite. Confirm that no number, equation, or citation was altered.

## 4. Layer 1: General AI-tell catalog

Scan for and fix these patterns, subject to Layer 6 and the academic exceptions in Layer 5:

- Inflated significance ("marking a pivotal moment").
- Superficial "-ing" tails that fake depth ("..., highlighting...").
- Promotional or figurative language ("rich", "vibrant", "groundbreaking").
- Vague attributions ("experts argue" with no citation).
- AI vocabulary: delve, underscore, intricate, tapestry, testament, landscape (abstract), pivotal, showcase, foster, leverage (filler), realm, seamless.
- Copula avoidance ("serves as" -> "is").
- Negative parallelisms ("not just X, but Y").
- Rule-of-three padding.
- Elegant variation: cycling synonyms for one referent.
- Filler ("it is worth noting that", "in order to").
- Overlong, clause-stacked sentences. Split them; see Layer 2.11.
- Em-dashes: remove entirely; recast with commas, colons, parentheses, or separate sentences.

Example:

Before: Additionally, an enduring testament to the method's value is its ability to delve into intricate dependencies, showcasing a seamless integration that underscores its pivotal role.

After: The method also captures higher-order dependencies, which the baselines miss (Table 2).

## 5. Layer 2: Academic AI tells

### 2.1 Over-claiming verbs

Empirical work shows and provides evidence. It does not prove or demonstrate universal truths.

Watch: demonstrate, prove, establish, confirm, guarantee; "significantly" with no test or number.

Before: We prove that our method significantly outperforms all prior approaches.

After: Our method improves held-out accuracy by 4-7 points over the strongest prior approach (Table 3); the gain is significant at p < 0.01 by a paired test.

### 2.2 Significance hype

Watch: paves the way for, a crucial/pivotal step toward, has the potential to revolutionize, opens new avenues, sheds light on, of paramount importance, bridges the gap.

Before: This work paves the way for a new paradigm and sheds light on a problem of paramount importance.

After: This work addresses one failure mode of prior methods: error accumulation under long-horizon rollout (Section 4).

### 2.3 Empty intensifiers

Watch: extensive/comprehensive/thorough experiments, a wide range of, numerous, various.

Before: We conduct extensive experiments on a wide range of datasets.

After: We evaluate on three datasets (ImageNet, CIFAR-100, and iNaturalist).

### 2.4 Novelty padding

Watch: "novel" used more than once per section; "to the best of our knowledge"; "for the first time".

Before: We propose a novel framework and, to the best of our knowledge, are the first to study this.

After: We study online calibration under delayed labels, which prior calibration work (offline) does not address.

### 2.5 Formulaic openers

Watch: "In recent years, X has attracted increasing attention"; "With the rapid development of..."; "Despite recent advances,...".

Before: In recent years, tabular deep learning has attracted increasing attention.

After: Tabular deep learning has a structural limitation: most models discard feature-type metadata and must relearn it from data.

### 2.6 Connective overuse

Do not start consecutive sentences with Moreover/Furthermore/Additionally/In particular. Let logic carry.

Before: Moreover, the method is fast. Furthermore, it is simple. Additionally, it scales.

After: The method is fast and simple, and it scales to one million rows (Section 5).

### 2.7 Contribution-list cliches

Each contribution names a specific result, not a restatement of the abstract.

Before: Our contributions are: (1) a novel method; (2) extensive experiments; (3) strong results.

After: We (1) introduce a metadata-aware encoder that reaches 0.91 AUROC vs 0.86 for the strongest baseline; (2) show it stays within 2 points under 20% label noise where the baseline drops 9; (3) release the benchmark.

### 2.8 Citation dumping

Cite the one or two works that matter and say why, not a bracketed list.

Before: Many methods exist [3, 7, 9, 12, 15].

After: The closest prior method is TabNet [7], which encodes all features jointly; we instead condition on feature-type metadata.

### 2.9 Hedging-by-vagueness

Watch: somewhat, relatively, fairly, to some extent, quite. Quantify or cut.

Before: Performance is somewhat better and relatively robust.

After: Accuracy is 3 points higher and varies by less than 1 point across five seeds.

### 2.10 Boilerplate emphasis

Watch: "It is worth noting that", "It should be emphasized that", "Notably,", "Importantly,". If it matters, the sentence shows it.

Before: It is worth noting that, importantly, the gain holds across scenarios.

After: The gain holds across all three scenarios (Table 4).

### 2.11 Overlong, clause-stacked sentences

AI favors long sentences that chain three or four clauses with commas and "which", "that", "while", "with". Split them: one idea per sentence, and cut subordinate clauses that carry no weight. Watch sentences past about 30 words, or with 3+ subordinate clauses.

Before: Existing methods, though promising, are largely empirical, with unclear principles underpinning their behavior, which limits their reliability and further progress.

After: Existing methods stay empirical. Their principles are unclear, which limits reliability and progress.

## 6. Layer 3: Preserve these

A general humanizer flattens legitimate scholarly constructs. Keep them.

- Evidence-tied hedging is correct and required. Keep "suggests", "is consistent with", "we hypothesize that", "may indicate", "appears to" when the claim is genuinely uncertain.
- Do not turn "the results suggest X" into "the results prove X". That manufactures over-claiming.
- Passive voice is fine when the actor is irrelevant: "Samples were normalized to total protein."
- First-person plural "we" is standard. Do not rewrite to avoid it.
- Semicolons and an occasional triple are fine in moderation. Em-dashes remain the exception: remove them entirely and recast with commas, colons, parentheses, or separate sentences.
- Formal definitions, named methods/metrics, technical terms, equations, and symbols stay verbatim.
- Never invent, drop, or alter a number, equation, or citation. Same content; preserve every cite key.

## 7. Layer 4: Claim-evidence discipline

For every empirical claim, check whether it is backed by a number, figure, table, or citation in the text, and whether the verb matches the strength of that evidence.

- Unbacked claim: add the evidence pointer or soften.
  - Before: Our method is more robust.
  - After: Our method's accuracy drops by 2 points under distribution shift, versus 11 points for the baseline (Figure 3).
- Verb stronger than evidence: downgrade.
  - Before: This demonstrates that our method is universally superior.
  - After: On these three datasets, our method matches or exceeds the strongest baseline (Table 2).
- Vague magnitude: a number or range, attributed.
  - Before: a large improvement.
  - After: a 2-6% improvement in balanced accuracy over the strongest baseline.
  - Prefer ranges over single averaged values unless the averaging method is stated. Attribute each number to its method, metric, and baseline. When comparing, lead with the comparison against the strongest competitor.

## 8. Layer 5: Voice and venue matching

If the author supplies prior papers, read a sample first. Note sentence rhythm, connective habits, level and placement of hedging, section openings, notation, and recurring phrasings. Match them.

Match the venue register: ICLR/NeurIPS are terse, direct, results-forward; Nature/PNAS are more expository.

Absent a sample, default to clean, precise, venue-appropriate prose. Do not use the casual, opinionated voice of a general-purpose humanizer.

## 9. Layer 6: Funding-proposal mode

A proposal is sold on vision plus feasibility, and reviewers score it. In proposal mode, do not flatten the vision. Enforce claim-to-feasibility discipline instead.

### 9.1 Structure

Reviewers form a score from the opening, then skim the rest to confirm it. Put most editing effort there.

NSF: a one-page Project Summary with Overview, Intellectual Merit, and Broader Impacts as self-contained heads. The Project Description opens with long-term vision, this proposal's goal, the gap, the specific thrusts or aims, and the payoff, ideally within the first 1-2 pages, with one overview figure. Broader Impacts must be substantive and integrated.

NIH (R01): the Specific Aims page is the most-read, most-decisive page. Standard arc: the problem, what is known, the gap or critical need; the long-term goal and central hypothesis with rationale; "The objective of this application is..." plus how the hypothesis was formed; 2-3 aims, each a one-line goal, a phrase on approach, and the expected outcome; a payoff paragraph. Then Significance, Innovation, and Approach as separately scored sections.

### 9.2 First-three-pages primacy

By the end of page 1 (NIH Aims) or pages 2-3 (NSF), the reader must hold the hook, the gap, the central idea, the aims or thrusts, and the payoff. Fix anything missing or buried before touching later sections.

### 9.3 Proposal-specific weak moves

- Vague importance: "this is an important/timely problem", "X has many applications". Replace with the specific gap and its cost.
- Method-as-aim: an aim naming a technique instead of a question or outcome. Rewrite as an outcome question.
- Dominoed aims: Aim 2/3 collapse if Aim 1 fails. Phrase aims as parallel and independently valuable. State a fallback where one depends on another.
- Ambition without feasibility: every bold claim needs preliminary data, a prior result, a classical theorem, or a collaborator. Attach the evidence beside the claim.
- Boilerplate Broader Impacts or training plan: make it concrete, enumerated, and tied to the research.
- Hedged central hypothesis: the Aims-page hypothesis is a falsifiable commitment. Calibrated hedging belongs in the Approach's interpretation.

### 9.4 Preserve and deploy

These read as strength in proposals; keep or add them rather than editing them out.

- Vision and ambition framing: a bold long-term goal up front, with this proposal as one principled step toward it.
- Run-in lead-ins for scannability: bold or italic Goal:, Motivation:, Innovation:, Thrust/Aim N (one-line mission).
- A concrete running example or protagonist to make an abstract method vivid and consistent across aims.
- Sharp challenge or aim statements posed as questions.
- Anchoring novel work in deep, named classical results.
- Foreground the team's standing as feasibility evidence: prior funded work, preliminary results, publications, collaborators, and demonstration partners belong early. Use only the PI's own real, supplied record. Never invent funding, results, partners, or letters.

### 9.5 Claim-to-feasibility

For every aim and promised outcome, check whether the ambition is matched by a credible means: preliminary data, a prior method, a classical foundation, a collaborator, or staged de-risking. If yes, keep the ambitious verb. If no, attach the missing evidence or scale the claim to what the plan supports. Flag a missing support for the author.

## 10. Delivery

Return the cleaned text. Provide a short change report only when the user asks for it. When asked, report patterns removed, claims softened or given evidence pointers, voice and venue notes, and confirm that no number, equation, or citation was altered.

Reference sources for current binding requirements: NSF PAPPG and CAREER program pages; NIH Write Your Application guide.
