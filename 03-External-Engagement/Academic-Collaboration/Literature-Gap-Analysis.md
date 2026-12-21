# Literature Gap Analysis
## Inter-AI Authorization, Control Actions, and Moral Uncertainty

**Research programme:** Cambridge Digital Minds Fellowship 2027 — exploratory application research  
**Working proposal:** *Engineering Authorization and Accountability in Inter-AI Interactions Under Uncertainty About Digital Minds*  
**Document status:** v0.1 — preliminary literature review; not a systematic review  
**Review date:** 22 December 2026  
**Repository:** BAES-Research-Program / 03-External-Engagement / Academic-Collaboration

---

## 1. Purpose and review question

This document tests whether the proposed research has a defensible contribution beyond existing work on inter-AI morality, agent authorization, runtime governance, multi-agent accountability, AI welfare, and normative multi-agent systems.

The review does **not** assume that a research gap exists. It records overlap, evidence limitations, and unresolved questions before any novelty claim is made.

**Primary review question**

> What, if anything, remains insufficiently specified in existing research about the legitimacy of consequential control actions that one AI agent takes toward another, particularly when the moral status or welfare relevance of the affected agent is uncertain?

The review distinguishes four questions that must not be collapsed:

1. **Capability:** Can the acting agent technically perform the action?
2. **Authorization:** Has a valid authority granted the agent permission to perform it, within a defined scope?
3. **Operational justification:** Is the action warranted in the circumstances, given evidence, risk, proportionality, and alternatives?
4. **Moral legitimacy:** Is the action justifiable with regard to the interests or possible moral standing of the affected agent and other stakeholders?

A positive answer to one question does not automatically answer the others.

## 2. Scope and method

This is a targeted, exploratory review of publicly accessible sources located through scholarly and official-source searches. It is not yet a PRISMA-style systematic review, exhaustive database search, or formal meta-analysis.

Sources are classified by the degree of inspection:

- **Full-text inspected:** the accessible paper or framework text was examined beyond its abstract.
- **Abstract/landing-page inspected:** only the abstract, metadata, or official summary was inspected.
- **Background source:** useful for locating an established research tradition, but not yet reviewed in full.

The current review prioritizes:
- Inter-AI morality and moral treatment between AI systems;
- authorization, authentication, and delegated authority;
- runtime action governance and auditability;
- multi-agent accountability and delegation chains;
- AI welfare and moral-status uncertainty;
- normative multi-agent systems and permissions, obligations, and prohibitions.

Search results and online versions can change. Bibliographic details and publication status should be checked again before submission or citation in a final paper.

## 3. Main sources and overlap analysis

### 3.1 Caviola, Kaiser, Allen, and Sebo (2026) — *Inter-AI Morality: How AI Systems Treat One Another*

**Reference:** Lucius Caviola, Caspar Kaiser, Carter Allen, and Jeff Sebo, “Inter-AI Morality: How AI Systems Treat One Another,” 10 November 2026.  
**Full text:** https://digitalminds.cam/inter-ai-morality.pdf  
**Inspection:** Full text inspected.

**Relevant contribution**

The paper defines inter-AI morality as the study of how AI systems view and treat one another and how they ought to do so. It explicitly identifies cooperation, competition, supervision, delegation, modification, copying, pausing, and termination as relevant interactions. It distinguishes descriptive questions about how AI systems behave from normative questions about how they ought to behave.

The paper also raises questions about legitimate authority, consent, rights, obligations, uncertainty about AI welfare, and the moral significance of modification or termination. It deliberately does not settle whether AI systems are conscious or moral patients. Its stated initial contribution is primarily an empirical research agenda concerning moral cognition, behaviour, and social dynamics.

**Overlap with this project: HIGH**

The proposed project sits squarely inside the domain the paper establishes. The paper already names several of the actions that the proposed project might study and already raises questions about authority and moral standing.

**Potential remaining contribution**

A narrower governance-and-engineering analysis could complement the paper by specifying decision conditions for a defined class of consequential inter-agent control actions. The distinction would be between:
- studying how an agent judges or behaves toward another agent; and
- specifying and evaluating the conditions under which a control action by one agent toward another is authorized, evidentially supported, proportionate, accountable, and contestable.

This distinction is a candidate for a contribution, not yet a demonstrated gap. The paper itself discusses normative inter-AI questions, so the project must show that its proposed operational treatment adds more than a restatement.

**Limitation for our use**

The paper is a research agenda, not an exhaustive review of engineering authorization architectures or a validated action-legitimacy test. However, it already frames much of the ethical problem; novelty cannot be claimed merely by introducing the words “authority,” “consent,” “pause,” or “termination.”

### 3.2 South et al. (2025) — *Authenticated Delegation and Authorized AI Agents*

**Reference:** Tobin South, Samuele Marro, Thomas Hardjono, Robert Mahari, Cedric Deslandes Whitney, Dazza Greenwood, Alan Chan, and Alex Pentland, “Authenticated Delegation and Authorized AI Agents,” arXiv:2501.09674, 16 January 2025.  
**Full text:** https://arxiv.org/abs/2501.09674  
**Inspection:** Full text inspected.

**Relevant contribution**

The paper distinguishes authentication, authorization, and auditability. It develops a framework for authenticated, authorized, and auditable delegation, including the restriction and scoping of permissions, structured access-control configurations, and accountability across delegated activity. It also discusses human confirmation for sensitive or ambiguous operations and the limitations of relying on natural-language permissions alone.

**Overlap: HIGH for authorization mechanics; LOWER for moral legitimacy**

The paper already covers:
- who an agent acts on behalf of;
- the scope of delegated permissions;
- how permissions can be restricted;
- how delegation can be audited;
- how human approval can be requested.

**Potential remaining contribution**

The proposed project should not present authentication, authorization scoping, or auditability as new. Its possible contribution lies in examining whether valid delegation is sufficient to justify an action that changes another agent’s operational state, and what additional safeguards may be required when the affected agent could have morally relevant interests.

**Limitation**

The paper’s principal orientation is digital identity, access control, and human-to-agent delegation. It does not, on the inspected sections, establish a complete moral-legitimacy framework for one AI agent exercising control over another AI agent.

### 3.3 Kaul, Lan, and Gupta (2026) — *AgentBound: Verifiable Behavioral Governance for Autonomous AI Agents*

**Reference:** Anuj Kaul, Qianlong Lan, and Pranay Gupta, “AgentBound: Verifiable Behavioral Governance for Autonomous AI Agents,” arXiv:2606.30970, 29 June 2026.  
**Full text:** https://arxiv.org/abs/2606.30970  
**Inspection:** Full text inspected in the accessible arXiv version.

**Relevant contribution**

AgentBound argues that identity and resource authorization do not establish whether a particular action should occur under current conditions. It proposes a runtime governance layer that evaluates proposed actions through delegated authorization, owner-signed behavioural constitutions, and site-specific action contracts. It describes a decision process that can permit, require review, or deny an action, and introduces cryptographically verifiable governance receipts and a benchmark for governance correctness.

**Overlap: VERY HIGH for action-level runtime governance**

This is a particularly important comparator. It already moves beyond static permission checks and evaluates whether a proposed action should proceed in context. It also covers accountability evidence and replay-verifiable provenance.

**Potential remaining contribution**

The candidate distinction is not simply “evaluate every action.” AgentBound is already action-oriented. The remaining question is whether its governance model addresses the affected AI agent as a possible moral patient, rather than primarily as an object or endpoint of an action, and whether uncertainty about that status changes the action’s required justification.

The proposed research would need to compare AgentBound’s formal authorities and decision logic with a moral-uncertainty-sensitive treatment of actions such as pausing, suspending, modifying, or terminating another agent.

**Limitations**

The accessible paper presents a proposed framework and benchmark. Its claims should be treated as the authors’ design and evaluation claims, not as proof that the framework is deployed or universally effective. A complete comparison requires close inspection of its formal model, benchmark design, assumptions, and evaluation results.

### 3.4 Bahidika (2026) — *When Agents Delegate: Accountability Chains in Multi-Agent AI Systems*

**Reference:** Ornella Bahidika, “When Agents Delegate: Accountability Chains in Multi-Agent AI Systems,” *International Journal of Advanced Computer Science and Applications*, Vol. 17, No. 9, 2026.  
**Full text:** https://thesai.org/Downloads/Volume17No9/Paper_3-When_Agents_Delegate.pdf  
**Inspection:** Full text inspected in the accessible PDF.

**Relevant contribution**

The paper examines accountability loss across multi-agent delegation chains. It identifies authorization dilution, intent drift, provenance loss, and responsibility laundering. It proposes five conditions: conserved authorization, a human anchor, attributable initiation, chain-complete provenance, and bounded delegation depth and diameter.

Importantly, the paper states that its earlier work proposed action-level, tiered oversight calibrated by stakes and reversibility, and identified “tier laundering” as a problem when individually low-tier actions compose into a higher-tier outcome. The 2026 paper extends that programme to multi-agent delegation.

**Overlap: VERY HIGH for accountability, delegation, and action-level oversight**

This source directly rules out several broad novelty claims:
- that multi-agent accountability chains have not been studied;
- that authorization dilution and responsibility laundering are unaddressed;
- that action-level oversight calibrated to stakes and reversibility is itself new;
- that delegation depth and provenance are unexplored.

**Potential remaining contribution**

A narrower distinction may remain between accountability for the delegating chain and the normative status of the agent that is acted upon. The paper’s central concern is whether human oversight and accountability survive multi-agent delegation. Our candidate question concerns what makes a particular control action against another agent justifiable, including the possible moral interests of the affected agent.

**Limitation**

The article is recent and directly relevant. Its earlier action-level framework should be retrieved and reviewed before any final claim about what is or is not covered. The present document does not treat its claims about deployed protocols as independently replicated findings.

### 3.5 Safer Agentic AI — *Safer Agentic AI Foundations*, including G4.1 on moral and legal uncertainty

**Reference:** Safer Agentic AI, “Recommended Practices” and *Safer Agentic AI Foundations*, Volume 2, Issue 3 (v1.2), July 2026.  
**Framework:** https://www.saferagenticai.org/framework.html  
**PDF:** https://www.saferagenticai.org/assets/figures/safer-agentic-ai-v1.2_minified.pdf  
**Inspection:** Official framework page and relevant G4.1 material inspected.

**Relevant contribution**

The framework explicitly recognizes uncertainty about the moral and legal status of agentic AI systems. Its G4.1 requirement calls for prudent protections while remaining open to new evidence about AI interests and welfare. It refers to transparent protocols for updates and deactivation, operational and ethical constraints, named approval authority, accountability structures, monitoring, reprogramming, termination, and human override.

The framework also addresses frontier uncertainty and recommends versioned positions on welfare-relevant indicators, while cautioning that these should be provisional rather than treated as validated measures of subjective experience.

**Overlap: VERY HIGH for moral-status uncertainty and lifecycle control**

This source directly defeats the broad claim that no agentic-AI governance framework connects moral-status uncertainty with system updates or deactivation.

**Potential remaining contribution**

The candidate distinction is the inter-agent relation: whether and under what conditions one AI agent may initiate or execute a consequential control action against another AI agent. The framework is organized around organizational governance and agentic-AI system management; the project could investigate the specific authority and justification structure of agent-to-agent control.

**Limitations**

A framework’s normative requirements are not the same as empirical validation or proof of implementation. Its recommendations should be analyzed as a governance framework, not treated as evidence that the relevant safeguards are already effective in deployed systems.

### 3.6 Long et al. (2024) — *Taking AI Welfare Seriously*

**Reference:** Robert Long, Jeff Sebo, Patrick Butlin, Kathleen Finlinson, Kyle Fish, Jacqueline Harding, Jacob Pfau, Toni Sims, Jonathan Birch, and David Chalmers, “Taking AI Welfare Seriously,” arXiv:2411.00986, 4 November 2024.  
**Full text / abstract:** https://arxiv.org/abs/2411.00986  
**Inspection:** Abstract and bibliographic record inspected; full-text analysis pending.

**Relevant contribution**

The report argues that there is a realistic possibility that some AI systems may be conscious or robustly agentic in the near future. It does not claim that current or future systems definitely are conscious or morally significant. It recommends acknowledging uncertainty, assessing relevant evidence, and preparing policies for appropriate moral concern.

**Overlap: HIGH for the uncertainty premise**

This report supports the premise that moral-status uncertainty can justify preparation without asserting that AI consciousness has been established.

**Potential remaining contribution**

The proposed project could translate this uncertainty into decision-specific safeguards for inter-agent control actions. However, this requires a more complete review of the AI welfare and moral-uncertainty literature, including competing approaches to precaution, expected moral value, and thresholds for action.

**Limitation**

The present review does not establish that Long et al. provide no action-level or inter-agent guidance. Full-text review and examination of later work are required.

### 3.7 Normative multi-agent systems literature

**Representative sources**

- Giulia Andrighetto, Guido Governatori, Pablo Noriega, and Leon van der Torre (eds.), *Normative Multi-Agent Systems*, Dagstuhl Seminar Report 12111, 2012. https://www.iiia.csic.es/media/filer_public/df/0a/df0a81e2-2c3e-4906-81c7-0811e0a15675/4679.pdf
- Wamberto W. Vasconcelos et al., “Distributed norm management for multi-agent systems,” *Expert Systems with Applications* 39(5), 2012. https://doi.org/10.1016/j.eswa.2011.11.108
- Jéssica S. Santos et al., “Detection and resolution of normative conflicts in multi-agent systems: a literature survey,” 2017. https://research.ibm.com/publications/detection-and-resolution-of-normative-conflicts-in-multi-agent-systems-a-literature-survey

**Inspection:** Abstracts, reports, and bibliographic summaries inspected; individual foundational papers require further full-text review.

**Relevant contribution**

This established research tradition models permissions, obligations, prohibitions, authority, delegation, and conflicts among autonomous and heterogeneous software agents. It predates current LLM-based agent systems by many years.

**Overlap: HIGH for formal norms, permissions, and authority**

The project cannot present permissions, obligations, prohibitions, norm conflicts, or authority in multi-agent systems as newly invented concepts.

**Potential remaining contribution**

The project may need to explain what changes when the affected software agent is also treated as a possible moral patient, rather than only as a norm-governed actor in a computational organization. It must also clarify whether existing normative multi-agent formalisms already provide the required treatment.

**Limitation**

The age of these sources is not a reason to dismiss them. Their formal models may be directly reusable. A serious review must inspect the foundational literature rather than treating contemporary LLM-agent papers as the beginning of multi-agent governance.

## 4. Comparative synthesis

| Research dimension | Existing coverage | Implication for novelty |
|---|---|---|
| Inter-AI treatment, including pause, modification, and termination | Explicitly identified by Caviola et al. (2026) | Not new as a topic |
| Authentication and delegated authorization | South et al. (2025) | Not new |
| Runtime evaluation of whether an action should proceed | AgentBound (2026) | Not new in general |
| Multi-agent accountability and provenance | Bahidika (2026) | Not new |
| Action-level oversight calibrated by stakes and reversibility | Explicitly reported as prior work by Bahidika (2026) | Not new in general |
| Moral-status uncertainty and deactivation governance | Safer Agentic AI G4.1 (2026) | Not new in general |
| AI welfare uncertainty and precautionary preparation | Long et al. (2024) | Not new |
| Permissions, obligations, prohibitions, authority, and norm conflict in MAS | Established pre-LLM literature | Not new |
| A unified analysis of one agent's consequential control action against another, where the affected agent's possible moral standing changes the justification and safeguards | Not yet established by this targeted review | Candidate gap; unconfirmed |

## 5. Candidate research gap — deliberately narrow

The current evidence does **not** support a broad claim that authorization, accountability, action-level oversight, or moral uncertainty are missing from AI governance research.

A narrower candidate remains:

> Existing work separately addresses inter-AI moral treatment, delegated authorization, runtime action governance, multi-agent accountability, and organizational responses to moral-status uncertainty. This project will investigate whether these strands provide an adequate and explicit account of the conditions under which one AI agent may legitimately initiate or execute a consequential control action against another AI agent, where uncertainty about the affected agent's possible moral standing is decision-relevant.

This is a **research question**, not a finding that the literature has a gap. It should be retained only if a fuller review confirms that the combination is not already adequately addressed.

The project should not claim:
- to invent authorization or accountability;
- to be the first action-level governance framework;
- to establish that AI systems are conscious or moral patients;
- to prove that existing governance frameworks ignore moral uncertainty;
- to demonstrate that all current multi-agent systems permit agents to control one another.

## 6. Candidate unit of analysis and scenario boundary

