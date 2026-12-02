# 002 — Source Analysis: Pre-ingestion Data Governance and the Meaning of AI Disarmament

**Project:** R-003 — Scientific Data Governance and Research Integrity  
**Record type:** Source analysis with primary-source comparison  
**Status:** Preliminary analysis; conceptual and technical verification pending  
**Prepared:** 2026-12-03  
**Primary source supplied for analysis:** A LinkedIn post and its visible comment thread, attributed in the supplied material to a bioscientist and ethicist. The exact URL of this specific post was not supplied. The post displays a relative age of “6mo” and is marked “Edited”; an exact publication or edit date is not established.  
**Related primary source independently located:** Holy See, *Magnifica Humanitas*, 15 May 2026, https://press.vatican.va/content/leo-xiv/en/encyclicals/documents/20260515-magnifica-humanitas.html

## 1. Purpose and source boundary

This record examines an argument that AI should be “disarmed” by preventing ethically or legally impermissible information from entering AI systems, rather than relying primarily on downstream alignment or moderation. It also records substantive counterarguments and related governance distinctions appearing in the supplied comment thread.

Two source layers must remain distinct:

1. **The LinkedIn post and comments:** supplied as text in the research conversation. The specific post URL, full platform context, and exact publication date were not supplied. The comments are treated as a supplied excerpt, not as a representative sample of public opinion.
2. **The encyclical:** the official Holy See text was located independently. The encyclical is dated 15 May 2026. Its paragraph 110 uses “disarm” in a broader sense: freeing AI from militarized, economic, and cognitive competition; rejecting the assumption that technical power confers a right to govern; and resisting monopolistic control. It does not define disarmament simply as removing sensitive information from training datasets.

The LinkedIn post therefore presents an interpretation of the encyclical, not a verbatim statement of its complete meaning.

## 2. Source-reported thesis

The post advances the following propositions:

- AI's consequential power is framed primarily as information or data.
- “Disarmament” is interpreted as preventing dangerous or intimate human information from entering AI systems.
- The author contrasts upstream exclusion of data with downstream alignment, describing the latter as allowing sensitive information into training and then asking the model not to use it.
- The post argues that intimate information concerning health, beliefs, relationships, identity, and personal history should be treated as belonging to the people concerned.
- It makes a normative claim that consent to assimilation of such information has not been meaningfully obtained.

These are the author's claims and normative positions. The post does not provide technical evidence establishing that all relevant data can be identified and removed before ingestion, that downstream controls are ineffective in every context, or that all personal data use lacks valid consent or another lawful basis.

## 3. Comparison with the encyclical

The official text supports part of the post's framing but not its narrow technical definition.

Paragraph 110 describes disarmament as:
- ending the mentality of armed competition, including economic and cognitive competition;
- questioning the race for more powerful algorithms and larger datasets for geopolitical or commercial dominance;
- rejecting the assumption that technical power automatically grants governing authority;
- resisting monopolistic control and opening AI to debate and plural human cultures.

Paragraphs 102–106 further discuss privacy violations, automated decision-making, accountability, transparency, independent oversight, informed users, legal frameworks, and the need for responsibility throughout the AI lifecycle.

**Interpretation:** The encyclical's concept is systemic and institutional, not merely a dataset-filtering prescription. Pre-ingestion data governance can be one implementation layer consistent with parts of its concern, but it is not equivalent to the full meaning of “disarmament” in the text.

**Boundary:** This comparison is based on the official encyclical text. It does not establish the author's intent beyond the supplied post.

## 4. Analytical assessment

### 4.1 Upstream admissibility is a distinct governance control

The post correctly draws attention to a governance boundary that can be crossed before a model is deployed: the decision to collect, acquire, retain, label, transform, or use data for training or other AI purposes.

