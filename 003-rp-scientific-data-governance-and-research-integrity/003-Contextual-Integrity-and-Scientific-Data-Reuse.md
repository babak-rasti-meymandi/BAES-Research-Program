# 003 — Source Analysis: Contextual Integrity and Scientific Data Reuse

**Project:** R-003 — Scientific Data Governance and Research Integrity  
**Record type:** Source analysis with conceptual and methodological assessment  
**Status:** Preliminary; original-source verification and literature review pending  
**Prepared:** 2026-12-03  
**Primary source supplied for analysis:** A LinkedIn post titled “Stolen Data, Bad Science” and its visible comment thread, supplied as text in the research conversation. The canonical URL and exact publication date were not supplied. The post displays a relative age of “7mo”; this does not establish an exact date.  
**Source scope:** The post and comments reproduced in the supplied excerpt. Comments are treated as selected discussion material, not as a representative sample or independent corroboration.

## 1. Purpose and source boundary

This record examines the argument that unauthorized or poorly governed reuse of scientific data can compromise not only ethical legitimacy but also scientific validity when the reuse separates data from the experimental context, methodological knowledge, and people needed to interpret it responsibly.

The central issue is the relationship between a dataset and the conditions under which it was generated. The source argues that scientific data cannot always be interpreted as a self-sufficient object: sample preparation, metadata, validation, discarded runs, negative results, collaborator input, and the knowledge of primary experimenters may be essential to understanding what the data supports.

The record separates four questions that must not be conflated:

1. **Permission:** Was the data reuse authorized under the applicable consent, legal, contractual, institutional, and ethical conditions?
2. **Contextual sufficiency:** Does the receiving party possess enough reliable information to interpret the data for the proposed purpose?
3. **Methodological validity:** Is the analysis method appropriate, reproducible, and sufficiently controlled for the claims being made?
4. **Epistemic and institutional accountability:** Can the provenance, decisions, assumptions, limitations, and responsibility for the resulting claims be reconstructed and challenged?

An answer to one question does not automatically answer the others. Unauthorized use may be ethically or legally impermissible even if an analysis happens to be technically sound. Conversely, authorized access does not guarantee that a resulting scientific conclusion is valid.

## 2. Source-reported thesis

The author advances the following connected propositions:

- Data governance has not kept pace with the ability to repurpose scientific data.
- Operators of core facilities and national laboratories may act as stewards of data generated for external investigators; stewardship should not be confused with unrestricted authority to reuse it for personal or institutional gain.
- Reuse without the knowledge or consent of the people who generated the data can sever access to the contextual knowledge required for sound interpretation.
- Scientific data is only one part of a larger evidentiary picture, which may also include sample preparation, metadata, validation, negative results, collaborator input, and specialist knowledge.
- When context is missing, later analysts may be pressured to fill gaps through assumptions or invention.
- The author argues that such pressure can produce a gradual progression from ethically compromised reuse toward falsification and scientific error.

These are the author's claims and proposed causal account. The supplied post does not provide case files, a dataset, a systematic empirical study, or quantified evidence establishing how frequently this sequence occurs.

## 3. Main analytical contribution: data is not self-interpreting

The strongest research contribution is the distinction between possessing a data artifact and possessing the contextual basis required to interpret it.

Depending on the field and intended claim, relevant context may include:

- sample identity, provenance, preparation, handling, and storage;
- experimental protocol, instrument configuration, calibration, and operating conditions;
- metadata definitions, units, transformations, and processing history;
- inclusion and exclusion criteria;
- failed, discarded, anomalous, negative, or inconclusive runs;
- validation procedures, controls, and known limitations;
- researcher decisions, deviations, and unresolved questions;
- specialist knowledge that was not fully captured in formal records;
- collaborator contributions and the roles of those responsible for generating or validating the data.

The absence of one item does not automatically invalidate every possible reuse. Its significance depends on the question being asked, the type of data, the methodological requirements, and whether the missing context can be recovered or independently validated.