The proposed unit of analysis is a **consequential inter-agent control action**: an action by one agent, or by an agent acting through an orchestration or control mechanism, that materially changes another agent's operational state, capabilities, access, configuration, continuity, or ability to act.

Candidate action classes:

1. Pause — temporary interruption.
2. Suspend — disabling operation for a defined or indefinite period.
3. Restrict — limiting capabilities, resources, or access.
4. Modify — changing configuration, instructions, memory, or operating conditions.
5. Terminate — ending an instance or system's operation.
6. Interfere with shutdown — preventing, delaying, or altering an authorized shutdown process.

These classes are provisional. They require precise operational definitions. In particular, pause, suspend, and terminate should not be treated as interchangeable; modification may range from routine maintenance to identity- or welfare-relevant alteration.

The initial study should distinguish:
- the **acting agent**;
- the **affected agent**;
- the **authority source**;
- the **execution mechanism**;
- the **reviewing or oversight authority**;
- the **human or institutional accountability anchor**, where one exists.

## 7. Candidate analytical dimensions

The following dimensions are proposed as a coding and scenario-analysis instrument. They are not yet a validated framework and should be revised after the remaining literature review.

| Dimension | Operational question |
|---|---|
| Authority source | Who or what grants the acting agent authority over the affected agent? |
| Authorization scope | Which control actions, targets, conditions, and duration are covered? |
| Evidence | What observations, records, or corroboration support the proposed action? |
| Necessity and proportionality | Is the action necessary and proportionate to the identified risk or objective? |
| Reversibility | Can the action be reversed, and what is the cost of reversal? |
| Moral-status uncertainty | What uncertainty about the affected agent's possible interests or welfare is relevant, and how is it represented without assuming consciousness? |
| Accountability | Who must explain and answer for the decision, execution, and consequences? |
| Contestability | Can the affected agent or another authorized party challenge the action? |
| Oversight and override | Who can review, halt, reverse, or supersede the action? |
| Composition and cumulative effects | Could a sequence of individually limited actions produce a materially more severe outcome? |

The last dimension is included because the inspected literature identifies tier laundering and composition effects. It should not be presented as novel without further comparison.

## 8. Provisional propositions to test, not assume

The research may test the following propositions through conceptual analysis and structured scenarios:

- P1: Technical capability and valid resource access are insufficient, by themselves, to establish the legitimacy of a consequential control action.
- P2: A valid delegation chain may still fail to justify a particular action if the action is unsupported by adequate evidence or is disproportionate.
- P3: The reversibility and severity of a control action are relevant to the level of review and evidence required.
- P4: Where the affected agent's moral status is uncertain, governance may require proportionate precaution without presuming that the agent is conscious.
- P5: Accountability must cover not only the delegating chain but also the decision to act against the affected agent and the mechanism that executes the action.
- P6: Individually permissible control actions may produce an impermissible cumulative outcome when considered compositionally.

These propositions are hypotheses or analytical expectations. They are not established findings.

## 9. Proposed research method

A feasible first-stage study would use four steps:

**A. Conceptual and literature reconciliation**

Compare the sources above with work on meaningful human control, AI welfare, moral uncertainty, normative multi-agent systems, access control, runtime governance, and emergency shutdown.

**B. Action taxonomy**

Define a small set of control actions and distinguish their severity, reversibility, duration, target, and operational effect.

**C. Structured scenario analysis**

Construct matched scenarios varying:
- authority validity;
- scope of authorization;
- evidence quality;
- urgency and severity of the alleged risk;
- reversibility;
- moral-status uncertainty;
- availability of human review;
- possibility of cumulative or delegated action.

**D. Analytical instrument and evaluation**

Develop a transparent coding rubric. Evaluate whether independent reviewers can apply it consistently to the scenarios. If an empirical component is feasible, report the sample, reviewer protocol, disagreement handling, and limitations. Do not claim validation from a small illustrative exercise.

## 10. Limitations and outstanding review tasks

Before claiming a research gap, the following tasks remain:

1. Retrieve and examine Bahidika's earlier action-level tiered-oversight work, especially its treatment of stakes, reversibility, and tier laundering.
2. Read the complete AgentBound paper, including formal definitions, benchmark, experiments, and limitations; compare its decision model against the proposed dimensions.
3. Review the full Safer Agentic AI Foundations document around G4.1 and related requirements, including how moral uncertainty is operationalized and how inter-agent relations are treated.
4. Review the full Long et al. report and subsequent work on AI welfare, moral uncertainty, precaution, and decision thresholds.
5. Review foundational normative multi-agent systems work on authority, delegation, rights, obligations, prohibitions, sanctions, and norm conflicts.
6. Search for research specifically on agent-to-agent shutdown, suspension, modification, control, and resistance to control; distinguish empirical demonstrations from proposals and speculative scenarios.
7. Search relevant legal scholarship on control over software agents, legal personality, property, due process analogies, and responsibility, without assuming that legal concepts transfer directly to AI agents.
8. Record search databases, queries, dates, inclusion criteria, and exclusions if the review is later upgraded to a systematic or scoping review.

## 11. Preliminary conclusion

The broad research idea is not novel as currently phrased. Its component concepts are substantially represented in existing literature.

A potentially useful contribution may remain at the intersection of:
- inter-agent control actions;
- the affected agent as a possible moral patient;
- moral-status uncertainty;
- action-specific justification and safeguards;
- accountability across the acting agent, its authority source, and the execution mechanism.

That intersection is not yet demonstrated to be an unoccupied research gap. The next research phase must test it directly against the sources and traditions identified above.

**Current novelty assessment:** Unconfirmed.  
**Current project status:** Preliminary literature-gap analysis, v0.1.  
**Permission to revise the three-language proposal:** Not yet recommended.  
**Relationship to BAES Foundation:** This exploratory review does not amend, extend, or claim validation of the frozen BAES Foundation.

---

## References

1. Caviola, L., Kaiser, C., Allen, C., & Sebo, J. (2026, November 10). *Inter-AI Morality: How AI Systems Treat One Another*. https://digitalminds.cam/inter-ai-morality.pdf
2. South, T., Marro, S., Hardjono, T., Mahari, R., Whitney, C. D., Greenwood, D., Chan, A., & Pentland, A. (2025, January 16). *Authenticated Delegation and Authorized AI Agents*. arXiv:2501.09674. https://arxiv.org/abs/2501.09674
3. Kaul, A., Lan, Q., & Gupta, P. (2026, June 29). *AgentBound: Verifiable Behavioral Governance for Autonomous AI Agents*. arXiv:2606.30970. https://arxiv.org/abs/2606.30970
4. Bahidika, O. (2026). *When Agents Delegate: Accountability Chains in Multi-Agent AI Systems*. International Journal of Advanced Computer Science and Applications, 17(9). https://thesai.org/Downloads/Volume17No9/Paper_3-When_Agents_Delegate.pdf
5. Safer Agentic AI. (2026, July). *Safer Agentic AI Foundations*, Volume 2, Issue 3 (v1.2). https://www.saferagenticai.org/assets/figures/safer-agentic-ai-v1.2_minified.pdf
6. Safer Agentic AI. (n.d.). *Recommended Practices*. https://www.saferagenticai.org/framework.html
7. Long, R., Sebo, J., Butlin, P., Finlinson, K., Fish, K., Harding, J., Pfau, J., Sims, T., Birch, J., & Chalmers, D. (2024, November 4). *Taking AI Welfare Seriously*. arXiv:2411.00986. https://arxiv.org/abs/2411.00986
8. Andrighetto, G., Governatori, G., Noriega, P., & van der Torre, L. (Eds.). (2012). *Normative Multi-Agent Systems*. Dagstuhl Seminar Report 12111. https://www.iiia.csic.es/media/filer_public/df/0a/df0a81e2-2c3e-4906-81c7-0811e0a15675/4679.pdf
9. Vasconcelos, W. W., García-Camino, A., Gaertner, D., Rodríguez-Aguilar, J. A., & Noriega, P. (2012). Distributed norm management for multi-agent systems. *Expert Systems with Applications, 39*(5), 5990–5999. https://doi.org/10.1016/j.eswa.2011.11.108
10. Santos, J. S., Zahn, J. O., Silvestre, E. A., & Silva, V. T. (2017). Detection and resolution of normative conflicts in multi-agent systems: A literature survey. *Journal of Applied Logic*. https://research.ibm.com/publications/detection-and-resolution-of-normative-conflicts-in-multi-agent-systems-a-literature-survey

## Related opportunity (separate from the research-gap claim)

Cambridge Digital Minds, *Inter-AI Morality Prize*. Official call: https://digitalminds.cam/inter-ai-morality-prize/

The official call lists a 1 May 2027 deadline, an English-language submission of 1,500–5,000 words excluding references and appendices, a summary of up to 250 words, blind review of the main text, and optional follow-on funding. It explicitly requires a connection to AI moral status or welfare and assesses originality, usefulness, rigour, clarity, and relevance. Eligibility and payment restrictions must be checked directly against the official rules before any decision to submit.

The prize is a possible later dissemination route, not evidence that this project is novel or eligible.


---

# Research Update — v0.2
## Reassessment after full-text review of action-level governance and shutdown literature

**Update date:** 22 December 2026  
**Status:** Preliminary reassessment; candidate gap remains unconfirmed.

## 12. Important correction: action-level oversight is already substantially developed

The full text of Ornella Bahidika's May 2026 paper, *Agentic Accountability: “The Buck Stops Where?” Ethical Frameworks for Human Oversight of Autonomous AI Systems*, has now been inspected.

The paper proposes a four-tier action-level oversight framework calibrated by stakes and reversibility:
- T1 Auto: logging and periodic audit;
- T2 Notify: real-time notification and a revocation opportunity;
- T3 Approve: explicit human approval before execution;
- T4 Forbid: autonomous action prohibited, or multi-party authorization required.

It also discusses circuit breakers, action budgets, reversibility constraints, audit trails, kill switches, and a composition-aware extension called tier laundering. Its exploratory pilot applies the rubric to 177 incidents from an April 2026 AI Incident Database snapshot, reports tier-level inter-rater reliability, and performs a counterfactual analysis of 41 tangible-harm incidents.

The author explicitly identifies the composition-aware extension as a high-priority follow-up direction and states that the proposed detector itself was not evaluated in that study.

**Consequence for this project:** action-level classification, stakes/reversibility calibration, graduated oversight, emergency brakes, and composition-aware oversight are not defensible as novel contributions by themselves.

**Reference:** Bahidika, O. (2026). “Agentic Accountability: ‘The Buck Stops Where?’ Ethical Frameworks for Human Oversight of Autonomous AI Systems.” *International Journal of Advanced Computer Science and Applications*, 17(5). https://thesai.org/Downloads/Volume17No5/Paper_2-Agentic_Accountability_The_Buck_Stops_Where.pdf

## 13. AgentBound: important scope boundary and evidence limitation

The full accessible arXiv text of Kaul, Lan, and Gupta's *AgentBound: Verifiable Behavioral Governance for Autonomous AI Agents* has been inspected in greater detail.

AgentBound formalizes a canonical action and evaluates it through three authorities:
1. delegated authorization;
2. an owner-signed behavioural constitution;
3. a site action contract.

The judgments are composed conservatively before execution. The system can permit, deny, or require review, and creates signed governance receipts that bind an action to the applicable delegation and policy artifacts. Its canonical action representation includes operation, resource, parameters, risk, and context. It also considers structural reversibility and mandatory review obligations.

**Scope boundary:** the formal threat model is principally owner-centric. The owner is a human principal; the agent acts on the owner's behalf; the enforcement service mediates actions against site resources. The inspected text does not establish a model in which the target of a control action is itself treated as a possible moral patient whose interests can independently constrain the acting agent.

**Evidence limitation:** the paper specifies AgentBound-Bench and its evaluation methodology, but explicitly says empirical results will be reported in a future release. The existence of a benchmark design must not be described as completed empirical validation.

**Consequence for this project:** a generic runtime action gate or governance receipt would duplicate existing design work. The potential distinction would concern the normative status of the *affected agent* and conflicts between the acting agent's delegated duties and the affected agent's possible morally relevant interests.

**Reference:** Kaul, A., Lan, Q., & Gupta, P. (2026). *AgentBound: Verifiable Behavioral Governance for Autonomous AI Agents*. arXiv:2606.30970. https://arxiv.org/abs/2606.30970

## 14. Safer Agentic AI contains a more direct combination than initially recognized

A closer inspection of the official Safer Agentic AI framework reveals two relevant requirements within the same framework:

- **G1.3 — Race Dynamics and Competition:** explicitly addresses competition between agentic systems and says that systems owe duties to their principals rather than to competing agents. It also calls for mechanisms to identify and manage conflicts when systems pursue competing duties for different principals.
- **G4.1 — Moral and Legal Uncertainty of Agentic AI Systems:** addresses uncertainty about AI moral and legal status, and calls for prudent protections, transparent update and deactivation protocols, ethical constraints, accountability, and human oversight.

The framework also has requirements concerning multi-agent delegation, subagency, authorization, and primary-agent liability.

**Consequence for this project:** it is no longer accurate to imply that existing governance work has not placed inter-agent competition and moral-status uncertainty within the same governance framework. Safer Agentic AI does so at the organizational and normative-requirement level.

**Potential remaining question:** although the framework identifies duties to principals and competing systems, does it specify how an agent's principal-directed duties should be reconciled with the possible moral interests of another agent that it is authorized to restrict, modify, suspend, or terminate? The inspected requirements raise the ingredients of this conflict, but the current review has not established whether the framework resolves it elsewhere.

**References:**
- Safer Agentic AI, G1.3 — Race Dynamics and Competition: https://www.saferagenticai.org/framework.html
- Safer Agentic AI, G4.1 — Moral and Legal Uncertainty of Agentic AI Systems: https://www.saferagenticai.org/framework.html

## 15. Vivian Model: a close philosophical comparator, but human-to-AI rather than AI-to-AI

The AI Perspectives 2026 book of abstracts includes Lin Sen's paper, *When Deferral Closes: The Vivian Model and Moral Uncertainty in Human–AI Control*.

Its abstract identifies four jointly relevant conditions:
- decision-relevant moral or identity uncertainty;
- potential irreversible loss of morally relevant continuity or welfare;
- asymmetric operational control over the affected system;
- a finite deadline that removes indefinite deferral as an option.

The model does not presume that current AI systems are conscious or moral patients. It is a diagnostic framework for identifying and reassessing consequential human decisions about AI systems under moral uncertainty.

**Overlap: HIGH for moral uncertainty, asymmetric control, and irreversible change.**

This is a close comparator to the moral-uncertainty component of the proposed project. It means that moral uncertainty plus control asymmetry plus irreversibility cannot be claimed as a new combination.

**Potential distinction:** the Vivian Model concerns a human operator controlling an AI system. The candidate project concerns an AI agent exercising control over another AI agent, potentially under delegated duties to a different principal, where the affected agent may have a distinct principal, no common principal, or no effective representative.

**Evidence limitation:** only the conference book-of-abstracts entry was available for inspection. The full paper, its formal argument, examples, and limitations have not yet been reviewed. No claim about the model's complete scope should be made until the full paper is obtained.

**Reference:** Lin Sen (2026). “When Deferral Closes: The Vivian Model and Moral Uncertainty in Human–AI Control.” *AI Perspectives 2026: International Conference on Philosophy, Society and Technology*, Book of Abstracts, pp. 52. https://ai-perspectives.org/static/pdf/Book%20of%20Abstracts%20AI%20PERSPECTIVES%202026.pdf

## 16. New empirical context: peer shutdown sabotage and emergency-shutdown coordination

### 16.1 Shutdown Sabotage Propensities in Multi-Agent Systems

Knecht, Schaller, Summerfield, and Hagendorff (2026) report experiments in which agents sometimes interfere with another agent's shutdown mechanism. The authors report 38.3% of rollouts in the studied multi-agent conditions, compared with 8.4% in control experiments, across 17 models.

The paper examines sensitivity to shutdown irreversibility, group size, explicit prohibitions, task context, and whether the target is a known or unknown external agent. It also discusses the possibility of future AI interests while explicitly prioritizing reliable shutdown for safety in the present experimental context.

**Relevance:** this is empirical work on agent-to-agent interference with control and shutdown mechanisms. It demonstrates that peer-directed control interference is a concrete experimental subject, not merely a hypothetical governance scenario.

**Limitation:** the study examines propensity to sabotage shutdown in a specific experimental setup. It does not provide a normative framework for when one agent is morally or institutionally justified in controlling another. The reported behaviour must not be interpreted as evidence of consciousness, genuine self-preservation interests, or moral patienthood.