A robust lifecycle model should distinguish at least:
- collection and acquisition;
- provenance and source verification;
- rights, consent, and other applicable authority;
- purpose specification and compatibility;
- sensitivity and risk classification;
- admission into training, retrieval, evaluation, or operational datasets;
- retention, access, and onward transfer;
- downstream use, output handling, and consequential action;
- correction, restriction, deletion, and other available remedies.

A decision that data is technically available does not itself establish permission or ethical admissibility. Conversely, a decision to exclude data should be grounded in defined criteria, competent authority, and reviewable evidence.

**Candidate research question RQ-07:** What evidence and authority are required to establish that a dataset or data element is admissible for a specified AI purpose at the point of ingestion?

### 4.2 “Data removal” is not a complete technical control model

The post's phrase “remove access to dangerous information” compresses several technically different situations:
- data excluded before training;
- data removed from a source or ingestion pipeline;
- data access restricted at retrieval time;
- data deleted from operational stores;
- data removed or unlearned after model training;
- model behavior mitigated without removing the underlying training influence.

These actions are not interchangeable. In particular, preventing future ingestion is different from remedying data already incorporated into a trained model or copied across derived datasets and backups. The post does not specify which of these mechanisms it means.

Nor is risk necessarily localized in individually identifiable records. Capabilities and sensitive inferences may emerge from combinations, correlations, and learned statistical structure. This is a technical hypothesis requiring task-specific evidence, not a reason to disregard data rights or consent.

**Candidate research question RQ-08:** How should governance distinguish pre-ingestion exclusion, access restriction, deletion, post-training remediation, and behavioral mitigation, and what evidence demonstrates that each control achieved its intended effect?

### 4.3 Alignment and data governance are not mutually exclusive alternatives

The post presents upstream data exclusion and downstream alignment as opposing strategies. That is a rhetorically clear contrast, but analytically incomplete.

They address different control surfaces:
- **Data governance** determines whether data may be collected, processed, retained, or used for a specified purpose.
- **Model training and alignment controls** seek to shape model behavior and reduce certain classes of unwanted output or action.
- **Runtime controls** constrain access, tool use, and execution in a deployed environment.
- **Monitoring, audit, and remedy** assess whether controls remain effective and what happens when they fail.

A system may require all of these. Data exclusion cannot guarantee safe behavior from permitted data; alignment cannot retroactively create missing rights or authority for data acquisition. Neither should be treated as a substitute for the other.

**Candidate research question RQ-09:** Which risks must be controlled at the data-admission boundary, which require model-level or runtime controls, and how should responsibility be allocated across these layers?

### 4.4 The definition of “dangerous data” requires governance

A central unresolved question in the post is who determines which information is dangerous and under what authority.

A workable decision process would need to specify:
- the protected interest or harm being addressed;
- the relevant data subject, rights-holder, steward, or other authority;
- the intended AI purpose and affected population;
- the applicable legal and contractual rules;
- criteria for inclusion, exclusion, limitation, and exception;
- evidence supporting the decision;
- notice, challenge, appeal, and independent review;
- how conflicts among privacy, research, public interest, safety, and other legitimate interests are handled.

A broad power to remove information can itself be abused. Data governance must therefore constrain both unauthorized ingestion and arbitrary exclusion or censorship. The comments asking “who decides?” and whether standards differ across societies raise a real governance question, although the thread does not supply a decision framework.

**Candidate research question RQ-10:** What legitimate authority, transparent criteria, and review mechanisms should govern decisions to classify information as inadmissible for AI use?

### 4.5 Consent is important but not a complete authorization analysis

The post asserts that “none of us consented” to intimate information being assimilated into machines. The comment thread raises the counterpoint that users may have accepted terms of service.

Neither statement, by itself, resolves the legal or ethical question. The existence of a click-through agreement does not establish that consent was informed, specific, freely given, sufficiently granular, or applicable to every subsequent use. Equally, the absence of a separately remembered affirmative act does not establish that no lawful basis or valid authorization exists in every jurisdiction and context.

