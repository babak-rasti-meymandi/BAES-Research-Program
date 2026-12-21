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
