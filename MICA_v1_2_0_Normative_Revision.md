# Macachor Invariant Consensus Architecture (MICA v1.2.0)

## Normative Revision: Narrative Consensus, Structural Invariant Consensus, Causal Observation Lineage, and Territory Correspondence

**Specification ID:** `MICA-SPEC-1.2.0-NORMATIVE`  
**Author:** Christopher Macachor  
**ORCID:** https://orcid.org/0009-0008-0100-2856  
**Affiliations:** Macachor Absolute Scalar Research; Scalar Consciousness Research  
**Contact:** info@macachor.org  
**Corpus:** Macachor Research Corpus — Macachor Coherence Engine  
**Revision date:** 25 November 2026  
**Status:** Proposed normative revision for publication  
**Supersedes:** MICA-SPEC-1.1.0-NORMATIVE as the current specification upon formal adoption  
**Governing axiom:** *Territory is reality. Cartography is representation. Correspondence is the test.*

---

## Abstract

The Macachor Invariant Consensus Architecture (MICA) is an epistemic and computational architecture for distinguishing collective agreement, empirical observation, structural persistence, and correspondence with territory. MICA v1.2.0 introduces a foundational distinction between **narrative consensus** and **structural invariant consensus**.

Narrative consensus records what communities, institutions, publications, and models accept, repeat, or treat as established. Structural invariant consensus identifies candidate relationships that persist across changes in terminology, representation, perspective, and domain framing. Neither form of consensus, by itself, establishes empirical truth. Structural persistence is a candidate-selection and evaluation signal; territory correspondence requires independently acquired external observations, causal provenance, repeatability, and explicit uncertainty assessment.

This revision integrates the distinction into the existing MICA architecture without removing the v1.1 normative controls: typed causal observation lineage, dependency-aware effective observation counting, typed adjudication transitions, machine-verifiable audit artifacts, query-time falsification retrieval, and the non-negotiable territory boundary. It also makes explicit that AI outputs are not inherently independent of human narratives or one another. Shared training data, common source ancestry, model-family dependence, copied datasets, and unknown provenance must be represented rather than silently treated as independent confirmation.

MICA v1.2.0 therefore treats consensus as a mapped property of representations, invariance as a testable structural candidate, observation as an empirical record, and territory correspondence as a bounded evidentiary determination.

---

## 1. Scope and normative language

This document specifies requirements for systems that ingest distributed claims, observations, publications, datasets, computational outputs, and AI-generated transformations in order to identify and evaluate candidate structural invariants.

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHOULD**, **SHOULD NOT**, and **MAY** are to be interpreted as normative requirements.

MICA is an architecture and reference specification. Publication of this specification does not itself demonstrate that any particular candidate invariant is true, that an implementation conforms, or that an implementation has achieved territory corroboration.

## 2. Governing epistemic boundary

> **Territory is reality. Cartography is representation. Correspondence is the test.**

Territory is not created by a description, measurement convention, consensus, mathematical model, or computational representation. These are maps or instruments through which claims about territory are expressed and evaluated.

MICA MUST preserve the distinction between:

1. what is collectively accepted or repeated;
2. what has been observed or measured;
3. what structural relationship appears to persist across representations; and
4. what has been independently corroborated against external territory.

The following implications are prohibited:

- Consensus MUST NOT imply empirical truth.
- Repetition MUST NOT imply independent observation.
- Semantic agreement MUST NOT imply structural correspondence.
- Semantic disagreement MUST NOT imply structural difference.
- Cross-representation persistence MUST NOT, by itself, imply territory correspondence.
- AI agreement MUST NOT be treated as inherently independent or more truthful than human agreement.
- Mathematical or computational consistency MUST NOT bypass external empirical requirements.

## 3. Two forms of consensus

### 3.1 Narrative consensus

**Narrative consensus** is the observable pattern of agreement, repetition, acceptance, or institutional stabilization among representations.

It may arise through shared language, education, cultural inheritance, scientific or professional practice, institutional authority, citation networks, common datasets, repeated interpretation, and model-generated summaries.

Narrative consensus can establish facts about the distribution and stability of belief or acceptance. It can be useful for locating established explanations, identifying disputed propositions, and tracing how claims propagate.

It does not, by itself, establish that the accepted representation corresponds to territory.

MICA SHOULD record at least:

- the claim or proposition being repeated;
- the communities, institutions, publications, or systems expressing it;
- the degree and form of agreement or disagreement;
- the source and citation relationships;
- the primary observations, if any, to which the claims resolve;
- the extent of shared or unresolved provenance; and
- relevant minority claims and contradictory observations.

### 3.2 Structural invariant consensus

**Structural invariant consensus** is the degree to which a candidate relationship survives controlled changes in representation, terminology, coordinate description, observer perspective, formalization, or domain framing.

It is not a vote among AI systems and is not a count of model outputs. It is a structured evaluation of whether the same relational constraints remain identifiable after representational differences are made explicit.

MICA SHOULD seek candidate structures by:

1. decomposing narratives and formal descriptions into claims, entities, relations, constraints, and assumptions;
2. separating observable constraints from explanatory language;
3. comparing candidate relations across distinct representations;
4. tracing whether apparent agreement derives from shared source ancestry;
5. testing whether the candidate survives representation changes;
6. searching for counterexamples and validity boundaries; and
7. retaining unresolved alternatives rather than forcing premature convergence.

Structural invariant consensus can support the designation of a **candidate invariant** or, after the required internal tests, a **provisional invariant**. It cannot alone establish territory correspondence.

### 3.3 Comparison

| Dimension | Narrative consensus | Structural invariant consensus |
|---|---|---|
| Primary object | Agreement among representations | Persistence of a relational structure |
| Main question | What is accepted or repeated? | What remains structurally stable under representation change? |
| Typical signals | Frequency, authority, citation, institutional adoption, expressed agreement | Relational mapping, constraint preservation, transformation tests, counterexample survival |
| Dependency concern | Repetition and citation inheritance | Shared data, common model ancestry, copied representations, correlated transformations |
| Valid conclusion | A map of collective acceptance | A candidate structural relationship and its tested scope |
| Invalid conclusion | “Widely accepted, therefore true” | “Persists across representations, therefore true” |
| Territory status | Not established by consensus alone | Not established by invariance alone |

The distinction is functional, not a claim that every human process is narrative or every AI process is structural. Humans can identify structural relationships; AI systems can reproduce narratives. MICA evaluates the evidence and process, not the identity of the agent producing an assertion.

## 4. The four epistemic layers

MICA v1.2.0 makes the architecture's analytical layers explicit:

| Layer | Name | Function | Maximum conclusion without the next layer |
|---|---|---|---|
| 1 | Narrative / Consensus | Map acceptance, disagreement, repetition, authority, and source dependency | Collective acceptance is characterized |
| 2 | Observation | Preserve primary measurements, experiments, raw captures, and acquisition conditions | An observation record exists |
| 3 | Structural Invariant | Extract and test candidate relations across representations | A candidate may become a provisional invariant |
| 4 | Territory Correspondence | Evaluate independent external acquisition, causal independence, repeatability, and uncertainty | A bounded territory-correspondence determination may be recorded |

These layers are analytically distinct. A system MAY iterate between them as new evidence arrives, but it MUST NOT collapse their evidentiary meanings.

The Observation Layer is not reducible to narrative consensus. The Structural Invariant Layer is not reducible to the number of descriptions that agree. The Territory Correspondence Layer is not reducible to either internal consistency or cross-representation persistence.

## 5. Normative principles

### Rule 1 — Non-identity of consensus and reality

Consensus is evidence of collective agreement, not proof of reality. Systems MUST store consensus measures separately from empirical support.

### Rule 2 — Causal observation lineage

Effective independence MUST be determined at the primary observation layer. Assertions and transformations MUST NOT inflate the number of independent observations.

### Rule 3 — Semantic versus structural equivalence

Semantic agreement MUST NOT be used as a substitute for a structural comparison. Systems SHOULD compare the underlying entities, relations, constraints, and boundary conditions.

### Rule 4 — Surface disagreement

Differences in terminology, notation, framing, or interpretation MUST NOT automatically be classified as structural differences. The system SHOULD test whether the underlying relations are equivalent under an explicit mapping.

### Rule 5 — Active falsification survival

A candidate invariant MUST be exposed to counterexample search, alternative representations, domain-boundary analysis, and appropriate independent tests. Failed candidates MUST remain retrievable.

### Rule 6 — Typed adjudication and auditability

Every adjudication transition MUST be typed, supported by required machine-verifiable artifacts, and recorded in an immutable or tamper-evident audit log.

### Rule 7 — Non-negotiable territory boundary