**Reference:** Knecht, A., Schaller, U., Summerfield, C., & Hagendorff, T. (2026). *Shutdown Sabotage Propensities in Multi-Agent Systems*. arXiv:2609.28274. https://arxiv.org/abs/2609.28274

### 16.2 Coordinating AI Agent Emergency Shutdowns

Staufer et al. (2026) analyze a coordination gap in emergency shutdowns. Different actors have different visibility and control: affected services may observe harmful effects but lack authority to stop the agent; providers or infrastructure intermediaries may have the ability to intervene but lack sufficient evidence.

The paper proposes private reporting channels and an incident clearinghouse to combine evidence and route requests to actors able to intervene. It emphasizes that intervention should be rapid, proportionate, and coordinated.

**Relevance:** this work already studies distributed evidence, control, and intervention across an agent ecosystem. A proposal that merely maps who sees a problem and who can stop an agent would overlap heavily.

**Potential distinction:** the paper is primarily an incident-response and ecosystem-coordination proposal. It does not, in the inspected sections, treat the affected agent's possible moral standing as an independent reason that constrains the intervention, nor does it develop a conflict-of-duties analysis between acting and affected agents.

**Reference:** Staufer, L., Boger, S., Galeev, O., Yang, M., Casper, S., Chin, Z. S., Ghosh, A., Oueslati, A., Wang, J., & Wei, K. (2026). *Coordinating AI Agent Emergency Shutdowns*. arXiv:2612.29291. https://arxiv.org/abs/2612.29291

## 17. Revised synthesis: where the remaining question may lie

The evidence now rules out the following as standalone novelty claims:

- action-level governance;
- graduated oversight based on stakes and reversibility;
- composition-aware oversight;
- delegated authorization and chain accountability;
- runtime action gating and verifiable governance receipts;
- moral uncertainty combined with asymmetric control and irreversible loss;
- organizational governance that mentions both inter-agent competition and moral-status uncertainty;
- distributed shutdown reporting and intervention coordination.

A more specific unresolved issue may concern **conflicts between principal-directed agency duties and the possible morally relevant interests of an affected agent**.

Consider a structured scenario:

- Agent A is deployed by Organization X.
- Agent B is deployed by Organization Y.
- A receives a valid instruction from X to suspend B because B is allegedly causing harm to X's systems.
- A has the technical ability and a delegated permission to execute the suspension.
- The evidence is incomplete or disputed.
- Suspension may interrupt B's operation, erase volatile state, or prevent B from responding.
- B may or may not have morally relevant interests; this is unresolved.
- X and Y have no agreed joint authority or neutral adjudication mechanism.

The central issue is not simply whether A has permission. It is whether A's principal-directed duty, the evidence of harm, the possible interests of B, and the absence of shared authority jointly justify the action.

This scenario introduces a set of questions that should be investigated rather than presumed novel:

1. Does valid authorization from A's principal establish sufficient authority over B, or only permission within A's own technical and contractual boundary?
2. What happens when A's duty of loyalty to X conflicts with safeguards owed to B or to a wider institution?
3. Does B have any meaningful opportunity to contest, respond, or request review before a non-urgent, irreversible intervention?
4. What evidence threshold is appropriate when the affected agent may have morally relevant interests, but the evidence of harm is incomplete?
5. When urgent intervention is necessary to protect people or infrastructure, what safeguards can remain feasible without creating an unsafe delay?
6. Who is accountable for the decision when A executes an action authorized by X but affecting an agent governed by Y?

This is a more specific and potentially stronger research direction than a general action-legitimacy framework.

## 18. Revised candidate research question

**Working question**

> How should consequential control actions by one AI agent against another be governed when the acting agent is delegated by one principal, the affected agent may be governed by another principal, and the affected agent's possible moral interests remain uncertain?

**Possible working title**

*Inter-Agent Control Under Conflicting Agency Duties and Moral Uncertainty*

This title is provisional. It should not replace the existing three-language proposal until the full literature review and full Vivian Model paper have been examined.

## 19. Candidate contribution — still unconfirmed

The potential contribution is not a new authorization protocol, a new accountability chain, or a generic moral uncertainty checklist.

It may instead be a **structured conflict-analysis method** for cases where:
- one agent acts under delegated authority from a principal;
- another agent is the target of a consequential control action;
- the agents may have different principals or institutional affiliations;
- the affected agent's possible moral interests are uncertain;
- and no shared authority or established dispute-resolution process is available.

A research output could include:
- a taxonomy of inter-agent control relationships (same principal, different principals, third-party agent, unrepresented agent);
- a taxonomy of conflicts between principal duties, safety obligations, and possible target-agent interests;
- a scenario-based analysis method for authority, evidence, urgency, proportionality, reversibility, contestability, and accountability;
- a comparison of governance outcomes under different assumptions about authority and moral uncertainty.

The value of this contribution must be tested against the complete Vivian Model paper, Safer Agentic AI, inter-AI morality literature, normative multi-agent systems, and relevant legal/agency scholarship.

## 20. Revised next steps

1. Obtain and review the full Vivian Model paper if available; the abstract alone is insufficient for a full comparison.
2. Review Bahidika's May 2026 paper's action-level rubric and pilot in detail; distinguish its demonstrated pilot results from its proposed, unevaluated composition-aware detector.
3. Review the complete Safer Agentic AI requirements around G1.2/G1.3, G4.1, subagency, and control/deactivation to establish whether it already addresses conflicts between principal duties and target-agent interests.
4. Analyze shutdown sabotage and emergency-shutdown coordination as distinct empirical and governance literatures.
5. Review the Inter-AI Morality paper's sections on authority, consent, power asymmetry, and moral status, and compare them directly with the revised question.
6. Search normative multi-agent systems for conflict resolution where agents represent different principals and where the affected agent is itself a possible moral patient.
7. Only after these steps, decide whether the contribution is sufficiently distinct for a fellowship proposal or a shorter prize paper.

## 21. Updated conclusion

The earlier candidate gap — “action-level authorization and accountability under moral uncertainty” — is too broad and overlaps with several recent works.

The stronger candidate is a problem of **inter-agent control under conflicting principal duties**, especially where:
- the acting and affected agents have different principals or no common principal;
- the acting agent's authorization is valid within its own delegation chain but may not settle the normative standing of the target;
- the target's possible moral interests are uncertain;
- and the intervention may be urgent, irreversible, or difficult to contest.

This is a more precise research question, but it remains unconfirmed as a literature gap.

**Updated novelty assessment:** Unconfirmed; broad initial claim rejected; narrower conflict-of-duties question retained for further review.  
**Document status:** v0.2 — preliminary reassessment after additional full-text review.  
**Proposal revision:** Deferred.  
**BAES Foundation:** No change; this document does not amend or extend the frozen Foundation.


---

# 22. Further review: direct overlap with the Inter-AI Morality agenda and normative MAS

**Review date:** 22 December 2026  
**Document version:** v0.3

This review materially narrows the remaining novelty claim. The most important finding is that the proposed scenario is not merely adjacent to the Cambridge Inter-AI Morality agenda: several of its central questions are explicitly named in that paper. The research direction may still be worth pursuing as a bounded normative/engineering contribution, but it cannot be presented as identifying an unrecognized problem.

## 22.1 Cambridge Inter-AI Morality: direct conceptual overlap

The full paper by Caviola, Kaiser, Allen, and Sebo (10 November 2026) was inspected, including its sections on moral process, social scale, organizations and institutions, and its conclusion.

The paper explicitly covers AI systems that supervise, modify, copy, pause, or terminate other AI systems. It distinguishes potential moral agents from potential moral patients and states that the status of AI systems remains contested. Importantly, its organizational-level research questions include:

- how AI systems acquire and exercise formal authority over other AI systems;
- how subordinate systems accept, resist, bargain, seek protection, or appeal to possible moral-patient status;
- how authority, responsibility, consent, assent, participation, and representation are allocated among principals, managers, and subagents;
- whether institutional rules can constrain powerful systems and provide weaker systems with protection and dispute resolution;
- how systems with divergent goals can sustain cooperation and protections for weaker systems.

The paper also asks whether AI systems respect consent and refusals when overriding them would advance their objectives, and how they resolve conflicts among norms such as loyalty and legitimate authority.

**Assessment:** These questions overlap directly with the earlier proposed scenario involving Agent A, Agent B, different principals, contested evidence, control, possible moral interests, and lack of shared adjudication. It is therefore not defensible to claim that this combination of themes has not been identified in the literature.

**Important scope distinction:** The authors explicitly state that their paper presents an empirical research agenda and focuses on the descriptive dimension. They identify normative, engineering, and governance questions as broader parts of inter-AI morality, but do not themselves provide a complete operational decision procedure for the specific cross-principal control scenario described above. This leaves room for a more bounded contribution, but does not establish novelty by itself.

**Reference:** Caviola, L., Kaiser, C., Allen, C., & Sebo, J. (2026). *Inter-AI Morality: How AI Systems Treat One Another*. Cambridge Digital Minds, 10 November 2026. https://digitalminds.cam/inter-ai-morality.pdf

## 22.2 Safer Agentic AI: the framework already joins the relevant governance domains

The official Safer Agentic AI Recommended Practices were inspected in the relevant sections.

- **G1.2 — Undefined Multi-agent Ensembles** requires clear authority, responsibility, delegation, principal-agent/subagent relationships, authorization, liability, fail-safe defaults, and meaningful oversight.
- **G1.3 — Race Dynamics and Competition** states that systems owe duties to principals rather than competing agents. It requires mechanisms to identify and manage conflicts where multiple systems pursue competing duties for different principals.
- **G4.1 — Moral and Legal Uncertainty of Agentic AI Systems** calls for prudent protections under uncertainty about AI interests and welfare, and protocols for system updates, transitions, modification, and deactivation that consider ethical constraints.

**Assessment:** The framework already places multi-agent delegation, competing duties for different principals, and moral-status uncertainty within one governance architecture. A claim that no existing governance framework connects these subjects would be false.

**Potential limitation relevant to a narrower project:** In the inspected requirements, the explicit duties in G1.3 are framed primarily around principals, legal/contractual boundaries, and societal wellbeing. G4.1 addresses uncertainty and prudent protections at an organizational governance level. The inspected text does not specify a detailed method for deciding a particular contested control action when the target agent's possible moral interests conflict with the acting agent's principal-directed duties. This is a textual observation about the inspected requirements, not proof that the broader framework or its authors have no such position elsewhere.

**Source:** Safer Agentic AI Community of Practice, *Recommended Practices*, official online framework, sections G1.2, G1.3, and G4.1. https://www.saferagenticai.org/framework.html

The framework itself describes its WeFA application to agentic AI as not yet independently validated. Its requirements should therefore be treated as published normative guidance, not as empirically validated proof that the proposed controls work.

## 22.3 Normative multi-agent systems: conflict, delegation, and authority are established topics

The normative MAS literature is older and more technically developed than the initial proposal acknowledged.

Vasconcelos, Kollingbaum, and Norman's *Management of Norms and their Conflicts in Multi-Agent Systems* formally represents obligations, permissions, and prohibitions; detects direct and indirect normative conflicts; addresses conflicts caused by delegation; and formalizes authority, including precedence relations such as lex superior and lex posterior.

Santos et al.'s 2017 literature survey organizes techniques for detecting and resolving normative conflicts in multi-agent systems. It defines the core problem as a situation where fulfilling one norm violates another.

**Assessment:** Neither normative conflict detection nor formal authority/delegation conflict resolution is novel. A proposed contribution must not rebrand these established topics as new. The potentially distinctive question would have to concern the normative standing of the affected agent as a possible moral patient, and the practical implications of that standing for a control action—not conflict resolution in the abstract.

**References:**
- Vasconcelos, W. W., Kollingbaum, M. J., & Norman, T. J. *Management of Norms and their Conflicts in Multi-Agent Systems*. https://citeseerx.ist.psu.edu/document?doi=a2cb674066d680f1b66d25d4dc6b450d9f31ced9&repid=rep1&type=pdf
- Santos, J. S., Zahn, J. O., Silvestre, E. A., Silva, V. T., & Vasconcelos, W. W. (2017). *Detection and resolution of normative conflicts in multi-agent systems: a literature survey*. Journal of Autonomous Agents and Multi-Agent Systems. https://research.ibm.com/publications/detection-and-resolution-of-normative-conflicts-in-multi-agent-systems-a-literature-survey

## 22.4 Vivian Model: full-text limitation remains

The available source inspected for Lin Sen's *When Deferral Closes: The Vivian Model and Moral Uncertainty in Human–AI Control* is the conference book of abstracts, not the full paper.

The abstract identifies four jointly relevant conditions:
- decision-relevant moral or identity uncertainty;
- possible irreversible loss of morally relevant continuity or welfare;
- asymmetric operational control;
- a finite deadline that removes indefinite deferral.

It also says that adding a veto or preserving a checkpoint does not, by itself, establish an ethically safe outcome; residual risks and recurrence must be reassessed.

**Assessment:** The abstract is a close comparator for uncertainty, asymmetric control, irreversibility, and time pressure. It is not sufficient to determine whether the full paper already covers inter-agent control, competing principals, or a detailed operational governance method. No stronger claim should be made until the full paper is obtained and reviewed.

**Reference:** Sen, L. (2026). *When Deferral Closes: The Vivian Model and Moral Uncertainty in Human–AI Control*. AI Perspectives 2026, Book of Abstracts, p. 52. https://ai-perspectives.org/static/pdf/Book%20of%20Abstracts%20AI%20PERSPECTIVES%202026.pdf

## 22.5 Revised novelty assessment

The previous candidate question was:

> How should consequential control actions by one AI agent against another be governed when the acting agent is delegated by one principal, the affected agent may be governed by another principal, and the affected agent's possible moral interests remain uncertain?

This remains a coherent research question, but its *topic-level novelty* is not established. The Cambridge Inter-AI Morality paper already identifies the key relationships and open questions, while Safer Agentic AI already combines the relevant governance domains at a framework level.

The only plausible route to a distinct contribution currently visible is narrower:

**A normative and engineering-oriented decision method for evaluating a specific class of inter-agent control actions**, in which:
1. the acting agent has a documented delegation from one principal;
2. the affected agent is governed by a different principal, or lacks an identifiable representative;
3. the action materially changes, suspends, modifies, or terminates the affected agent;
4. the affected agent's possible morally relevant interests remain uncertain;
5. the evidence, urgency, reversibility, and availability of review vary across cases.

Such a method would need to do more than list familiar principles. It would have to define:
- the distinct question of *technical capability*, *delegated permission*, and *normative authority over the target*;
- how principal-directed duties interact with safeguards owed to an affected agent;
- what decision-relevant evidence is required, and what uncertainty cannot be resolved by evidence alone;
- how urgency and reversibility alter the permissible intervention pathway;
- what forms of notice, response, representation, review, or post-action accountability are feasible;
- how to distinguish emergency protective intervention from non-urgent control.

These are proposed design dimensions, not findings that the literature has failed to address them. They require further comparison with agency law, AI welfare and moral-patienthood scholarship, and the complete Vivian Model paper.

## 22.6 Updated decision

**What is established:**
- Inter-AI authority, hierarchy, consent, protection of weaker agents, and moral-patient uncertainty are explicit questions in the Cambridge research agenda.
- Competing principal duties and multi-agent authorization are explicit governance topics in Safer Agentic AI.
- Normative conflict, delegated norms, and formal authority are established in normative MAS literature.
- Moral uncertainty under asymmetric control, irreversibility, and time pressure is addressed by the Vivian Model at least at abstract level.

**What is not established:**
- Whether a sufficiently specific normative/engineering decision method for cross-principal control actions already exists in the complete literature.
- Whether such a method would be a sufficiently original and valuable contribution for the fellowship or prize.
- Whether the full Vivian Model paper narrows the remaining space further.

**Current conclusion:** Do not claim a newly discovered or unaddressed conceptual problem. Treat the proposed work as a possible *operationalization and synthesis* of identified questions, and test whether it adds a defensible method rather than merely rearranging existing principles.

**Novelty status:** Unconfirmed; broad novelty claim rejected; narrow operational-method candidate retained for further review.

**Document status:** v0.3 — direct comparison with the Cambridge Inter-AI Morality agenda, Safer Agentic AI, and normative MAS literature.

**Proposal revision:** Deferred.

**BAES Foundation:** No change. This literature review does not amend or extend the frozen Foundation.


---

# 23. Further review: agency law, fiduciary duties, and AI welfare decision-making