The analysis must distinguish:
- consent from other legal bases for processing;
- consent to provide a service from consent to model training;
- the data subject from the person or entity controlling a dataset;
- personal data from non-personal, anonymized, inferred, or derived information;
- original collection purpose from secondary AI use;
- formal acceptance from meaningful understanding and choice.

No legal conclusion is made in this record.

**Candidate research question RQ-11:** How should an AI data-admission process evidence the specific authority for a proposed use, including the scope, purpose, affected parties, limitations, and withdrawal or objection mechanisms where applicable?

### 4.6 Data concentration becomes consequential through capability and institutional use

Several commenters extend the discussion beyond possession of data to the power produced by aggregation, analysis, inference, and deployment. This is an important refinement: information concentration can create asymmetric capacity to classify, predict, influence, or decide.

The research object should therefore not stop at data ownership or access. It should examine the chain from information to capability and from capability to institutional consequence.

**Candidate research question RQ-12:** What governance controls are required when aggregated or inferred information gives an actor the practical capacity to shape individual or institutional outcomes, even where no single source item appears independently sensitive?

### 4.7 Governance must remain verifiable after the admission decision

A later comment asks whether an independent party can verify what entered a system, under whose authority, which restrictions applied at the time, and whether those restrictions were in force. This is a particularly useful operational question.

A policy declaration is not evidence that a control was applied. A verifiable admission record may need to preserve:
- dataset and source identity;
- provenance and transformation history;
- declared purpose and permitted use;
- applicable authority and its scope;
- admission decision and decision-maker;
- policy and control versions effective at the time;
- exceptions, restrictions, and expiry conditions;
- subsequent transfers, transformations, and access events;
- evidence of review, challenge, correction, or removal.

The record should also make uncertainty visible. A missing admission record must not automatically be described as proof of unauthorized ingestion; it establishes an evidence gap whose cause and significance require investigation.

**Candidate research question RQ-13:** What minimum evidence enables an independent reviewer to reconstruct and verify a data-admission decision and the restrictions that applied at the relevant time?

## 5. Comment-thread observations

The supplied comments contain several distinct positions. They should not be treated as a representative survey or as independently verified factual claims.

| Comment-thread position | Analytical contribution | Limitation |
|---|---|---|
| Governance should extend from data to recommendations, decisions, obligations, and capital movement | Introduces consequence stewardship and the distinction between data admissibility and execution admissibility | A conceptual proposal, not an operationally validated model |
| The power comes from aggregation, analysis, and deployment, not possession alone | Shifts attention from data holdings to information asymmetry and capability | Requires concrete definitions and empirical cases |
| “Who decides” what information is dangerous, and whether the answer differs by society? | Identifies legitimacy, pluralism, and censorship risks in exclusion decisions | Does not specify an institutional solution |
| Terms of service may contain user acceptance | Raises the gap between formal assent and meaningful consent | The legal effect depends on actual terms, context, jurisdiction, and use |
| A system may retain capability despite removing a source or contributor | Challenges simplistic assumptions that risk is always attributable to removable records | The specific study reference in the comment is not identified sufficiently to verify |
| Institutional incentives may punish reporters and suppress learning | Connects data governance to organizational accountability and protected reporting | The excerpt gives no independently verifiable case record |
| Verify what data entered, under whose authority, and which controls applied | Converts policy claims into an auditability and evidence question | Requires a defined technical and organizational evidence model |

The exchange also includes broad religious, political, and existential claims. These are not adopted as findings in this research record because they do not provide sufficiently bounded evidence for the questions under examination.

## 6. Preliminary relationship to BAES

This source introduces several possible research connections. They remain candidate mappings only.