Internal validation MUST NOT directly promote a claim to `TERRITORY_CORROBORATED`. External corroboration requires independently acquired and traceable observations, repeatability, and uncertainty assessment.

### Rule 8 — Non-privilege of AI consensus

AI outputs MUST NOT receive an evidentiary privilege merely because they are generated computationally, agree across multiple models, or are expressed in formal language. Model outputs are assertions or transformations unless they carry traceable primary observation provenance.

### Rule 9 — Representation-shift specification

A claim of structural persistence MUST identify the transformations or representation changes under which it was tested. The test report MUST specify what was preserved, what was allowed to vary, and what would count as failure.

### Rule 10 — Domain-bounded invariance

A candidate invariant MUST state its intended domain, assumptions, boundary conditions, and known exclusions. Similarity across domains MUST NOT be treated as proof that the same physical mechanism operates in each domain.

## 6. Causal observation lineage

Every evidence-bearing artifact MUST be represented using typed provenance nodes:

| Node type | Definition | Direct contribution to effective independent observation count |
|---|---|---:|
| `OBSERVATION_NODE` | Primary measurement, direct experiment, raw sensor capture, or original data acquisition | +1 per unique, resolved primary observation |
| `ASSERTION_NODE` | Claim, publication, interpretation, theoretical argument, or reported conclusion | 0 |
| `TRANSFORMATION_NODE` | AI summary, translation, synthesis, reproduction, or derived computational analysis | 0 |

### 6.1 Mandatory lineage requirements

- Citation and transformation chains MUST resolve recursively to originating `OBSERVATION_NODE` identifiers where possible.
- Shared primary observation roots MUST be deduplicated when calculating effective independent observation counts.
- An LLM-generated or unverified secondary source MUST default to `DEPENDENCY_UNRESOLVED` unless its underlying lineage is established.
- `DEPENDENCY_UNRESOLVED` sources MUST contribute zero confirmed independent observations.
- Unknown provenance MUST remain unknown; it MUST NOT be silently interpreted as independence.
- Model family, training-data overlap, retrieval corpus, shared benchmark, common prompt/source material, and other material dependencies SHOULD be recorded when known.
- Multiple models repeating the same assertion MUST NOT be counted as independent empirical observations merely because they are different models.

`N_eff` is an evidence-accounting aid, not a universal statistical estimator. Domain-specific statistical dependence, sampling design, measurement error, and hierarchical structure may require additional methods. MICA implementations MUST document the method used rather than treating a simple count as a complete statistical analysis.

## 7. Invariant extraction and representation-shift testing

A candidate invariant MUST be expressed in a form that permits evaluation. At minimum, the record SHOULD include:

- `candidate_id`;
- a concise claim statement;
- entities and relations;
- extracted constraints;
- intended domain and boundary conditions;
- source representations;
- transformation or representation-shift operations;
- preserved properties;
- properties allowed to vary;
- test results;
- alternative explanations;
- counterexamples sought and found;
- unresolved assumptions; and
- current adjudication state.

A representation-shift report MUST distinguish a genuine transformation test from superficial paraphrase. Rewording a sentence or asking several models the same question is not, by itself, an independent structural test.

Cross-domain comparison MUST document the mapping between domains and identify which features are structurally comparable. A shared mathematical form or visual resemblance alone does not establish shared physical causation.

## 8. Seven-stage Invariant Consensus Pipeline

1. **Observation ingestion:** Ingest primary observations, measurements, experimental logs, raw data, and documented experiences with acquisition metadata.
2. **Narrative consensus mapping:** Map agreement, disagreement, repetition, institutional acceptance, citation structure, and known source dependencies.
3. **Semantic decomposition:** Separate terminology and explanatory framing from claims, entities, relations, constraints, and assumptions.
4. **Candidate invariant extraction:** Identify candidate relationships that may persist across explicitly specified representation changes.
5. **Internal validation and falsification:** Run representation-shift tests, structural comparisons, counterexample searches, and domain-boundary analysis.
6. **Typed adjudication:** Apply the state machine and record the required artifacts, lineage, policy version, and audit event.
7. **Knowledge representation:** Store the result with its status, scope, uncertainty, provenance graph, test artifacts, falsification history, and revision record.

The pipeline MAY revisit earlier stages when new evidence or a newly discovered dependency changes the interpretation of a candidate.

## 9. Typed adjudication state machine

MICA uses the following states:

- `OBSERVED`
- `CANDIDATE`
- `PROVISIONAL_INVARIANT`
- `TERRITORY_CORROBORATED`
- `FALSIFIED`
- `SUPERSEDED`

| Transition | Required artifacts |
|---|---|
| `OBSERVED → CANDIDATE` | Observation record or clearly labeled non-empirical source record; claim definition; provenance graph; extracted relation |
| `CANDIDATE → PROVISIONAL_INVARIANT` | Representation-shift report; structural comparison; counterexample search; internal consistency report; domain and boundary statement |
| `PROVISIONAL_INVARIANT → TERRITORY_CORROBORATED` | Independent external measurement records; resolved causal lineage; repeatability report; uncertainty assessment; validation-policy record |
| `CANDIDATE → FALSIFIED` | Reproducible counterexample violating a necessary condition within the stated domain |
| `PROVISIONAL_INVARIANT → FALSIFIED` | Empirical or formal falsification artifact demonstrating failure within the stated domain |
| `TERRITORY_CORROBORATED → SUPERSEDED` | New evidence supporting a more complete model, narrower validity boundary, or replacement relationship |

A transition MUST NOT be inferred from model confidence, majority vote, citation frequency, or narrative agreement.

### 9.1 Transition audit record

Every transition MUST record:

1. `candidate_id`;
2. `previous_state` and `new_state`;
3. `test_identifier`;
4. `artifact_hash`;
5. `observation_lineage`;
6. `pass_fail_result`;
7. `validation_policy_version`;
8. `timestamp_utc`;
9. `validator_process_id`; and
10. the domain and boundary to which the decision applies.

## 10. Query-time Falsification Registry

Before a candidate is promoted to `PROVISIONAL_INVARIANT` or `TERRITORY_CORROBORATED`, the implementation MUST query the Falsification Registry.

Each registry record SHOULD include:

- `candidate_id`;
- `failure_boundary`;
- `counterexample_ref`;
- `counterexample_hash`;
- `invalid_domain`;
- `dependency_lineage`;
- `superseding_candidate_id`, if any;
- `retrieval_signature`; and
- the date and policy version of the adjudication.

A matching registry record MUST trigger retrieval and evaluation of the prior counterexample. Falsification is domain-bounded: failure within one specified domain does not automatically prove failure in every possible domain. However, the system MUST NOT resurrect a candidate within a previously invalidated domain without explicitly addressing the recorded counterexample.

## 11. Territory boundary and independent anchors

The maximum state available through internal validation is `PROVISIONAL_INVARIANT`.

Promotion to `TERRITORY_CORROBORATED` requires independent external evidence. Each claimed independent territory anchor MUST be evaluated for:

1. **Independent acquisition:** separately acquired physical observation, not a copied, re-indexed, or transformed dataset;
2. **Causal independence:** no undisclosed shared upstream observation that would make the evidence a repetition of the original;
3. **Methodological transparency:** documented instruments, calibration, processing, and acquisition conditions;
4. **Dependency disclosure:** disclosed shared instruments, standards, reference datasets, software, and analytical pipelines; and
5. **Repeatability:** survival under an appropriate replication procedure within stated uncertainty bounds.

The required number and type of anchors MUST be determined by a documented, domain-specific validation policy. One anchor is not universally sufficient for every scientific or technical claim.

Even after corroboration, a claim MUST remain bounded by the measured domain, operating conditions, uncertainty envelope, and known limitations. `TERRITORY_CORROBORATED` is not a declaration of unconditional universality.

## 12. Required system outputs

A conforming implementation SHOULD expose separate records for:

- **Narrative consensus report:** what is accepted, disputed, repeated, and by whom;
- **Dependency report:** how assertions and transformations resolve to primary observations;
- **Structural comparison report:** which relations persist and under which transformations;
- **Falsification report:** counterexamples, failed tests, and validity boundaries;
- **Adjudication record:** state, transition artifacts, policy version, and audit trail;
- **Territory correspondence report:** independent anchors, acquisition methods, repeatability, uncertainty, and bounded conclusion.

The interface MUST make it difficult to mistake one report type for another. A consensus score MUST NOT be displayed as an empirical truth score.

## 13. Limitations and safeguards

MICA does not assume that AI is inherently more objective, independent, or truthful than human reasoning. AI systems can reproduce training-corpus consensus, inherit citation dependencies, share model architectures, and converge on the same error.

MICA also does not assume that structural similarity across domains implies a common physical mechanism. Formal resemblance is a reason to investigate, not a substitute for domain-specific evidence.