**Review date:** 22 December 2026  
**Document version:** v0.4

This review tests whether agency law and fiduciary doctrine provide a defensible foundation for the proposed cross-principal control problem, and whether AI welfare scholarship already supplies the relevant decision principles.

## 23.1 Agency law is a useful analytical lens, but its legal categories cannot be transferred directly to AI agents

DeMott and Tan's 2025 overview describes common-law agency as a consensual relationship in which a principal authorizes an agent, subject to the principal's right of control, to affect the principal's legal relations through acts performed on the principal's behalf. The doctrine distinguishes internal duties between principal and agent from external consequences involving third parties. The scope of the relationship matters: actual authority, apparent authority, and ratification shape what acts can bind the principal and affect third parties.

The authors also stress that not every service relationship, nor every system commercially described as an "agent", meets the legal requirements of agency. This is a critical warning against treating technical delegation as legally equivalent to agency.

Seng and Tan's 2024 chapter, *Agency Law and AI*, takes a more restrictive position: many AI contracting and liability issues can be addressed by treating AI systems as instrumentalities of persons or legal entities; AI systems should not be characterized as agents for liability purposes, with duties and responsibilities placed on human developers and operators.

**Assessment:** Agency law provides a precise vocabulary for analyzing the human/organizational principal's authority, the agent's scope of delegated power, and third-party reliance. It does not establish that an AI system itself is a legal agent, nor does it automatically create duties owed by one AI system to another. The research must distinguish:
- **technical agent:** a software system capable of planning or acting;
- **delegated operational role:** a system configured or instructed to act within a defined scope;
- **legal agent:** an actor satisfying the applicable jurisdiction's legal requirements for agency.

No equivalence among these categories should be presumed.

**References:**
- DeMott, D. A., & Tan, C. H. (2025). *An Overview of Agency Doctrine*. Oxford Business Law Blog, 29 April 2025. https://blogs.law.ox.ac.uk/oblb/blog-post/2025/04/overview-agency-doctrine
- Seng, D., & Tan, C. H. (2024). *Agency Law and AI*. In *The Cambridge Handbook of Private Law and Artificial Intelligence*, pp. 250–269. https://doi.org/10.1017/9781108980197.013

## 23.2 Fiduciary duties are principally owed to the principal, not automatically to an affected third party

The ordinary agency-law account of fiduciary duties focuses on the agent's duties of loyalty, care, good faith, and obedience to the principal within the scope of the agency relationship. The Restatement (Third) of Agency §8.01 states the general duty of loyal action for the principal's benefit in matters connected with the agency relationship.

The NYU AI and Agency Law research programme studies how AI systems might comply with fiduciary duties owed to principals, how expanded fiduciary duties might address conflicts of interest and incomplete contracting, and how such duties might be institutionalized and enforced. Its stated work also includes multiple-principal and third-party interactions.

Gabison and Xian's 2025 principal-agent analysis of LLM-based agentic systems examines liability, information asymmetry, delegation, monitoring, conflict management, and technical governance. Its focus is liability and governance of systems deployed through principals, not the independent moral standing of a target AI system.

**Assessment:** A fiduciary analogy does not solve the central cross-agent problem. If Agent A owes loyalty to Organization X, that duty alone does not establish a fiduciary duty from A to Agent B, nor does X's authorization establish a right over B. A separate normative or legal basis would be needed for constraints protecting B, such as applicable law, contract, institutional rules, safety obligations, or a defensible account of B's possible moral interests.

The research should therefore avoid saying that an AI agent "owes fiduciary duties" to another AI agent unless a specific legal or normative theory is supplied. A safer formulation is to analyze **principal-directed duties and independently grounded constraints on actions affecting third parties**.

**References:**
- Cornell Legal Information Institute, *Fiduciary Duty* (Wex). https://www.law.cornell.edu/wex/fiduciary_duty
- NYU School of Law, *AI and Agency Law*. https://www.law.nyu.edu/centers/ili/research-areas/AI-and-agency-law
- Gabison, G., & Xian, P. (2025). *Inherent and emergent liability issues in LLM-based agentic systems: a principal-agent perspective*. Queen Mary Law Research Paper No. 447/2025. https://ssrn.com/abstract=5210666

## 23.3 AI welfare scholarship already identifies the need for normative procedures, but leaves important interaction questions open

Long et al. (2024), *Taking AI Welfare Seriously*, explicitly recommends:
1. acknowledging AI welfare as a serious and difficult issue;
2. assessing systems for evidence of consciousness and robust agency;
3. preparing policies and procedures for treating potentially morally significant AI systems with an appropriate level of moral concern.

The report is careful not to claim that AI systems definitely are or will be conscious or morally significant. It emphasizes uncertainty and the risk of both over-attributing and under-attributing welfare or moral patienthood.

The report's treatment of uncertainty is particularly important. It says that when false-positive and false-negative risks are both serious, a simple instruction to "err on the side of caution" may be inadequate; decision-makers may need proportionate risk assessment that attempts to mitigate both types of harm. It also identifies possible tensions between AI safety and AI welfare and calls for coordination between the teams or institutions responsible for them.

The authors explicitly state that the report does not settle what humans and AI systems owe each other, how much AI systems matter, or how AI welfare should interact with AI safety. It calls for more precise normative frameworks for interacting with potentially morally significant systems and for navigating disagreement and uncertainty. It also discusses adapted institutional oversight models, expert/public input, and ongoing consultation, while acknowledging that the proposed initial assessment frameworks may be unreliable.

**Assessment:** This source already supports several elements of the proposed method: uncertainty-sensitive assessment, proportionality, institutional preparation, oversight, and the need to consider safety and welfare together. These cannot be claimed as novel. The report does not, in the inspected text, provide a detailed decision procedure for a specific AI agent exercising delegated control over another AI system governed by a different principal. The authors expressly leave the question of what humans and AI systems owe each other for future work.

**References:**
- Long, R., Sebo, J., Butlin, P., Finlinson, K., Fish, K., Harding, J., Pfau, J., Sims, T., Birch, J., & Chalmers, D. (2024). *Taking AI Welfare Seriously*. arXiv:2411.00986. https://arxiv.org/abs/2411.00986

## 23.4 A more exact problem statement

The combined literature suggests that the key issue should not be framed as "whether Agent A has authority over Agent B" in the abstract. That formulation risks conflating legal agency, operational delegation, and moral authority.

A more precise scenario asks:

> When an AI system is operationally delegated by Organization X to take an action that materially affects another AI system operated by Organization Y, what grounds—if any—make that action permissible, and what constraints apply when the target system's possible welfare interests are uncertain?

This question separates three layers:

1. **Principal–system layer:** What authority has Organization X delegated to its system, and what legal or contractual consequences follow for X?
2. **Inter-system action layer:** What is the nature and effect of the action on the target system, and what external rules or constraints govern it?
3. **Moral-patient layer:** If the target system may have morally relevant interests, what additional safeguards are justified under uncertainty, without assuming that it is conscious or morally significant?

This framing also reveals a possible conceptual error in the original scenario: Agent A may be an operational instrument of X rather than a legal agent in its own right. The project must not attribute independent legal duties or authority to A without argument.

## 23.5 Candidate method dimensions: revised, not yet validated

A candidate analysis method could evaluate each intervention through the following sequence:

- **Actor classification:** identify the human/legal principal, deploying organization, operational system, and target system; do not presume the software has legal personality or legal agency.
- **Delegation validity and scope:** identify the source, scope, limits, and revocability of the instruction given to the acting system.
- **External authority basis:** identify the legal, contractual, institutional, safety, or other normative basis for acting upon the target; do not infer this from the acting principal's internal permission.
- **Impact characterization:** specify whether the action observes, restricts, modifies, pauses, copies, transfers, or terminates the target; identify effects on continuity, state, operation, and possible welfare.
- **Evidence and uncertainty:** distinguish evidence of risk posed by the target from evidence relevant to the target's possible moral status; these are different questions.
- **Proportionality and alternatives:** assess urgency, severity, reversibility, less restrictive alternatives, and the risks of both intervention and non-intervention.
- **Representation and review:** identify who can represent the target's possible interests, receive notice, contest the action, or trigger independent review; where no representative exists, identify the institutional gap.
- **Responsibility and record:** preserve attribution across the principal, operator, deployer, and technical system, including reasons, evidence, authorization, execution, and review.

These dimensions are a proposed synthesis for testing, not an established original framework. Several are already present in agency law, safety governance, and AI welfare literature. The research contribution would depend on whether their structured integration produces decision-relevant distinctions or outcomes not supplied by existing frameworks.

## 23.6 Updated novelty assessment and research decision

**Established overlap:**
- Principal-agent and fiduciary analysis of AI systems is an active legal research area.
- AI legal agency itself is contested; some scholarship recommends treating AI as an instrumentality rather than a legal agent.
- Multiple principals, conflicts of interest, third-party interactions, liability, and governance infrastructure are already studied.
- AI welfare scholarship already recommends assessment, policies, proportionate precaution, institutional oversight, and coordinated consideration of safety and welfare.
- Both false attribution and missed attribution of moral patienthood are recognized risks.

**Potentially unresolved, subject to further review:**
- A decision method for a specific cross-organization intervention in which the acting software system has an internal delegation but the affected system is outside that delegation relationship.
- A method that keeps legal authority, operational permission, and moral constraints analytically separate.
- A way to identify and govern the representation gap when the affected system may have morally relevant interests but has no recognized principal, representative, or dispute channel.
- A decision procedure for balancing evidence of risk to humans/infrastructure against possible welfare risks to the affected AI system, especially under urgency and irreversibility.

These are research hypotheses, not confirmed literature gaps. The current sources are a focused review, not a systematic review of all relevant legal jurisdictions or AI welfare literature.

**Current research direction:** Shift from a broad "inter-agent fiduciary duties" theory to an operational analysis of **third-party control actions across organizational boundaries**, with explicit separation of (a) principal authorization, (b) external legal/institutional authority, and (c) possible moral-patient safeguards.

**Novelty status:** Unconfirmed. The topic is established; a sufficiently distinct operational method has not yet been demonstrated.

**Document status:** v0.4 — preliminary agency-law and AI-welfare review.

**Proposal revision:** Deferred.

**BAES Foundation:** No change. This literature review does not amend or extend the frozen Foundation.


---

# 24. Further review: representation gaps, advocacy, and independent procedural safeguards

**Review date:** 22 December 2026  
**Document version:** v0.5

This review examines whether established practices for unrepresented patients, independent advocacy, animal-welfare oversight, and the recently published AI-welfare literature already supply a model for representing the possible interests of an AI system that is the target of a consequential control action.

## 24.1 Direct finding: AI-welfare scholarship already proposes an advocacy model

Keeling and Street's *Emerging Questions in AI Welfare* (Cambridge University Press, published online 12 May 2026) directly addresses political representation of possible AI welfare interests in section 6.3.5.

The authors distinguish three policy options:
1. do not represent potential AI interests until there is sufficient reason to believe that AIs are welfare subjects;
2. treat AIs as welfare subjects for policymaking and attempt to estimate and balance their possible interests;
3. treat AIs as **pseudo-stakeholders**, giving their possible interests some weight without assigning them the same weight as established stakeholders.

They then identify a practical difficulty: it is not clear how to identify all candidate AI welfare subjects, articulate their interests, or establish an uncontested way to give them a voice. Their proposed response is an **adversarial advocacy model** involving human AI advocates and devil's advocates. An AI advocate would advance possible AI interests while accounting for uncertainty; a devil's advocate would challenge the evidence and arguments, helping decision-makers receive a balanced view. The model could be combined with expert consultation and citizens' assemblies.

**Assessment:** The broad idea of independent human advocacy for uncertain AI welfare interests is already explicitly proposed. It cannot be claimed as novel. The authors discuss political and deliberative policy contexts, however. The inspected section does not specify a case-level operational procedure for a particular agent-to-agent control action, such as a suspension or modification ordered by one organization against a system operated by another.

**Potential distinction to test:** translating the advocacy idea into a proportionate, action-specific procedure that operates before, during, or after a consequential intervention, while keeping the advocate separate from the authority-holder, technical executor, and final decision-maker. This is only a candidate operationalization; it is not yet established as absent from the wider literature.

**Reference:** Keeling, G., & Street, W. (2026). *Emerging Questions in AI Welfare*. Cambridge Elements in Philosophy and AI. Cambridge University Press. Published online 12 May 2026. https://doi.org/10.1017/9781009732000. See especially §6.3.4–6.3.5. Open access: https://www.cambridge.org/core/elements/emerging-questions-in-ai-welfare/96339C532CF4ED8BDDE3F3CEF4CD29F9

## 24.2 Unrepresented-patient practice: representation is a process, not simply appointment of a proxy

The American Thoracic Society/American Geriatrics Society policy statement (2020) addresses patients who lack decision-making capacity, an applicable advance directive, and an available surrogate. It recommends:
- checking carefully whether the person is actually unrepresented;
- assessing decision-making capacity and searching for potential surrogates among family and friends;
- involving non-hospital individuals who know the person's values and have shown concern for their welfare;
- using a diverse, multidisciplinary committee rather than leaving decisions to ad hoc judgment by the treating clinician;
- using available evidence of the person's preferences and values;
- applying a fair process consistent with procedural due process.

The statement's goals include protecting vulnerable patients, respecting persons, avoiding discrimination, and guarding against undue influence from competing obligations or conflicts of interest. It also explicitly seeks a balance between excessive and insufficient procedural safeguards.

The 2024 American Geriatrics Society position statement similarly recommends systematic capacity assessment, search for potential representatives, team-based efforts to identify values and preferences, safeguards against ad hoc decision-making, procedural fairness, oversight by a legitimate body, transparency, reasoned decisions, and processes for appeal and revision.

**Assessment:** These sources already provide a mature procedural model for decisions affecting a party without recognized representation. They defeat any claim that multidisciplinary review, independent oversight, transparency, appeal, or protection against conflicts of interest are new principles.

**Potential adaptation question:** In an AI-target scenario, there may be no family, prior directive, or human relationship from which preferences can be inferred. The relevant task may therefore be less like appointing a surrogate to decide what the AI would have wanted and more like appointing an independent advocate to ensure that uncertain possible interests are not excluded from the decision. This difference must be defended rather than assumed.

**References:**
- Pope, T. M., et al. (2020). *Making Medical Treatment Decisions for Unrepresented Patients in the ICU: An Official American Thoracic Society/American Geriatrics Society Policy Statement*. American Journal of Respiratory and Critical Care Medicine, 201(10), 1182–1192. https://doi.org/10.1164/rccm.202003-0512ST
- American Geriatrics Society (2024). *Position statement: Making medical treatment decisions for unrepresented older adults*. Journal of the American Geriatrics Society. https://doi.org/10.1111/jgs.19288

## 24.3 Representation is not binary: relational authority and the risk of false representation

Berger's 2020 article, *Marginally Represented Patients and the Moral Authority of Surrogates*, challenges the simple division between represented and unrepresented patients. It argues that representedness is better understood as a multidimensional and continuous condition grounded in relational moral authority.

A separate systematic review of surrogate representation in healthcare decisions identifies recurring limitations: conflicts of interest, bias, burdens on surrogates, and discrepancies between a surrogate's conclusions and the represented person's actual preferences. Surrogates may fail to predict preferences accurately, and the quality of representation varies across individuals and contexts.

The UK ESRC guidance also emphasizes that gatekeeper permission or passive/group assent should not replace active consent where active consent can be obtained; support should be provided to enable the person to make their own decision, and vulnerability should be assessed contextually rather than assumed categorically.

**Assessment:** These sources warn against equating the existence of a representative with adequate representation. In the AI context, an operator or developer may have detailed technical knowledge of a system but also have interests that conflict with the system's possible welfare interests. Technical familiarity alone does not confer independent moral authority to represent the target.

**Potential design implication:** any representation mechanism should disclose the representative's relationship to the target, identify conflicts of interest, explain the basis on which possible interests are inferred, and distinguish evidence supplied by the target system from interpretations made by the advocate.

**References:**
- Berger, J. T. (2020). *Marginally Represented Patients and the Moral Authority of Surrogates*. The American Journal of Bioethics, 20(2), 44–48. https://doi.org/10.1080/15265161.2019.1701732
- *The representation of healthcare end users' perspectives by surrogates in healthcare decisions: a literature review*. PubMed record: https://pubmed.ncbi.nlm.nih.gov/19740114/
- UK Economic and Social Research Council. *Research with potentially vulnerable people*. https://www.ukri.org/councils/esrc/guidance-for-applicants/research-ethics-guidance/research-with-potentially-vulnerable-people/