**Candidate research question RQ-14:** What contextual and provenance information is necessary and sufficient for a specified class of secondary scientific data use, and how should uncertainty be represented when some of that information is unavailable?

## 4. Ethical authorization and scientific validity are separate dimensions

The source links unauthorized reuse to scientific weakness. The relationship is plausible in some circumstances, but it requires careful separation.

A secondary analysis may be:

- authorized and scientifically valid;
- authorized but scientifically invalid or under-supported;
- unauthorized but technically reproducible or analytically correct;
- both unauthorized and scientifically unreliable.

The third category is especially important: technical correctness does not cure an authorization or ethical failure. Equally, a breach of permission does not by itself prove that the numerical analysis is false. Governance should not infer one failure solely from evidence of the other.

A useful evaluation therefore records permission and scientific validity as separate assessments, each with its own evidence, decision authority, and review path.

**Candidate research question RQ-15:** How can governance and audit processes independently assess the authorization status of a data reuse and the methodological validity of claims derived from that reuse?

## 5. Context loss, tacit knowledge, and reconstruction risk

The author argues that primary experimenters often hold knowledge that is not fully represented in the dataset or formal metadata. This may include why a run was excluded, how a sample behaved, which instrument condition changed, what anomalies were observed, or which assumptions were considered unsafe.

This raises an important distinction:

- **Recorded context:** protocols, metadata, laboratory notebooks, instrument logs, validation reports, analysis scripts, and documented decisions.
- **Unrecorded or tacit context:** practical expertise, observations, informal explanations, and judgment that may not have been captured in durable records.
- **Reconstructed context:** later explanations inferred from incomplete evidence.

These categories must not be treated as equivalent. A later analyst may be able to recover missing context from independent records, repeat experiments, consult other collaborators, or perform validation. If not, the uncertainty should remain explicit rather than being silently replaced by conjecture.

The source's warning that missing pieces may be “invented” identifies a possible failure mode: an analyst facing pressure to produce a coherent account may convert assumptions into apparent facts. The record should distinguish a documented fact, a supported inference, a working hypothesis, and an unresolved gap.

**Candidate research question RQ-16:** What controls prevent reconstructed or assumed experimental context from being represented as source-established fact in secondary analyses?

## 6. The proposed progression from data misuse to scientific misconduct

The author presents a possible sequence:

1. Data is reused outside the knowledge or permission of the original investigators.
2. The reuse separates the analyst from people who hold essential contextual knowledge.
3. The analysis encounters gaps, anomalies, or inconsistencies.
4. Pressure to complete the scientific narrative increases.
5. Unsupported assumptions are used to fill the gaps.
6. Those assumptions may be presented as established facts.
7. Scientific error or falsification may result.

This is a useful risk hypothesis, not a demonstrated universal causal law. Several transitions require evidence. For example, missing context can lead to a properly qualified limitation, a request for collaboration, a new experiment, or a decision not to make a claim. It does not inevitably lead to fabrication.

The relevant control objective is therefore not merely to prevent unauthorized reuse. It is also to make uncertainty, missing context, deviations, and unresolved validation visible, and to prevent incentives from rewarding unsupported completion.

**Candidate research question RQ-17:** Under what organizational and methodological conditions does contextual incompleteness create pressure to convert assumptions into asserted findings, and which controls interrupt that progression?

## 7. Comment-thread analysis

The supplied comments introduce several useful extensions and counterpoints. They are not treated as independently verified findings.

### 7.1 Ontology and schema as conditions of interpretation

One commenter argues that the contested layer is not only the data but the ontology or schema that determines which objects exist, how they relate, and which questions can be asked. The commenter describes sample preparation, metadata, validation, and excluded runs as part of the rules that make data meaningful, and proposes “ontological consent.”

**Analytical value:** This highlights that data interpretation depends on conceptual and methodological choices, not just on file access. Data schemas, labels, categories, measurement definitions, and inclusion rules can shape what an analyst is able to see and claim.