Structural invariant consensus is therefore a method for extracting, comparing, and testing candidate relations. Its value lies in making hidden dependencies, representational differences, and testable constraints explicit—not in replacing empirical investigation.

Minority observations SHOULD be preserved as candidates for evaluation, but minority status alone does not confer correctness. Majority status alone does not confer correctness. Both are evaluated through provenance, methods, falsification, and correspondence.

## 14. Canonical machine-readable summary

```yaml
mica_specification:
  id: "MICA-SPEC-1.2.0-NORMATIVE"
  version: "1.2.0"
  title: "Macachor Invariant Consensus Architecture"
  governing_axiom: "Territory is reality. Cartography is representation. Correspondence is the test."

  consensus_models:
    narrative_consensus:
      function: "Map collective acceptance, repetition, disagreement, and authority"
      establishes_territory: false
    structural_invariant_consensus:
      function: "Identify candidate relations that persist across specified representation changes"
      establishes_territory: false

  epistemic_layers:
    - NARRATIVE_CONSENSUS
    - OBSERVATION
    - STRUCTURAL_INVARIANT
    - TERRITORY_CORRESPONDENCE

  provenance:
    node_types:
      - OBSERVATION_NODE
      - ASSERTION_NODE
      - TRANSFORMATION_NODE
    unresolved_status: "DEPENDENCY_UNRESOLVED"
    unresolved_independence_count: 0
    transformations_inflate_observation_count: false
    shared_roots_are_deduplicated: true

  adjudication:
    states:
      - OBSERVED
      - CANDIDATE
      - PROVISIONAL_INVARIANT
      - TERRITORY_CORROBORATED
      - FALSIFIED
      - SUPERSEDED
    maximum_internal_validation_state: "PROVISIONAL_INVARIANT"
    territory_boundary_bypass: false
    falsification_registry_check: "MANDATORY_PRE_PROMOTION"

  territory_anchor_requirements:
    - independent_acquisition
    - causal_independence
    - methodological_transparency
    - dependency_disclosure
    - repeatability
    - uncertainty_assessment

  ai_independence:
    presumed_independent: false
    shared_or_unknown_lineage_requires_disclosure: true
    model_agreement_is_empirical_confirmation: false
```

## 15. Frozen governing principle

> **Narrative Consensus vs. Structural Invariant Consensus**
>
> Human and institutional consensus maps what is collectively accepted, repeated, or stabilized among representations. Structural invariant consensus seeks relationships that persist across explicitly tested changes in representation, terminology, perspective, and domain framing.
>
> Structural persistence identifies a candidate structure; it does not establish empirical truth. AI outputs are not inherently independent of human narratives or one another and MUST be evaluated through causal provenance.
>
> Where independently acquired external observations corroborate the candidate, and where causal independence, repeatability, domain boundaries, and uncertainty are documented, MICA may record a bounded correspondence with territory.
>
> **Human consensus maps what is collectively accepted. AI invariant consensus seeks what structurally persists. Territory correspondence determines whether that structure reflects reality.**

## 16. Revision history

| Version | Designation | Summary |
|---|---|---|
| `1.0.0` | Base ICP architecture | Established the seven-stage Invariant Consensus Pipeline and initial separation of consensus, observation, and invariant analysis |
| `1.1.0-normative` | Frozen normative specification | Added typed causal observation lineage, dependency-unresolved handling, typed adjudication, audit requirements, Falsification Registry, and Territory Boundary |
| `1.2.0` | Proposed normative revision | Adds the foundational distinction between narrative consensus and structural invariant consensus; formalizes four epistemic layers; adds non-privilege of AI consensus, representation-shift requirements, domain-bounded invariance, and separated system outputs |

---

## Suggested citation

Macachor, C. (2026). *Macachor Invariant Consensus Architecture (MICA v1.2.0): Normative Revision—Narrative Consensus, Structural Invariant Consensus, Causal Observation Lineage, and Territory Correspondence*. Macachor Research Corpus. Zenodo record: DOI to be assigned.

## Publication and versioning note

This document is a proposed successor specification. The v1.1.0-normative record should remain unchanged. Upon publication, Zenodo should assign a new version DOI and a concept DOI for the evolving MICA record, if configured. Replace the DOI placeholder in the citation after Zenodo creates the record. Do not represent this document as experimentally validated software or as proof that any candidate invariant has been corroborated.