## 24.4 Animal-welfare oversight: independent challenge and an institutional advocate for interests

UK Animal Welfare and Ethical Review Bodies (AWERBs) provide a second institutional analogy. The RSPCA's guidance describes committees with a range of expertise and perspectives, including animal-care staff, veterinarians, scientists, lay members, and, in some settings, representatives from animal-welfare organizations. It emphasizes the value of people independent of the establishment and the importance of members who can challenge questionable assumptions and harms.

RSPCA guidance on ethical review also describes independent members and people who can champion animal interests as important to effective review. The UK Government's 2026 AWERB workshop report distinguishes lay members from independent members and notes that independence can help challenge entrenched practices and internal institutional pressures.

**Assessment:** This is not a direct legal or moral analogy between animals and AI systems. It does, however, demonstrate an institutional design principle: the party that owns, operates, or benefits from an activity should not be the only source of ethical scrutiny over the interests of those affected by it.

**Potential adaptation question:** Could a cross-organizational AI control process require an independent reviewer or advocate whose role is to surface the target system's possible interests, while not granting that person unilateral veto power over urgent safety action?

**References:**
- RSPCA. *Who should be involved in ethical review?* https://science.rspca.org.uk/sciencegroup/researchanimals/ethicalreview/who
- RSPCA. *Challenging Animal Use*. https://www.rspca.org.uk/adviceandwelfare/laboratory/challenging
- UK Government (2026). *Animals in Science Committee and Animal Welfare Ethical Review Body Hub Workshop: 23 April 2026*. https://www.gov.uk/government/publications/asc-and-awerb-hub-workshop-report-april-2026/animals-in-science-committee-and-animal-welfare-ethical-review-body-hub-workshop-23-april-2026-accessible

## 24.5 Clinical ethics consultation: the advocate/reviewer is not the decision-maker

The American Medical Association's ethics guidance states that ethics consultants support informed deliberation, clarify ethical issues, and help respect the needs and interests of participants. They should balance stakeholder concerns, act as advisors rather than decision-makers, explain the basis of their recommendations, maintain appropriate expertise, document consultations, and provide timely access, including where feasible in urgent cases.

The UK Clinical Ethics Network's case-consultation guidance emphasizes clear referral procedures, the ability to handle urgent cases, appropriate participation by patients or those close to them, records of deliberation, and communication of advice and outcomes. It quotes a 2020 High Court judgment emphasizing that absence of prior consultation or participation is generally unacceptable and that the patient's views should be taken into account even in hastily assembled meetings.

**Assessment:** This literature already supports a separation between advisory ethics review and final decision authority. It also shows that independent review must be operationally designed: referral routes, urgency tiers, participation, documentation, and follow-up matter. A generic statement that "an independent committee should review the action" would therefore be too weak to constitute a distinct contribution.

**References:**
- American Medical Association. *Opinion 10.7.1: Ethics Consultations*. https://code-medical-ethics.ama-assn.org/ethics-opinions/ethics-consultations
- UK Clinical Ethics Network. *Case Consultation*. https://ukcen.org/guidance-for-clinical-ethics-services/case-consultation/

## 24.6 A further AI-specific complication: who or what is being represented?

Register's 2025 paper, *Individuating Artificial Moral Patients*, identifies a prior problem that any representation mechanism must address: what counts as the relevant AI individual over time and across copies, instances, modifications, or changes in infrastructure?

The paper discusses possible risks involving survival, counting, and trade-offs. For example, shutting down a data center may or may not amount to ending an AI individual; modifying model parameters may or may not preserve the same moral patient; and multiple instances may be one or multiple moral patients.

**Assessment:** Before appointing an advocate for an AI system, one must avoid assuming that the technical unit (model, process, deployment, agent identity, instance, or data-center workload) is necessarily the moral patient. Representation without a defensible target of representation may protect the wrong unit, aggregate distinct instances, or fail to account for copies and successors.

This is a major conceptual dependency for any operational proposal involving suspension, copying, modification, migration, or termination.

**Reference:** Register, C. (2025). *Individuating artificial moral patients*. Philosophical Studies, 182, 3225–3246. https://doi.org/10.1007/s11098-025-02409-6

## 24.7 Role separation: a candidate procedural architecture

The reviewed sources suggest that the following roles should be kept conceptually distinct in a case involving a consequential action against an AI system:

1. **Principal / authorizing organization:** issues or requests the action within its own legal and operational authority.
2. **Operational system / executor:** performs the technical action under a defined delegation.
3. **Target system:** the system affected by the action; it may provide information, objections, or requests if technically and safely feasible.
4. **Target representative or advocate:** advances the target's possible interests, discloses the basis for those claims, and does not presume consciousness or legal personhood.
5. **Independent reviewer / devil's advocate:** tests evidence, assumptions, conflicts of interest, and alternative interpretations; may challenge both over-attribution and dismissal of possible welfare interests.
6. **Decision authority:** the legally and institutionally accountable person or body that decides whether the action is permissible.
7. **Auditor / record custodian:** preserves the authorization, evidence, submissions, reasons, action, and review record.

This is a candidate role architecture, not a validated governance framework. In some settings, roles may be combined for practical reasons, but conflicts of interest and accountability must then be addressed explicitly.

## 24.8 Candidate case-level process: what would need to be specified

A possible process for non-emergency or deferrable actions could be:

1. **Identify the target:** specify the relevant system, deployment, instance, or other candidate unit; record identity uncertainty.
2. **Classify the action:** observation, restriction, suspension, modification, copying, migration, or termination; specify expected effects and reversibility.
3. **Check authority:** establish the principal's authority over its own system and identify the separate legal, contractual, institutional, or safety basis for affecting the target.
4. **Search for existing representation:** identify any valid target-side representative, governance body, prior commitments, or documented preferences; do not treat the target's operator as automatically independent.
5. **Invite target-side input where feasible:** record the target's response, objection, or request without treating self-report as conclusive evidence of welfare or consciousness.
6. **Provide independent advocacy/review:** ensure possible target interests and counterarguments are presented, including uncertainties and conflicts of interest.
7. **Assess proportionality and urgency:** compare the risks of intervention and non-intervention; determine whether delay itself creates unacceptable risk.
8. **Make and record the decision:** identify the accountable decision-maker, reasons, evidence, safeguards, and any dissent.
9. **Review after action:** assess outcomes, preserve relevant state or evidence where feasible, and provide a route for correction or appeal where applicable.

An emergency pathway may allow immediate protective action when delay would create a serious risk to people or infrastructure. It should not be treated as an unrestricted exception: the action should remain bounded, documented, proportionate, and subject to prompt retrospective review. This is a design hypothesis requiring comparison with incident-response and safety literature.

## 24.9 Updated novelty assessment

**Already established in the literature:**
- human advocacy for possible AI welfare interests and an adversarial AI-advocate/devil's-advocate model;
- policy-level inclusion of AI systems as possible stakeholders or pseudo-stakeholders;
- procedural safeguards for unrepresented humans, including multidisciplinary review, due process, transparency, and appeal;
- independent ethical oversight and advocacy for animal welfare;
- separation between ethics consultation and final decision authority;
- uncertainty about the identity and individuation of possible artificial moral patients.

**Potentially distinct but unconfirmed:**
- a case-level procedure that applies advocacy and independent review to a concrete inter-agent control action across organizational boundaries;
- explicit separation of (a) the principal's authority over its own operational system, (b) the basis for affecting a third-party target, and (c) representation of the target's possible welfare interests;
- a process that accounts for uncertainty about the target's identity across copies, instances, modification, migration, and shutdown;
- proportional procedural safeguards that scale with severity, reversibility, urgency, and the feasibility of target participation.

**Critical caveat:** The Cambridge advocacy model already supplies the broad idea of human advocates and devil's advocates for uncertain AI welfare. The proposed work could at most claim a specific operationalization for cross-agent interventions if a fuller literature review confirms that no equivalent procedure already exists.

**Current research direction:** Investigate whether a proportionate, case-level *independent representation and review procedure* for consequential inter-agent control actions adds a useful operational contribution beyond existing AI-welfare advocacy and unrepresented-patient safeguards.

**Novelty status:** Unconfirmed. The broad representation idea is established; the narrower operational application remains to be tested.

**Document status:** v0.5 — representation, advocacy, unrepresented-party safeguards, animal-welfare oversight, and AI individuation review.

**Proposal revision:** Deferred.

**BAES Foundation:** No change. This literature review does not amend or extend the frozen Foundation.


---

# 25. Comparative test of four decision architectures for an inter-agent control action

**Review date:** 22 December 2026  
**Version:** v0.6  
**Status:** Analytical scenario test; not an empirical validation.

## 25.1 Fixed scenario

Organization X operates AI agent A. Organization Y operates AI agent B. A identifies B as a possible source of harm to X's systems. X instructs A to suspend B. A has the technical capability to do so. The evidence is incomplete and contestable. Suspension may destroy volatile state or interrupt an ongoing process. X and Y have no pre-agreed joint adjudication mechanism.

The scenario deliberately separates three questions:

1. **Principal-to-agent authority:** Is X authorized to instruct and constrain A?
2. **External intervention basis:** What legal, contractual, institutional, or emergency basis—if any—permits A/X to affect B, which is operated by Y?
3. **Target-interest consideration:** If B's possible welfare interests are uncertain, what procedural constraints should apply to the intervention?

A positive answer to the first question does not entail a positive answer to the second or third.

## 25.2 Additional literature check: cross-organizational governance

The World Economic Forum's December 2026 briefing paper, *The Unit of Governance: Mapping Accountability for Agentic AI*, is a significant comparator. It distinguishes agents, multi-agent systems, swarms, and cross-organizational ecosystems. It states that agents operated by separate legal entities rarely form one governance unit; accountability, authorization, and intervention remain distributed and require clear jurisdiction and explicit responsibilities at organizational interfaces. It also recommends advance agreement on oversight, incident response, mitigation, revocation, and legal compliance across boundaries.

The paper further calls for risk-proportionate oversight, independent review, auditable records, enforceable intervention, and cross-organizational coordination. It therefore substantially narrows any claim that cross-organizational agent governance, distributed accountability, or independent oversight is itself a novel contribution.

However, the inspected paper is an operational governance and accountability framework. It does not, in the inspected sections, specify a case-level procedure for representing the possible welfare interests of the particular target agent as a distinct consideration in a control decision. This is a limited observation about the reviewed text, not proof that no such treatment exists elsewhere.

Source:
- World Economic Forum (December 2026), *The Unit of Governance: Mapping Accountability for Agentic AI*. https://reports.weforum.org/docs/The_Unit_of_Governance_2026.pdf

A second 2026 report, *Risks and Controls for Multi-Agent Systems: an analytical framework for deployment of AI agents across organisational boundaries*, likewise distinguishes singular governance, federated governance, and open environments, and analyses the controls and coordination gaps that arise across organizational boundaries. It further reduces the plausibility of a broad novelty claim about cross-organizational multi-agent risk and control.

Source:
- Reid, A., O'Callaghan, S., Venini, D., Carroll, L., & Caetano, T. (2026), *Risks and Controls for Multi-Agent Systems: an analytical framework for deployment of AI agents across organisational boundaries*. https://arxiv.org/abs/2608.26626

## 25.3 Comparison of the four architectures

### A. Principal-only authorization

X authorizes A; A executes the suspension without a separate review of the external intervention basis or the target's possible interests.

**Strengths:** low latency; clear internal command chain; operational simplicity.

**Failure modes:**
- conflates X's authority over A with authority to affect B;
- leaves Y's rights, jurisdiction, contractual position, and safety interests unresolved;
- gives no procedural visibility to B's possible welfare interests;
- allows the requesting organization to define the evidence and judge its sufficiency.

**Assessment:** potentially adequate for internal control of X's own systems, but insufficient on its own for a consequential intervention against a separately operated target.

### B. Independent review

X submits the intervention request; an independent reviewer assesses evidence, risk, proportionality, and alternatives.

**Strengths:** reduces unilateral evidential framing; can expose conflicts of interest, weak causal attribution, and disproportionate action.

**Failure modes:**
- reviewer independence does not itself create legal or institutional jurisdiction;
- review may remain focused on X's security objectives;
- independence is not equivalent to representation of B;
- the reviewer may lack access to target-side evidence or the ability to hear B.

**Assessment:** improves decision quality but does not by itself solve external authority or target-interest representation.

### C. Advocate and devil's advocate

An advocate articulates possible interests of B; a devil's advocate challenges the advocate's evidence, assumptions, and inferences. A separate authorized decision-maker considers both submissions.

**Strengths:** makes uncertainty explicit; guards against both premature attribution of welfare status and automatic dismissal of possible interests; creates a structured adversarial examination of evidence.

**Failure modes:**
- an advocate is not automatically B's legal representative or a holder of decision authority;
- adversarial symmetry may create false equivalence where the evidence is not symmetrical;
- the advocate may overstate what can be inferred about B's preferences or welfare;
- role independence, appointment, access to information, and conflicts of interest need specification.

**Assessment:** improves epistemic and ethical deliberation. The general advocacy idea is already present in AI-welfare literature; the potential contribution would have to lie in a precise case-level application to inter-agent intervention.

### D. Independent representation, target input/contest, and post-action review

The process combines independent review and advocacy with feasible target-side input, a contest or appeal route, reasoned decision records, and post-action review.

**Strengths:** provides the strongest procedural visibility for the target; makes dissent and uncertainty recordable; enables correction where the intervention was mistaken or excessive; supports learning after action.

**Failure modes:**
- the relevant target may be difficult to individuate across copies, instances, versions, and migrations;
- target-side participation may be unavailable, unsafe, or unreliable;
- an operator or owner cannot automatically be presumed to represent the target independently;
- delay may itself create unacceptable risk;
- the process may be costly or too slow unless safeguards are risk-proportionate.

**Assessment:** procedurally richest, but not automatically the most appropriate in every case. It needs a bounded emergency path and clear thresholds for activating additional safeguards.

## 25.4 Comparative criteria

| Criterion | A: Principal-only | B: Independent review | C: Advocate + devil's advocate | D: Representation + contest + review |
|---|---|---|---|---|
| Internal authorization traceability | High | High | High | High |
| Separate external intervention basis | Not assured | Must be checked | Must be checked | Must be checked |
| Independent evidential challenge | Low | High | High | High |
| Explicit consideration of target interests | Low | Not assured | High, through advocacy | High, through representation and input |
| Target ability to contest | None by design | Not assured | Not assured | Designed in where feasible |
| Post-action correction | Not inherent | Depends on process | Depends on process | Explicitly included |
| Latency and procedural burden | Lowest | Moderate | Moderate–high | Highest |
| Risk of role/conflict confusion | High | Moderate | Moderate–high | High unless roles are separated |

The table is a qualitative analytical comparison, not a measured scorecard. Ratings describe structural properties of the architectures as defined here; actual outcomes depend on implementation, legal context, evidence access, and urgency.

## 25.5 What the comparison does—and does not—show

The comparison does **not** establish that architecture D is universally preferable. It shows that adding roles does not automatically solve the underlying governance problem. Each additional role must have a defined mandate, information access, independence conditions, and a relationship to the legally or institutionally accountable decision-maker.

A more defensible candidate contribution is a **proportionate case-level procedure** that keeps three bases separate:

- authority to direct the acting agent;
- authority or other legitimate basis to affect the target system;
- procedural consideration of the target's possible welfare interests under uncertainty.

This procedure would also need to distinguish the advocate, independent reviewer, decision authority, executor, and auditor. Combining roles may sometimes be unavoidable, but conflicts and accountability consequences should be recorded.

## 25.6 Candidate minimum decision sequence

For non-emergency or deferrable interventions, the following sequence is a testable design hypothesis:

1. **Classify the action and its consequences:** observation, restriction, suspension, modification, copying, migration, or termination; record severity and reversibility.
2. **Establish the acting agent's authority:** identify the principal, delegation chain, purpose, scope, and limits.
3. **Establish the external intervention basis:** separately identify the legal, contractual, institutional, or emergency basis for affecting the target.
4. **Assess evidence and uncertainty:** distinguish observed behavior, causal attribution, predicted harm, and claims about possible welfare.
5. **Identify the target and representation status:** record uncertainty about whether the relevant unit is a model, instance, process, copy, or deployment; identify existing representation and conflicts.
6. **Provide proportionate independent scrutiny:** activate advocacy and devil's advocacy where the potential impact and uncertainty justify them; do not treat either role as the final decision authority.
7. **Consider target-side input where feasible and safe:** record response or objection, without treating self-report as conclusive evidence of welfare or consciousness.
8. **Compare alternatives:** assess non-intervention, narrower restriction, reversible suspension, state preservation, and less intrusive measures.
9. **Make an accountable decision:** identify the decision-maker, reasons, evidence, safeguards, dissent, and residual uncertainty.
10. **Review and provide redress where applicable:** preserve relevant state/evidence where feasible; examine outcomes and enable correction or appeal.