**Qualification:** The claim that context is itself “the data,” or that no pattern-reading can occur without the original experimenters, is stronger than the supplied evidence establishes. Some contextual requirements can be documented, independently reviewed, or reconstructed without the original investigators. The term “ontological consent” is a proposal in the comment, not an established governance concept in this record.

**Candidate research question RQ-18:** How do schema, ontology, measurement definitions, and methodological assumptions constrain the valid interpretation and reuse of scientific datasets, and when is consultation with the original investigators necessary?

### 7.2 Governance versus over-governance

Another commenter warns that governance can become over-governance, potentially encouraging compliance theatre, groupthink, and restrictions on healthy scientific criticism.

**Analytical value:** Controls must preserve the ability to challenge assumptions, report anomalies, reproduce work, and conduct legitimate independent research. A governance process that merely enforces institutional conformity can undermine the epistemic functions it is intended to protect.

**Qualification:** The comment does not define a measurable threshold between proportionate safeguards and over-governance. This requires operational criteria and evidence.

**Candidate research question RQ-19:** How can scientific data governance preserve independent criticism, reproducibility, and legitimate secondary research while enforcing authorization and contextual-integrity requirements?

### 7.3 Commercial and institutional incentives

A commenter questions whether governance will emerge through legislation or instead through the economic value of specialized datasets, while noting that vague consent language and prolonged investigations may weaken practical accountability.

**Analytical value:** Formal rules, economic incentives, institutional policies, and enforcement capacity may evolve at different rates. Governance cannot assume that a future regulatory framework will automatically resolve current incentive problems.

**Qualification:** Predictions about future regulation and enforcement are opinions in the thread, not verified forecasts.

### 7.4 Access restrictions and knowledge concentration

A later comment raises the opposing risk: knowledge can be harmed both by entrenched gatekeeping and by opening access before safeguards are ready.

**Analytical value:** Data governance must balance legitimate access and independent scrutiny against privacy, consent, security, and misuse risks. The objective is not maximal restriction or unrestricted access, but justified, purpose-specific, reviewable access.

### 7.5 Data misuse and reproducibility

A commenter reports hearing of laboratory clinical data authorized for one project being reused for another, with possible consequences for procedural justice, data management, hypotheses, and reproducibility.

**Qualification:** This is an anecdotal report in the supplied thread. It is not a verified case study and should not be cited as evidence that a specific laboratory or institution acted improperly.

## 8. Preliminary research model: contextual integrity of scientific evidence

For future investigation, the following dimensions can be tested independently:

| Dimension | Core question | Example evidence |
|---|---|---|
| Provenance | Where did the data originate and through which transformations did it pass? | Source identifiers, custody records, transformation logs |
| Authorization | Was this specific reuse permitted for this purpose? | Consent terms, agreements, approvals, scope and expiry |
| Methodological context | What conditions and procedures produced the data? | Protocols, instrument logs, sample preparation records |
| Analytical lineage | How were raw measurements transformed into reported results? | Code, parameters, exclusions, analysis notebooks |
| Negative and anomalous evidence | What failed, was excluded, or did not support the hypothesis? | Failed runs, exclusion logs, negative results, deviations |
| Human expertise and collaboration | Which judgments or contributions are necessary to interpret the evidence? | Investigator notes, review records, collaborator input |
| Claim support | Which evidence supports each conclusion, and what remains uncertain? | Claim-evidence mapping, validation, limitations |
| Reviewability | Can an independent reviewer reconstruct the process and challenge assumptions? | Audit trail, retained artifacts, review and correction records |

This is a proposed analytical checklist for research, not a validated standard or a complete scientific data model.

## 9. Preliminary relationship to BAES

Potential connections are recorded as research questions only:

| Research issue | BAES concept to examine | Question for later testing |
|---|---|---|
| Data reuse without clear permission | Intent, authority boundaries, authorization | Is the intended purpose and authority explicit before reuse? |
| Dataset separated from provenance and experimental context | Evidence, traceability, uncertainty | Can claims be traced to the data and context that support them? |
| Missing context replaced by assumptions | Evidence sufficiency, uncertainty propagation | Are assumptions and unknowns visibly distinguished from established evidence? |
| Original investigators' contributions omitted | Attribution and responsibility | Can roles, contributions, and relevant knowledge be represented without assuming that data possession transfers authority? |
| Pressure to complete unsupported conclusions | Human oversight, escalation, stop conditions | Can the process stop or escalate when evidence is insufficient? |
| Independent challenge and reproducibility | Review, human override, accountability | Can a reviewer challenge the evidence chain and prevent unsupported consequences? |

The strongest potential connection is not a claim that BAES already governs scientific datasets. It is the general engineering question of whether a consequential claim or action can proceed when its evidence chain contains unresolved contextual gaps.

Any further mapping must be tested against existing BAES documentation and concrete cases. No BAES Foundation change, Foundation Model change, or standard amendment is proposed or authorized by this record.

## 10. Findings and limitations

### Supported by the supplied source
1. The author argues that scientific data reuse without consultation or permission can separate analysts from contextual knowledge held by primary experimenters.
2. The author identifies sample preparation, metadata, validation, negative results, collaborator input, and expert knowledge as potentially relevant context.
3. The author proposes a risk pathway from unauthorized reuse and context loss to unsupported gap-filling and possible scientific misconduct.
4. The comments introduce ontology/schema, tacit knowledge, over-governance, incentive structures, access balance, and reproducibility as related issues.

### Analytical conclusions retained for testing
1. Permission to reuse data and scientific validity of the resulting analysis are separate dimensions.
2. Data provenance and contextual completeness should be assessed relative to the proposed claim and use, not by a single universal completeness threshold.
3. Missing context should remain visible as uncertainty unless recovered or independently validated.
4. Governance should protect both against unauthorized reuse and against arbitrary restrictions that suppress legitimate independent inquiry.

### Not established
1. That unauthorized reuse generally or inevitably leads to falsification.
2. That all scientific datasets require direct involvement of their original experimenters for every secondary analysis.
3. That missing context always makes a dataset scientifically unusable.
4. That the commenter’s proposed “ontological consent” is a recognized or validated governance mechanism.
5. That the anecdotes in the thread establish misconduct by any identifiable institution.
6. That stronger governance necessarily improves scientific integrity without trade-offs.

## 11. Preliminary disposition

**Disposition:** Retain as a substantive third source-analysis record in R-003.

This source materially deepens the project's research focus. The first two records emphasized stewardship, admission authority, consent, and verifiable governance. This third record adds the epistemic dimension: whether a dataset retains enough of the context and methodological lineage required to support claims made through secondary use.

The key research distinction to preserve is:

**Permission to use data ≠ sufficiency of context ≠ validity of the resulting claim.**

A robust process must be able to say not only “this use is permitted,” but also “the available evidence supports this particular claim to this degree, with these limitations.” Where it cannot, the appropriate outcome may be qualification, further investigation, consultation, validation, escalation, or stopping the claim—not filling gaps with unsupported assumptions.

This is a research framing, not an adopted BAES requirement or validated model.

## 12. Verification and next actions

1. Capture the canonical URL and exact publication date of the LinkedIn post.
2. Obtain the full post and any linked source material, including the image or attachments if they contain substantive evidence.
3. Identify primary research and standards on scientific data provenance, metadata quality, research data management, reproducibility, laboratory notebooks, and secondary data use.
4. Examine literature on tacit knowledge and the role of expert judgment in experimental science.
5. Search for documented case studies distinguishing unauthorized data reuse, honest error, questionable research practices, and deliberate fabrication or falsification.
6. Identify applicable rules for consent, data sharing, institutional stewardship, and secondary use in relevant research contexts and jurisdictions.
7. Test the proposed contextual-integrity dimensions against a concrete scientific-data reuse case before treating them as a model.
8. Compare the candidate BAES connections with existing materials; do not presume that a research question implies a Foundation gap.
9. Preserve counterarguments about over-governance, independent research, and legitimate access.