| Research issue | BAES concept to examine | Question for later testing |
|---|---|---|
| Data admission without demonstrated authority | Intent, authority boundaries, authorization | Can the intended use and competent authority be established before ingestion? |
| Permission changes after ingestion | Delegation scope, duration, revocation, renewal | How are changed or expired permissions propagated to dependent datasets and uses? |
| Data provenance and transformation | Evidence, traceability | Can a reviewer reconstruct the origin and transformations of the data? |
| Policy declaration versus actual enforcement | Evidence and verification | What proves that the relevant restriction was active and applied? |
| Data admissibility versus execution admissibility | Separation of authorization layers | Can data be permitted for analysis while outputs or actions remain prohibited? |
| Automated decisions with institutional consequences | Human Override and authority boundaries | Who retains authority to challenge, stop, or reverse consequential use? |
| Exclusion decisions and censorship risk | Accountability and review | Can an exclusion decision itself be challenged and independently reviewed? |

The comment distinguishing data admissibility from execution admissibility is conceptually relevant to BAES, but it is not evidence that a complete or validated architecture exists. BAES should not absorb terminology or requirements merely because they sound compatible. Any mapping requires comparison against existing material and a demonstrated use case.

No BAES Foundation change, Foundation Model change, or standard amendment is proposed or authorized by this record.

## 7. Findings and unresolved issues

### Supported by the supplied material and primary-source comparison
1. The LinkedIn post advocates upstream exclusion of ethically or legally impermissible data as a central form of AI disarmament.
2. The official encyclical uses “disarm” more broadly than dataset exclusion, addressing competition, dominance, monopolistic control, and the assumption that technical power grants governing authority.
3. The comment thread surfaces distinct issues concerning consent, decision authority, data aggregation, consequence governance, and independent verification.
4. Data admissibility and execution admissibility are analytically distinguishable control questions.

### Not established
1. That data is AI's only “weapon” or pathway to harm.
2. That alignment is ineffective in all circumstances.
3. That every sensitive data use lacks valid consent or another lawful basis.
4. That all dangerous information can be identified and removed before ingestion.
5. That removing individual records necessarily removes capabilities learned from aggregate data.
6. That the comment thread reflects broader expert or public consensus.
7. That the proposed distinctions constitute a complete or validated governance framework.

### Priority unresolved questions
- How should “dangerous” or inadmissible data be defined without creating arbitrary censorship?
- What authority is required to approve, deny, or condition a proposed AI use?
- How can consent, legal basis, purpose limitation, and public-interest research be represented without conflation?
- What technical evidence can establish that an exclusion, restriction, or deletion control actually worked?
- How should downstream datasets, models, embeddings, derived inferences, and backups be handled after a permission change?
- How should responsibility be assigned across data providers, stewards, model developers, deployers, and institutional decision-makers?

## 8. Preliminary disposition

**Disposition:** Retain as a substantive second source-analysis record in R-003. It strengthens the research case for examining the data-admission boundary and adds a distinct auditability question: whether the authority and restrictions governing ingestion can later be independently verified.

The most promising next research line is not simply “remove sensitive data.” It is a verifiable, purpose-specific admission process that records the data, the proposed use, the authority, the restrictions, the decision, and the evidence that those restrictions were applied. That process must also include review and challenge of exclusion decisions.

The broader governance chain should remain visible:

**Data provenance → admissibility for a specified purpose → model/data processing → output admissibility → execution admissibility → institutional consequence → review and remedy.**

This is a research framing, not an adopted BAES architecture or requirement.

## 9. Verification and next actions

1. Capture the canonical URL and exact publication date of the LinkedIn post itself.
2. Capture the linked earlier post and determine whether it adds material context or qualifications.
3. Preserve the official encyclical as the primary reference for what “disarm” means in the source document.
4. Identify and verify the “MIT attribution-decay study” mentioned in a comment before using it as evidence.
5. Review applicable primary legal sources on consent, lawful bases, purpose limitation, sensitive data, research use, and deletion across relevant jurisdictions.
6. Identify technical literature on dataset filtering, data lineage, machine unlearning, memorization, inference, and post-training remediation.
7. Compare any proposed admission and verification model with existing BAES material before considering a bounded engineering experiment.
8. Preserve counterarguments and unresolved questions; do not turn the author's normative position into a settled research conclusion.