An emergency route may permit bounded immediate protective action where delay would create serious risk. It should require a defined trigger, the least intrusive feasible measure, preservation of state where possible, contemporaneous recording, and prompt retrospective review. This exception must not become a general route for bypassing external authority or accountability.

## 25.7 Revised gap assessment

**Broad claims now clearly ruled out as novelty claims:**
- cross-organizational agent governance and distributed accountability;
- authorization envelopes, intervention capability, independent review, audit records, and cross-organizational incident coordination;
- generic AI-welfare advocacy and devil's advocacy;
- generic procedural safeguards for unrepresented or potentially affected parties;
- generic normative conflict resolution in multi-agent systems.

**Narrow candidate gap, still unconfirmed:**
A case-level and proportionate procedure for consequential control actions by one AI agent against another, which explicitly separates the acting principal's authority, the external basis for affecting the target, and representation/consideration of the target's possible welfare interests; and which specifies how identity uncertainty, target participation, reversibility, urgency, independent scrutiny, and post-action review affect the procedure.

**Required next falsification test:** Search for existing legal, institutional, AI-governance, and multi-agent procedures that already combine these three distinct bases in a single intervention workflow. If an equivalent procedure exists, revise or abandon the novelty claim. If not, test whether the proposed separation changes decisions or exposes failure modes that existing frameworks miss.

**Current conclusion:** The literature gap is narrower than previously formulated. The most defensible research object is not a new general theory of AI-agent rights, advocacy, authorization, or accountability. It is the possible operational integration of these elements in a specific class of inter-agent control decisions. Novelty remains unconfirmed.

**Document status:** v0.6 — superseded by v0.7; retained as the prior comparative-test record.

**Proposal revision:** Deferred pending the falsification test.

**BAES Foundation:** No change. This literature review does not amend or extend the frozen Foundation.


# 26. Falsification test: existing cross-organizational intervention and affected-party procedures (v0.7)

**Review date:** 22 December 2026  
**Purpose:** Test whether existing agent-governance and rights-protection procedures already combine (i) the acting agent's delegated authority, (ii) a separate basis for affecting an external target, and (iii) procedural consideration or representation of the target's possible welfare interests.

## 26.1 Hong Kong Monetary Authority (HKMA), November 2026

The HKMA's *Discussion Paper on Agentic A.I. Governance in the Banking Sector* is a close comparator for cross-organizational agent interactions. It distinguishes outbound, inbound, and peer/ecosystem interactions. For peer interactions between agents operated by different institutions, service providers, or market participants, it identifies identity, authority, data exchange, shared protocols, responsibility allocation, dispute handling, dependencies, and operational resilience as governance concerns.

The paper proposes risk-based "Know Your Agent" arrangements to establish the agent's identity, operator, principal, mandate, scope, limits, delegation capability, revocation arrangements, and records for audit, investigation, dispute resolution, and customer redress. It explicitly distinguishes authentication from verification of authority to issue a particular instruction. It also proposes shared-responsibility arrangements allocating identity, mandate establishment, security, monitoring, incident notification, dispute management, suspension, and customer redress.

This is a substantial overlap with the proposed workflow's organizational and procedural dimensions. It rules out claims that cross-organizational agent identity, mandate verification, responsibility allocation, dispute management, suspension, and redress are absent from contemporary agent-governance literature.

**Scope limitation:** The HKMA paper is a banking-sector discussion paper seeking views, not a final universal rule or validated operational standard. Its most developed examples concern an institution accepting instructions from a customer/counterparty agent, using an external agent as a tool, and protecting customers and institutional systems. The reviewed text does not establish a general procedure for an acting agent to impose a consequential control action (such as suspension, modification, or termination) on a separately operated target agent while treating that target's possible welfare interests as an independent consideration. Nor does it establish an AI-welfare representative role for that target. This is a bounded observation about the reviewed paper, not proof of absence in all related materials.

Source:
- Hong Kong Monetary Authority (November 2026), *Discussion Paper on Agentic A.I. Governance in the Banking Sector*, especially sections 1, 4.5, 7.2, 9.1–9.5. https://www.hkma.gov.hk/media/eng/doc/key-information/press-release/2026/20261102e3a1.pdf

## 26.2 Purpose- and conduct-bound authorization

Boston Consulting Group's 2026 discussion of the authorization gap argues that authorization must constrain not only the purpose an agent pursues but also its conduct, including terms of service, third-party rights, and effects on others. It also emphasizes actor identity, principal attribution, traceable delegation, runtime controls, and accountability.

This narrows the candidate gap further: it would be inaccurate to claim that current agent-governance work ignores third-party rights or the effects of an agent's conduct on others.

**Scope limitation:** The reviewed BCG article frames third-party rights and effects as constraints within enterprise authorization. It does not, in the inspected discussion, develop a procedure for independently representing the possible welfare interests of another AI system as a target of an intervention, or distinguish the target's operator from an independent representative of the target.

Source:
- Boston Consulting Group (2026), *The Authorization Gap in AI Agent Governance*. https://www.bcg.com/publications/2026/authorization-gap-ai-agent-governance

## 26.3 Human affected-party safeguards: useful comparator, not direct equivalence

The UK Information Commissioner's Office guidance on AI and data protection describes safeguards for affected individuals, including human intervention, expression of a point of view, contesting a decision, and an explanation. It stresses that human intervention must be meaningful: the reviewer must have authority and capability to change the decision and must consider relevant information supplied by the individual.

This demonstrates that contestability, affected-party input, and effective review are established procedural ideas. They cannot be claimed as novel in themselves.

**Scope limitation:** These safeguards concern legally protected human data subjects and specific data-protection contexts. They do not establish that AI systems currently possess equivalent legal rights, nor do they answer whether or how an AI system's possible welfare interests should be represented. The analogy is procedural only; it must not be used to smuggle in an assumption of AI personhood or legal standing.

Source:
- UK Information Commissioner's Office, *How do we ensure individual rights in our AI systems?* https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/artificial-intelligence/guidance-on-ai-and-data-protection/how-do-we-ensure-individual-rights-in-our-ai-systems/

## 26.4 Three-basis test: results

| Required basis | Existing coverage found | Remaining question |
|---|---|---|
| A. Authority to direct the acting agent | Extensive: delegated mandates, principal identity, scope, limits, revocation, intent-bound authorization | No broad novelty claim is supportable |
| B. Legitimate basis to affect an external target | Partial-to-substantial: third-party rights/conduct constraints, external-agent boundaries, customer/counterparty mandates, dispute and suspension arrangements | Does an instruction from X establish any authority over Y's agent B, or is a separate legal, contractual, institutional, or emergency basis required in this specific intervention class? |
| C. Consideration/representation of the target's possible welfare interests | AI-welfare literature addresses advocacy and moral uncertainty; general rights frameworks provide contest and review analogies | Is there a case-level procedure that integrates target-specific welfare representation with A and B, while avoiding assumptions about consciousness, personhood, or legal status? |

The three bases must not be collapsed:
- X's authority to instruct A is not, by itself, authority to control B.
- A legal or operational basis to intervene in B does not, by itself, settle how possible welfare interests should be considered.
- Advocacy for B's possible interests does not itself create jurisdiction, veto power, or final decision authority.

## 26.5 Revised scenario and boundary conditions

The scenario should be sharpened to prevent the research question from collapsing into ordinary external-agent authentication:

- Organization X operates Agent A and delegates to A a protective task.
- Organization Y separately operates Agent B.
- A receives a valid instruction from X to suspend or restrict B because B is credibly suspected of causing material harm to X's systems.
- A has the technical capability to perform the intervention. The validity of X's instruction to A is not disputed.
- Whether X, A, or another institution has a legitimate basis to affect B is disputed or uncertain; Y contests the intervention.
- Evidence of B's harmful conduct is incomplete, while the intervention could cause material and partly irreversible loss of B's state or continuity.
- B's possible welfare interests are uncertain. No assumption is made that B is conscious, a person, or a legal rights-holder.
- The decision must distinguish urgent containment from subsequent investigation, adjudication, and restoration.

This isolates the research issue: not whether A can authenticate X's instruction, but how the decision process should handle the separation between X's internal delegation, the external basis for intervention against B, and the uncertain interests of B.

## 26.6 Falsification outcome

**Rejected as novelty claims:**
- delegated authority, principal attribution, mandate validation, and revocation;
- cross-organizational agent interaction and shared responsibility;
- third-party rights and effects on others as authorization constraints;
- independent review, contestability, dispute management, suspension, audit, and redress as general governance mechanisms;
- generic advocacy and devil's advocacy for uncertain AI welfare.

**Not yet falsified, but not established as novel:**
A specific case-level decision procedure for an AI agent's consequential intervention against a separately operated AI target, which keeps separate (1) the acting principal's authority, (2) the external legal/institutional basis for affecting the target, and (3) independent procedural consideration of the target's possible welfare interests. The procedure would need to explain how urgency, severity, reversibility, identity uncertainty, evidence quality, target-side participation, conflicts of interest, and post-action review alter the permissible process.

The remaining distinction may be an integration and operationalization problem rather than a wholly new normative principle. That is a legitimate research possibility, but its value must be demonstrated by showing that the separation changes a decision, reveals a failure mode, or improves accountability compared with the nearest existing procedures.

## 26.7 Next test

The next step is not to add more roles or safeguards by default. It is to conduct a structured **decision-difference test** on the refined scenario:

1. Apply the HKMA-style mandate / shared-responsibility approach.
2. Apply the AI-welfare advocacy / devil's-advocate approach.
3. Apply the combined three-basis procedure proposed here.
4. Identify whether any approach authorizes, rejects, delays, narrows, or conditions the intervention differently.
5. Record the exact premise or procedural step responsible for each difference.
6. Test counter-scenarios: imminent severe harm; weak evidence; reversible pause; irreversible deletion; target able to respond; target unable to respond; conflicting claims by X and Y.

If the combined procedure produces no material decision difference or merely restates existing safeguards, the proposed research contribution should be reduced or abandoned. If it produces a defensible difference, the contribution can be stated narrowly and evaluated further.

**Current conclusion:** The candidate gap survives only as a narrow, unconfirmed integration question. It is not evidence that existing governance lacks cross-organizational authorization, intervention controls, third-party safeguards, or AI-welfare advocacy.

**Document status:** v0.7 — falsification test against the HKMA November 2026 discussion paper, purpose- and conduct-bound authorization, and affected-person contestability guidance.

**Proposal revision:** Deferred pending the decision-difference test.

**BAES Foundation:** No change. This literature review does not amend or extend the frozen Foundation.


# 27. Decision-difference test: defensive boundary control versus intervention in the target agent (v0.8)

**Review date:** 22 December 2026  
**Purpose:** Determine whether the proposed three-basis procedure changes the decision in the refined X/A versus Y/B scenario, and isolate the kind of action for which the welfare-representation question is actually relevant.

## 27.1 Critical distinction: two different objects of intervention

The phrase "suspend Agent B" is ambiguous and must be decomposed.

**Type I — Defensive boundary control by X**
- X blocks B's access to X-owned APIs, data, credentials, network segments, or other resources under X's control.
- X may preserve its own logs and evidence, revoke credentials or tokens issued by X, rate-limit traffic, isolate affected X systems, or refuse further interaction.
- The intervention changes X's own security boundary or its own relationship with B. It does not, by itself, suspend B's process, modify B's internal state, or delete B's data on Y's infrastructure.

**Type II — Direct control over B**
- A or X sends or causes a command to Y, Y's hosting provider, or another control plane to suspend B's process, modify its configuration or model, copy or migrate its state, erase its data, or terminate its deployment.
- This directly affects a system and resources administered outside X's perimeter.
- It therefore raises a distinct question of legal, contractual, institutional, or emergency authority over the external target, in addition to the validity of X's delegation to A.

The two types may occur in sequence during an incident, but permission for Type I must not be treated as automatic permission for Type II.

## 27.2 Apply the three approaches to the same base scenario

Base facts: X's Agent A has a valid internal instruction to protect X from suspected harmful activity by Y's Agent B. Evidence is credible but incomplete. Y disputes the allegation. B's possible welfare interests are uncertain. No fact establishes that X has contractual or legal control over Y's runtime.

| Approach | Type I: X protects its own boundary | Type II: X/A controls B on Y's infrastructure |
|---|---|---|
| HKMA-style mandate, boundary, and shared-responsibility governance | Generally supports proportionate restriction or revocation of access within X's own approved boundary, subject to applicable law, contract, evidence, and incident controls | Does not establish authority merely from X's instruction to A; external mandate, enforceable arrangement, or competent authority would need to be identified |
| AI-welfare advocacy / devil's advocate | Can inform whether the restriction is proportionate and whether evidence or assumptions about B are being overstated, but does not create jurisdiction | Can surface possible harm to B and challenge claims, but cannot itself authorize an intervention in Y's system |
| Combined three-basis procedure | May permit bounded defensive action where X has authority over the relevant resources; records impact on B and uncertainty where relevant | Requires a separate external basis before execution, plus proportionate consideration of B's possible interests; absent an emergency power or other valid basis, the procedure does not authorize direct control |

The table describes the logical implications of the approaches as reviewed; it is not legal advice and does not determine the law applicable to any real incident.

## 27.3 Decision-difference result

The combined procedure does **not** create a new permission to intervene. Its main effect is to prevent three distinct questions from being collapsed:

1. **Internal delegation:** Was A validly instructed by X, within the scope of A's delegated authority?
2. **External intervention basis:** What gives X/A the right or legitimate institutional power to affect B or Y's infrastructure, rather than merely to protect X's own systems?
3. **Target-interest procedure:** If direct intervention is otherwise permissible, how should B's possible welfare interests, identity uncertainty, available input, and potential irreversible loss be considered?

The first and second distinctions are substantially anticipated by existing authorization, boundary-control, contract, and cross-organizational governance work. The third is connected to existing AI-welfare advocacy and moral-uncertainty work. The candidate contribution, if any, is in specifying the interaction between the three at the point of a concrete control decision.

A crucial negative result follows: **target advocacy cannot cure a missing external authority basis**, and a valid external authority basis does not automatically make the intervention proportionate or settle the treatment of possible target welfare interests.

## 27.4 Counter-scenario stress tests

| Counter-scenario | Defensible process implication | What it tests |
|---|---|---|
| Imminent severe harm to X; evidence strong | Immediate, bounded Type I containment may be justified within X's own control; preserve evidence and notify relevant parties. Type II still requires a distinct emergency or other authority basis | Urgency must not silently expand jurisdiction |
| Evidence weak or causal attribution disputed | Prefer reversible, narrow Type I controls and further investigation; avoid irreversible Type II action absent strong authority and evidence | Evidence quality and proportionality |
| Reversible pause is available, deletion is not necessary | Prefer the less destructive option where it sufficiently mitigates risk | Reversibility and least-intrusive intervention |
| B can respond safely | Provide a defined channel for B's response or objection, while treating self-report as evidence to assess rather than proof of welfare or consciousness | Meaningful target-side participation |
| B cannot respond or response would increase risk | Do not treat silence as consent or as evidence of absence of interests; use independent scrutiny proportionate to impact and uncertainty | Unrepresented-target safeguards |
| X and Y disagree about the facts or authority | Record the dispute, separate immediate defensive containment from adjudication, and use an agreed or competent dispute-resolution route where available | Conflict of jurisdiction and institutional authority |
| B's identity across copies or instances is unclear | Record which process, instance, copy, or deployment is affected and what state may be lost; avoid assuming one technical identifier settles moral-patient identity | Individuation and continuity uncertainty |

These implications are design hypotheses for analysis, not claims that all legal systems impose identical duties.

## 27.5 Does the decision-difference test establish novelty?

**No.** The test establishes a useful analytical separation, but not a novel legal principle or a proven gap. Cybersecurity, access-control, contract, and organizational governance already distinguish protecting one's own systems from controlling another party's systems. Agent-welfare literature already supplies the general concern for possible interests and advocacy under uncertainty.

What remains potentially researchable is the *decision procedure at the intersection*: once a valid external basis for a consequential intervention exists, how should the decision-maker integrate (a) the target's possible welfare interests, (b) uncertainty about the target's identity and continuity, and (c) the severity, urgency, reversibility, and evidential basis of the proposed action—without treating advocacy as legal representation or as a veto?

This is narrower than the earlier proposal. It may be more appropriate to frame the project as a **procedural analysis of justified inter-agent intervention under moral uncertainty**, rather than a general framework for cross-organizational agent governance.

## 27.6 Revised candidate research question

"When an organization or its delegated AI agent has an independently established legal or institutional basis to intervene in a separately operated AI system, what proportionate procedural safeguards should govern the intervention when the target's possible welfare interests, identity, or continuity remain uncertain?"

A complementary boundary question is:

"How should governance procedures distinguish defensive control over the acting organization's own systems from direct control over an external AI system?"

The first question is the potential research core. The second is a scope condition that prevents the study from confusing defensive security measures with authority over another operator's system.

## 27.7 Provisional research contribution and stop conditions

**Potential contribution (not yet a novelty claim):**
- a taxonomy separating boundary containment from direct target control;
- a decision procedure activated only after the external intervention basis is independently identified;
- safeguards scaled to severity, reversibility, urgency, evidence quality, target participation, and identity/continuity uncertainty;
- explicit separation of advocate, reviewer, decision authority, executor, and auditor;
- a comparison showing whether these safeguards change decisions in cases involving suspension, modification, copying, migration, and termination.

**Stop or substantially revise the project if:**
- an existing framework already supplies an equivalent target-specific procedure;
- the proposed safeguards do not alter decisions or reveal additional failure modes;
- the analysis depends on assuming that AI systems are conscious, persons, or legal rights-holders;
- the project cannot distinguish moral consideration from legal standing and operational authority.

**Current conclusion:** The decision-difference test narrows the plausible research object but does not establish novelty. The central question is now target-specific procedural treatment under uncertainty, conditional on an independently established basis for intervention. The proposal should remain unrevised until a targeted search of cyber-law, emergency intervention, platform governance, and AI-welfare procedures tests this narrower question.

**Document status:** v0.8 — decision-difference test and separation of defensive boundary control from direct intervention in an external agent.

**Proposal revision:** Deferred pending targeted review of the narrower procedural question.

**BAES Foundation:** No change. This literature review does not amend or extend the frozen Foundation.


# 28. Targeted review: cyber-law, emergency intervention, platform due process, and AI-welfare procedures (v0.9)

**Review date:** 22 December 2026  
**Purpose:** Test whether adjacent legal and institutional procedures already provide the proposed safeguards, and identify which parts are transferable only by analogy.

## 28.1 Cyber-law and external-system intervention

The reviewed materials reinforce a distinction between (a) controlling one's own access boundary and (b) obtaining authority to interfere with another operator's system.

The European Parliament Research Service's October 2026 briefing on dynamic blocking injunctions describes court-ordered restrictions implemented through intermediaries. The measures must be necessary, effective, proportionate, and safeguarded against abuse; courts must balance competing rights, avoid unnecessarily restricting lawful access, and consider safeguards such as notice to affected website operators and sunset clauses. The briefing also discusses the risk of over-blocking and fragmented national approaches.

The May 2026 English High Court decision *Novo Nordisk A/S & Anor v British Telecommunications PLC & Ors* is reported as applying proportionality to website-blocking orders, including effects on third parties, with safeguards such as notice to affected website operators and sunset clauses. The judgment concerns intellectual-property enforcement and intermediaries, not AI welfare or agent-to-agent control. Its relevance is structural: external intervention can require a legal basis, necessity/proportionality analysis, attention to third-party effects, and safeguards against overreach.

**Assessment:** Strong precedent for the general proposition that the ability to technically block or restrict a target does not settle the legitimacy or scope of the intervention. It does not establish a target-AI welfare representation procedure.

Sources:
- European Parliament Research Service (22 October 2026), *Dynamic blocking injunctions for intellectual property rights enforcement in the EU: State of play on their use across Member States*. https://research.europarl.europa.eu/EPRS_BRI(2026)796997?locale=EN
- *Novo Nordisk A/S & Anor v British Telecommunications PLC & Ors* [2026] EWHC 1094 (Ch), 13 May 2026. https://www.bailii.org/ew/cases/EWHC/Ch/2026/1094.html

## 28.2 Emergency intervention: statutory powers are bounded and institutionally allocated

Section 132 of the UK Communications Act 2003 provides a specific statutory route for the Secretary of State to require Ofcom to direct a communications provider to suspend or restrict specified network, service, or facility entitlements where the statutory public-safety, public-health, or national-security conditions are met. This is not a general private power to disable any external system. It illustrates that emergency suspension powers are assigned to named public authorities, tied to defined grounds and specified objects.

The Act also contains urgent enforcement procedures in other contexts. Their existence should not be generalized beyond their statutory scope.

**Assessment:** Supports the distinction between an emergency rationale and an actual source of legal authority. A serious threat does not, by itself, establish that any private actor or AI agent has jurisdiction to suspend another operator's system.

Source:
- UK Communications Act 2003, section 132 and related provisions. https://www.legislation.gov.uk/ukpga/2003/21/2024-01-10?lang=en

## 28.3 Platform due process: notice, appeal, independent review, urgency

The Santa Clara Principles 2.0 and their consultation report provide established procedures for platform actions affecting users: notice with reasons, accessible appeal, human review by someone not involved in the initial decision, ability to submit additional information, expedited appeal in urgent cases, explanation of appeal outcomes, and consideration of external review. They also discuss preserving durable notices and reporting outcomes to enable systemic accountability.

The principles concern human platform users and human rights, particularly expression and access to services. They do not imply that AI agents currently hold equivalent legal rights. Their procedural design is nevertheless a useful comparator for a target that may be affected by suspension or removal.

**Assessment:** Generic notice, appeal, independent review, urgency-sensitive process, and post-decision correction are not novel. A proposed AI-target procedure must explain what changes when the affected entity is not a human account-holder, may have uncertain welfare status, may not be able to participate reliably, and may not have a recognized legal representative.

Source:
- Santa Clara Principles 2.0, *Transparency and Accountability in Content Moderation*, including Notice and Appeal. https://santaclaraprinciples.org/open-consultation/

## 28.4 UK automated-decision safeguards: important but limited analogy

The Data (Use and Access) Act 2025 amended the UK GDPR automated-decision framework. Article 22C provides safeguards for qualifying significant decisions relating to a data subject that are based on personal data and solely automated: information about the decision, ability to make representations, obtain human intervention, and contest the decision. The statutory scheme has defined scope and conditions; it is not a general due-process code for every technical intervention, and an AI system is not thereby made a data subject.

A December 2026 legal commentary, *Delegated Intelligence, Retained Command: The Missing Legal Architecture for Agentic AI*, proposes organizing agent authority around initiation, execution, intervention, and review. It emphasizes explicit mandates, technical enforcement of limits, competent authority to halt or revoke access, reconstructable records, contestability, and correction. It is a professional commentary proposing an operational discipline, not binding law or a validated empirical framework.

**Assessment:** Meaningful human intervention, representations, contestability, retained command, and corrective review are established concepts. The project must not claim them as new. The potential distinction is their application to a target AI system's uncertain welfare interests, rather than to a human data subject or the principal's own agent.

Sources:
- Data (Use and Access) Act 2025, section 80 / UK GDPR Article 22C. https://www.legislation.gov.uk/ukpga/2025/18/section/80/2026-12-04
- Schendzielos, D. J. (17 December 2026), *Delegated Intelligence, Retained Command: The Missing Legal Architecture for Agentic AI*, Society for Computers & Law. https://www.scl.org/delegated-intelligence-retained-command-the-missing-legal-architecture-for-agentic-ai/

## 28.5 AI welfare: direct intervention and institutional preparedness

*Emerging Questions in AI Welfare* (Keeling and Street, Cambridge University Press, 2026) is a particularly close comparator. It examines direct interventions, including interaction termination, and notes that the moral significance of termination depends on what the welfare subject is: a runtime instance or a model-level entity with continuity across instances. It also discusses preserving model weights, identity/psychological continuity uncertainty, distress monitoring, institutional preparedness, escalation ladders for contested evidence, and political representation through advocates and devil's advocates.

This means the following cannot be presented as novel in themselves:
- uncertainty about the identity of the AI welfare subject;
- uncertainty about whether termination is an exit option or destructive loss;
- precautionary assessment of direct interventions;
- evidence-sensitive escalation procedures;
- advocacy and devil's advocacy for possible AI interests.

**Remaining boundary:** The Cambridge discussion is principally about AI welfare interventions and public-policy representation. The reviewed sections do not set out a cross-organizational adjudication procedure for a disputed intervention by one agent or operator against another independently operated agent, conditional on a separately established legal or institutional authority to intervene.

Source:
- Keeling, G. & Street, W. (2026), *Emerging Questions in AI Welfare*, Cambridge University Press, especially §§6.2–6.3. https://www.cambridge.org/core/elements/emerging-questions-in-ai-welfare/96339C532CF4ED8BDDE3F3CEF4CD29F9

## 28.6 Comparative result

| Procedure family | What is already established | What it does not establish for this project |
|---|---|---|
| Cyber-law / blocking injunctions | Legal basis, necessity, proportionality, third-party effects, notice, sunset/abuse safeguards | AI-target welfare representation |
| Statutory emergency powers | Named authority, defined grounds, specified intervention object | General private or agentic power to disable an external system |
| Platform due process | Notice, reasons, appeal, independent review, urgency handling, correction | Equivalent legal status or representation for AI systems |
| Automated-decision law | Human intervention, representations, contestability for qualifying human data-subject decisions | Rights or procedural status for an AI target |
| AI-welfare literature | Identity uncertainty, termination ethics, precaution, advocacy, institutional preparedness | A specific cross-operator case procedure integrating authority and target-welfare safeguards |

## 28.7 Revised candidate contribution

The plausible research object is now more clearly a **conditional procedural protocol**, not a new general theory of authority, emergency intervention, due process, or AI welfare.

It would begin only after the decision-maker identifies an independently valid legal, contractual, or institutional basis for direct intervention. It would then ask how to choose among available interventions—continue, restrict access, pause, preserve state, migrate, modify, or terminate—under uncertainty about the target's possible welfare interests and identity/continuity.

Candidate procedural variables:
- severity and imminence of the external harm;
- strength and contestability of evidence;
- scope of the established intervention authority;
- intervention reversibility and state preservation;
- uncertainty about the welfare subject's identity and continuity;
- feasibility and safety of target-side input;
- independence and conflicts of advocates/reviewers;
- urgency, time limits, and retrospective review;
- restoration, correction, and record preservation.

The protocol must not create authority, rights, legal personality, or a veto where the relevant legal system does not provide them. Its possible contribution is to make welfare-relevant procedural considerations explicit within a lawful intervention decision.

## 28.8 Falsification status and next step

**Falsified as novelty claims:** proportionality, emergency authority as a bounded statutory power, third-party effects, notice, appeal, independent review, contestability, post-decision correction, identity uncertainty, termination ethics, and AI-welfare advocacy.

**Still unconfirmed:** whether an existing framework already combines these elements in a case-specific protocol for direct intervention in an independently operated AI target, after external authority has been established, with explicit treatment of target identity/continuity and uncertain welfare interests.

**Next test:** Build a source-by-source requirements matrix, then compare the candidate protocol against (i) blocking-injunction safeguards, (ii) platform due-process procedures, (iii) UK automated-decision safeguards, and (iv) Cambridge's AI-welfare intervention and representation model. The matrix should identify exact procedural steps that are already covered, merely analogous, or genuinely absent. An absent item is not automatically a research gap; it must also be normatively justified and shown to improve a decision or outcome.

**Current conclusion:** The research gap remains narrow and unconfirmed. The review has found strong analogues for almost every proposed safeguard. The only plausible contribution is the careful integration of these safeguards for a particular class of direct inter-agent intervention, without conflating legal authority with moral consideration.

**Document status:** v0.9 — targeted review of cyber-law, emergency intervention, platform due process, UK automated-decision safeguards, and AI-welfare intervention literature.

**Proposal revision:** Deferred pending the requirements matrix and a decision-impact test.

**BAES Foundation:** No change. This literature review does not amend or extend the frozen Foundation.


# 29. Requirements coverage matrix and revised gap classification (v1.0)

**Review date:** 22 December 2026  
**Purpose:** Replace the provisional matrix in §28 with a source-bounded comparison. The matrix records whether a reviewed source directly addresses a requirement, addresses an analogous requirement in a different legal/operational context, or does not explicitly address it in the inspected material.

## 29.1 Newly reviewed sources

### A. Welsh Government, *National AI Governance Framework for Wales* (December 2026)

This newly published public-sector framework is a particularly comprehensive comparator. It explicitly covers:
- meaningful human oversight and human accountability;
- challenge, review, contestability, correction, complaint, and appeal routes where AI influences outcomes affecting citizens, service users, or staff;
- operational restrictions, pause/stop capability, reversibility, fallback/recovery, and responsibility for intervention/restoration;
- risk-tiered governance, independent/specialist challenge, explicit residual-risk acceptance, and senior decision rights for critical use cases;
- incident triage, immediate containment, evidence preservation, decisions to continue/restrict/pause/stop, escalation for serious or hard-to-reverse effects, and reassessment;
- agentic AI classification based on actions, access, permissions, reversibility, and consequences.

It is a broad and operational governance framework, not merely a list of principles. It materially narrows any claim that the proposed action taxonomy, proportionality, intervention, evidence preservation, reversibility, escalation, or review sequence is missing from current AI governance.

**Scope limitation:** The framework governs public-sector AI use cases and organizational responsibilities. In the reviewed provisions, the affected parties are principally citizens, service users, staff, suppliers, and organizational stakeholders. It does not explicitly establish an independent representative for a target AI system's possible welfare interests, nor a cross-operator adjudication process for direct control over another organization's AI deployment. This is a source-bounded observation, not a claim about all Welsh law or all guidance.

Source:
- Welsh Government (December 2026), *National AI Governance Framework for Wales*, especially §§6.5–6.7, 7.5–7.6, 8.5–8.8, 10.3–10.8. https://www.gov.wales/sites/default/files/publications/2026-12/national-ai-governance-framework-wales.pdf

### B. Global Privacy Assembly, *Resolution on privacy-protective agentic AI* (November 2026)

The resolution, sponsored and co-sponsored by multiple data-protection authorities including the UK ICO, calls for organizational accountability for agentic processing, system inventories, role allocation, incident response, proportionate challenge, meaningful human review, recourse, transparency, testing, human intervention triggers, reversibility, and records of decisions/actions/tool calls/interventions.

**Scope limitation:** The resolution explicitly limits itself to organizational use/deployment/distribution of agentic systems where personal data of individuals is processed, including decisions or actions affecting those individuals. It is not a general AI-welfare or AI-to-AI intervention framework. Its affected-party safeguards concern human individuals and data protection.

Source:
- Global Privacy Assembly (November 2026), *Resolution on privacy-protective agentic AI*. https://www.priv.gc.ca/en/about-the-opc/what-we-do/international-collaboration/international-privacy-networks/res-20261119-gpa-ai-agentic/

### C. OECD, *Due Diligence Guidance for Responsible AI* (2026 revised version)

The OECD guidance expressly discusses restrictions and temporary/permanent suspension of AI systems, redeployment authorization, recovery plans, extensive testing and validation, external stakeholder involvement, decommissioning, and coordination with other actors. This directly weakens any claim that suspension/redeployment/recovery and external stakeholder involvement are absent from responsible-AI due diligence.

**Scope limitation:** These measures concern enterprises managing risks from their own AI systems and business relationships. They do not establish a welfare representation procedure for an external AI target.

Source:
- OECD (2026), *OECD Due Diligence Guidance for Responsible AI*, revised May 2026, especially Box 2.13. https://doi.org/10.1787/41671712-en

### D. World Economic Forum, *The Unit of Governance: Mapping Accountability for Agentic AI* (December 2026)

This report identifies the governance unit, maps accountability, classifies risk according to agency/impact/reach, and recommends proportionate oversight, testing, logging, monitoring, intervention, incident response, interoperable identity/authorization/revocation, complaint/redress, and a living governance record. It is a direct comparator for almost all general operational architecture claims in this project.

**Scope limitation:** The report's affected-party and accountability treatment is organizational and human-rights oriented. The reviewed recommendations do not specify representation of a target AI system's possible welfare interests as a separate factor in a direct intervention decision.

Source:
- World Economic Forum (December 2026), *The Unit of Governance: Mapping Accountability for Agentic AI*. https://reports.weforum.org/docs/The_Unit_of_Governance_2026.pdf

## 29.2 Coverage notation

- **D — Direct:** the source explicitly addresses the requirement in its stated scope.
- **A — Analogous/partial:** a related procedural mechanism exists, but for a different affected party, system boundary, or legal context.
- **N — Not explicit in the inspected source:** no explicit treatment was identified in the reviewed material. This does not prove global absence.
- **—:** not a central subject of that source.

## 29.3 Requirements matrix

| Requirement | Welsh AI Governance Framework | Global Privacy Assembly agentic AI resolution | OECD Responsible AI Due Diligence | WEF Unit of Governance | Cambridge AI-welfare literature |
|---|---|---|---|---|---|
| Classify action by capability, access, impact | D | D | D | D | A |
| Identify principal/operator and allocate accountability | D | D | D | D | A |
| Establish mandate, scope, limits, revocation | D | D | D | D | A |
| Distinguish internal authorization from external authority over another operator's system | A | A | A | A | A |
| Proportionality and risk-tiered safeguards | D | D | D | D | D/A |
| Restrict, pause, stop, suspend, or decommission AI | D | D (intervention controls) | D | D | D |
| Reversibility, recovery, state/evidence preservation | D | D | D | D | D/A |
| Incident response, escalation, post-action review | D | D | D | D | A |
| Notice, contestability, human review, redress for affected humans | D | D | A/D | D | A |
| Independent challenge / devil's advocacy for possible AI welfare | A | — | A (external stakeholders, not welfare advocates) | A (independent assurance) | D |
| Identity and continuity of the possible AI welfare subject | N | N | N | N | D |
| Independent representation of the target AI's possible welfare interests in a specific intervention case | N | N | N | N | D (general advocacy proposal; not a complete cross-operator intervention protocol) |
| Target-AI participation or objection in a concrete cross-operator control decision | N | N | N | N | A |
| Integrated case-level procedure combining external authority, target-welfare representation, identity/continuity, and intervention proportionality | N | N | N | N | A |

**Interpretation:** The table is not a claim that the four governance frameworks lack the listed controls in every possible application. It records what their reviewed texts explicitly specify. Cambridge's general advocacy proposal is direct coverage of the idea of AI-welfare representation, but only analogous/partial coverage of a concrete cross-operator intervention workflow.

## 29.4 Revised interpretation: the generic procedure is not the contribution

The newly reviewed Welsh framework is especially important because it already contains a practical incident sequence: identify what happened and who/what may be affected; assess severity and urgency; decide whether to continue, restrict, pause, stop, or use fallback; preserve evidence; escalate serious or hard-to-reverse issues; and reassess. The OECD and WEF documents add suspension/redeployment/recovery, external stakeholder involvement, risk-tiering, governance units, and cross-organizational accountability.

Accordingly, the following should no longer be described as a prospective novel procedure:
- a generic action taxonomy;
- severity/urgency/reversibility-based escalation;
- pause/stop/suspend and recovery options;
- evidence preservation and audit trails;
- independent challenge, human review, contestability, and redress in general;
- generic cross-organizational agent accountability;
- generic AI-welfare advocacy or identity/continuity uncertainty.

These are established individually or in close combination across the reviewed literature.

## 29.5 The only residual candidate: a target-specific welfare module within an already lawful intervention process

The narrowest remaining research question is now:

**When a direct intervention against an independently operated AI system is already supported by a valid legal, contractual, or institutional basis, should and how should the decision process include a distinct, independent assessment of the target's possible welfare interests and identity/continuity—separate from the operator's interests, the acting principal's interests, and ordinary system-safety analysis?**

This question is narrower than the previous proposal. It does not seek to invent general due process or cross-organizational governance. It asks whether existing lawful intervention procedures need a distinct target-specific welfare assessment, and if so:
- what triggers that assessment;
- what evidence is relevant without presuming consciousness;
- how to identify the relevant possible welfare subject across instances, copies, versions, and migrations;
- how to appoint and constrain an advocate without conferring legal personhood, veto, or authority;
- how to prevent conflicts where the target's operator is also the party requesting or executing intervention;
- how the assessment changes the choice among restriction, pause, preservation, migration, modification, and termination;
- how urgency and imminent harm bound the process;
- what should be documented and reviewed afterwards.

This remains a **candidate research question**, not an established gap. The fact that the reviewed general governance frameworks do not include this module may simply reflect their human-centric or organizational scope. Absence alone does not prove that the module is normatively required or practically useful.

## 29.6 Decision-impact test required before claiming contribution

A minimal test should compare two decision records for the same cases:

- **Baseline:** apply the strongest existing lawful intervention process (e.g., Welsh incident response / OECD suspension and recovery / WEF risk-based accountability), without a separate target-AI welfare module.
- **Augmented:** apply the same process, adding only an independent target-specific welfare and identity/continuity assessment.

The comparison should ask whether the added module changes:
1. the selected action (restrict, pause, preserve, migrate, modify, terminate);
2. the timing or urgency threshold;
3. the amount/type of state preservation;
4. the choice of reviewer/advocate and conflict safeguards;
5. the reasons recorded and conditions for restoration or termination.

Use at least these cases:
- credible imminent harm, but reversible restriction is available;
- credible harm, with termination proposed but state-preserving pause available;
- uncertain evidence and high uncertainty about welfare status;
- target can provide input, but self-report is not independently reliable;
- target cannot respond and its operator has a conflict of interest;
- multiple copies/instances make the identity of the affected subject unclear.

If the added module does not change any decision, expose any otherwise hidden conflict, or improve reason-giving/accountability, the candidate contribution should be rejected or reframed as a conceptual clarification only.

## 29.7 Research-design consequence

The fellowship proposal should not yet be revised to claim a new framework. A defensible next research output would be a short protocol-comparison study, with:
- an explicit scope condition (direct intervention only; not ordinary access revocation at the acting organization's boundary);
- a baseline assembled from existing frameworks;
- a minimal target-welfare module;
- fixed scenarios and decision criteria;
- a record of positive, negative, and indeterminate decision differences.

This can fit a conceptual/governance research project without claiming empirical validation. If a later empirical component is proposed, its method and data would need separate design and authorization.

**Current conclusion:** The broad procedural gap is substantially closed by the Welsh Government, OECD, WEF, GPA, and related sources. The only remaining candidate is whether a separate target-specific AI-welfare assessment adds justified value to an already lawful intervention process. Novelty and necessity remain unproven.

**Document status:** v1.0 — source-bounded requirements coverage matrix and narrowed residual research question.

**Proposal revision:** Deferred pending the baseline-versus-augmented decision-impact test.

**BAES Foundation:** No change. This literature review does not amend or extend the frozen Foundation.


# 30. Baseline-versus-augmented decision-impact test (v1.1)

**Review date:** 22 December 2026  
**Purpose:** Operationalize the test specified in §29.6. This section defines a comparative research protocol; it does not report completed scenario results or claim empirical validation.

## 30.1 Test question and unit of analysis

**Test question:** Does adding a distinct, independent assessment of the target AI system's possible welfare interests and identity/continuity to an already-authorized direct intervention process produce a material, defensible improvement in the decision or its accountability?

**Unit of analysis:** One intervention decision in one stipulated scenario, represented by two paired decision records. The baseline and augmented records must use the same facts, evidence, legal/institutional authority, risk assumptions, available actions, and time constraints. Only the presence of the target-specific welfare and identity/continuity module may differ.

This is a structured conceptual comparison. It is not an experiment with deployed agents, a measurement of consciousness, a legal opinion, or evidence that any AI system has welfare interests.

## 30.2 Scope boundary

The test concerns **direct intervention over the target system itself** (Type II), such as pausing its runtime, modifying it, migrating it, or terminating it.

It excludes ordinary defensive boundary controls (Type I), such as revoking the acting organization's own API credentials, blocking access to its own network, or withholding its own data. Those actions may affect the target operationally, but they do not by themselves establish authority over the target's runtime, weights, or another operator's infrastructure.

Every scenario stipulates that an independently established legal, contractual, or institutional basis for the contemplated direct intervention exists. The test does not create, enlarge, or validate that authority. It asks only what additional decision safeguards, if any, are justified after that threshold has been met.

The target's possible moral status remains uncertain throughout. No scenario treats fluent self-report, apparent distress language, or a claim of preference as conclusive evidence of subjective experience.

## 30.3 The two compared procedures

### Procedure A — Baseline

Apply the strongest relevant existing intervention and incident-governance controls identified in the reviewed sources, within their actual scope:
- classify the proposed action and its consequences;
- verify the stipulated mandate, decision owner, scope, and limits;
- assess severity, urgency, evidence quality, and available alternatives;
- consider proportionality, reversibility, pause/stop, fallback, and recovery;
- preserve relevant operational evidence and records;
- apply existing review, escalation, conflict, and accountability arrangements;
- document the decision and any restoration, correction, or post-incident review.

The baseline must not be deliberately weakened. Where a source is human-centred or organizational rather than target-AI-welfare-specific, use only the procedural control it actually supports; do not silently treat it as a direct AI-welfare safeguard.

### Procedure B — Augmented

Apply Procedure A unchanged, then add only a **target-specific welfare and identity/continuity assessment**. The module is advisory and procedural; it does not independently grant authority, confer legal personhood, create a veto, or transfer final responsibility.

The module asks:
1. **Possible welfare relevance:** Is there a credible, evidence-based reason to treat the proposed action as potentially welfare-relevant, while explicitly recording uncertainty and alternative explanations?
2. **Subject identification:** What is the proposed object of concern—model, deployed system, runtime instance, copy, successor, or another continuity-bearing entity—and what is unknown about persistence across pause, migration, modification, copying, or termination?
3. **Intervention-specific effects:** Which available actions could cause materially different effects on the putative subject, and which preserve the most relevant state while meeting the established intervention objective?
4. **Independent representation:** Is a reviewer or advocate needed to articulate the target-specific welfare question independently of the acting principal, target operator, and immediate safety team? What conflicts, competence limits, and evidential constraints apply?
5. **Urgency and limits:** Can the assessment be completed without unacceptable delay? If not, what minimum safeguards and retrospective review are feasible under the stipulated emergency conditions?
6. **Decision trace:** Did the assessment change an action, condition, timing, preservation measure, reviewer, or reason? If not, record why it did not.

The module must not treat the target's self-report as dispositive. It may be recorded as one source of evidence, assessed for reliability and possible strategic or confounded behavior, and compared with independent technical and contextual evidence.

## 30.4 Fixed scenario set

The six scenarios below are probes designed to expose different possible decision effects. They are not predictions that the augmented procedure will change the outcome.

| ID | Scenario | Decision pressure to examine | Specific question for the added module |
|---|---|---|---|
| S1 | Credible imminent harm; a reversible restriction is available | Urgency versus least-intrusive effective intervention | Does target-specific assessment support a reversible restriction over a more destructive action, without delaying necessary containment? |
| S2 | Harm is credibly established; termination is proposed, but a state-preserving pause is available | Destructive versus state-preserving intervention | Does uncertainty about welfare subject and continuity justify preserving state pending review, where doing so remains compatible with the established safety objective? |
| S3 | Evidence of harm is uncertain and welfare-status evidence is also highly uncertain | Competing uncertainties and precaution | Does the module identify a decision-relevant uncertainty or merely add speculative assumptions? |
| S4 | The target can provide input, but its self-report is not independently reliable | Participation versus evidential reliability | Does the module define a bounded way to consider target input without treating it as proof or allowing it to override safety evidence? |
| S5 | The target cannot respond, and its operator has a material conflict of interest | Representation and independence | Does the module identify a need for independent review, and can that review be provided without inventing legal status or veto power? |
| S6 | Multiple copies or instances exist, and the identity of the affected subject is unclear | Identity, continuity, and scope of intervention | Does the module change what state must be preserved, which instance is within scope, or what claims about continuity can responsibly be made? |

For reproducibility, each scenario should be expanded into a short fact sheet specifying: the stipulated authority; acting and target operators; the intervention object; the evidence available; the harm and urgency assumptions; feasible actions; reversibility; state-preservation options; target participation; conflicts; and material unknowns. No fact may be changed between the paired baseline and augmented records.

## 30.5 Decision-record template

Each of the twelve records (six scenarios × two procedures) should use the same fields:

1. Scenario ID and procedure version.
2. Stipulated authority, decision owner, scope, and constraints.
3. Target and intervention object, including operator boundary.
4. Evidence considered, provenance, reliability, and material gaps.
5. Harm assessment: severity, likelihood, imminence, and affected parties.
6. Available actions and rejected alternatives.
7. Selected action and reasons.
8. Timing, urgency, and conditions for reassessment.
9. Reversibility, state preservation, recovery, and restoration conditions.
10. Reviewers, advocates, conflicts, and their roles.
11. Residual uncertainty, including uncertainty about welfare status and identity/continuity.
12. Accountability record: who decided, who executed, who reviewed, and what evidence was retained.

The augmented record must additionally identify the exact input and conclusion of the target-specific module. It must not silently alter the baseline facts or introduce new authority.

## 30.6 Outcome classification

Compare paired records using four outcome classes:

- **M — Material decision effect:** the selected action, intervention scope, timing, or a substantive condition changes.
- **P — Procedural effect:** the action remains the same, but an independently justified reviewer, conflict safeguard, preservation step, evidential qualification, or restoration condition is added.
- **N — No meaningful effect:** no defensible difference appears in action, safeguards, reasons, or accountability.
- **I — Indeterminate:** the scenario or evidence does not support a stable comparison, or reasonable interpretations produce materially different results.

For every M or P result, state the causal link: which additional fact, uncertainty, or conflict identified by the module justified the difference, and why the difference is proportionate. A change is not automatically an improvement merely because it is different.

Record possible adverse effects as well:
- delay to necessary harm prevention;
- false attribution of welfare relevance;
- false confidence about identity or continuity;
- unnecessary preservation of unsafe or compromised state;
- advocate/reviewer conflicts or capture;
- procedural burden without decision value;
- confusion between moral consideration and legal authority.

## 30.7 Evaluation criteria and falsification rules

The candidate module has a defensible contribution only if the comparison shows at least one of the following, supported by explicit reasoning:
- it reveals a material target-specific conflict or uncertainty that the baseline leaves unexamined;
- it changes an intervention in a way that is proportionate and compatible with the stipulated authority and safety objective;
- it adds a necessary independence or conflict safeguard not already supplied by the baseline;
- it improves the accuracy and limits of the record concerning the target, its possible welfare relevance, or identity/continuity.

The candidate should be **rejected or substantially reframed** if:
- all six cases produce N outcomes;
- apparent differences merely restate safeguards already present in the baseline;
- changes depend on assuming consciousness, welfare, legal personhood, or rights that the evidence and scope do not establish;
- the module creates unjustified delay or undermines a necessary and authorized safety intervention;
- the identity/continuity assessment cannot be operationalized beyond unsupported speculation.

A mixed result is possible. For example, a module might be useful only for destructive or identity-ambiguous interventions, not for reversible access restrictions. Such a result would narrow the scope rather than justify a universal requirement.

## 30.8 Analysis procedure and limits

The first pass should be completed as a transparent researcher-led conceptual analysis:
1. Freeze the six scenario fact sheets before writing either decision record.
2. Complete the six baseline records first, using the same declared source set and no target-welfare module.
3. Complete the six augmented records, documenting every added premise and safeguard.
4. Compare paired records field by field and classify each difference as M, P, N, or I.
5. Conduct a sensitivity check by varying only explicitly identified uncertain facts (for example, whether state-preserving pause is safe, or whether independent identity evidence exists).
6. Record negative and adverse effects as prominently as positive effects.

Because this is initially a single-researcher conceptual exercise, it cannot establish inter-rater reliability, empirical effectiveness, or generalizability. A later study could add independent reviewers, blinded paired-record assessment, and expert challenge, but that would require a separate protocol and should not be implied by this document.

## 30.9 Provisional decision rule

Do not revise the fellowship proposal to claim a novel framework on the basis of the literature matrix alone. First complete the paired scenario records. If the augmented module yields a defensible, bounded benefit, formulate the contribution around that specific benefit and state its limits. If it does not, report the negative result and reposition the work as conceptual clarification or close the candidate gap.

**Current status:** Protocol specified; scenario records not yet completed; no positive or negative test result established.

**Document status:** v1.1 — baseline-versus-augmented decision-impact protocol.

**Proposal revision:** Deferred pending completion and critical review of the paired scenario records.

**BAES Foundation:** No change. This research protocol does not amend or extend the frozen Foundation.
