.. raw:: latex
 
   \pagestyle{plain}
   \thispagestyle{plain}
 
.. _wg-charter:
 
FG-TIDA WG3: Agent Discovery and Cross-Border Trust (ADXT)
==========================================================
 
Charter Information
-------------------
 
.. list-table::
   :header-rows: 0
   :widths: 30 70
 
   * - **Charter version**
     - 0.3 (proposed)
 
   * - **Date**
     - 2026-12-08
 
   * - **Status**
     - Draft
 
.. _1-group-information:
 
1. Group Information
--------------------
 
.. list-table::
   :header-rows: 1
   :widths: 30 70
 
   * - Field
     - Content
 
   * - Working group name and acronym
     - Agent Discovery and Cross-Border Trust (ADXT); name to be confirmed by the co-chairs
 
   * - FG-TIDA theme(s) covered
     - FG-TIDA/themes#45 and FG-TIDA/themes#2, with any further themes grouped into this working group by the FG-TIDA management; ToR clause 4.2 and Annex A.1.1, A.1.3, A.1.8, A.2.2, A.3.2
 
   * - Chair(s) / co-chairs
     - Nic Williams, approved at the first FG-TIDA meeting (Paris, 2026-12-01); [Co-chair]
 
   * - Co-proposers
     - Jaedoo Kim (PAX S&T); Juhan Saar (Lumenise Koda); Victor Davidenko (Scarp Protocol Inc.); Jewel Darlington (Solutions by Jewel), for the invalidation part of deliverable 3. As stated on FG-TIDA/themes#62 or in the Paris meeting chat; to be confirmed by the co-chairs
 
   * - Editor(s) of the main deliverables
     - To be agreed by the working group
 
   * - Mailing list
     - Moderated list, to be created by the FG-TIDA Secretariat
 
   * - Repository and issue tracker
     - `Charter repository <https://github.com/fg-tida-wg-3/wg3-adxt-charter>`_; `issue tracker <https://github.com/fg-tida-wg-3/wg3-adxt-charter/issues>`_
 
   * - Charter status and version
     - Draft, version 0.3 (proposed)
 
.. _2-background-and-problem-statement:
 
2. Background and Problem Statement
-----------------------------------
 
Finding an agent is the easy part. Knowing whose agent it is, and whether that is still true, is not.
 
A bank, a hospital or a customs office that wants to use an agent has to answer two questions: where is it, and does it act for the organization it names? Today a search hit, a catalog listing or a cached agent card is routinely accepted as the answer to both. It answers the first, sometimes. It does not answer the second at all. A lookalike listing costs an attacker very little; trusting one can cost the relying party a payment, a patient record or a border decision.
 
Crossing a border makes this worse. The relying party and the agent's operator answer to different regulators and accept different credential issuers, and nothing today says which evidence a discovered agent should point to, who may issue it, or how stale it is allowed to be after revocation.
 
The common answer is a registry. A registry helps, but a single one also decides who gets found: it can delist an agent, rank it down or simply go away, and the organization behind that agent becomes unreachable through no fault of its own. A federated model with no single point of control keeps the benefits of registration without handing any one operator that power.
 
Discovery is not a new problem in FG-TIDA. Two themes are built around it (#2, #45), roughly sixteen others depend on it, and so do five submitted use cases (fg-tida-wg0/use-cases#26, #27, #37, #52, #60). Pieces exist elsewhere. IETF DAWN is standardizing how to connect to an agent once you know where it is, and several ecosystems publish agent descriptions. None of them ties a discovery result to identity, registration and status evidence that a relying party in another jurisdiction can check. That gap is what this working group is for.
 
.. _3-goals:
 
3. Goals
--------
 
-  The working group will describe requirements for discovering agents and verifying who operates them, derived from use cases submitted to FG-TIDA.
-  The working group will describe, in protocol-neutral terms, the evidence a discovery record points to and the requirements that evidence must meet. It will describe requirements, not encodings or protocols.
-  The working group will describe requirements for recognizing that evidence across jurisdictions.
-  The working group will describe gaps between those requirements and existing discovery work.
-  The working group will recommend principles for discovery that does not depend on any single registry.
 
.. _4-scope-and-non-goals:
 
4. Scope and Non-Goals
----------------------
 
In Scope
~~~~~~~~
 
-  Subject-first discovery: finding a principal, then the agents it publishes per business function, without a new user-facing identifier or a global agent registry.
-  Minimum semantic description attributes, and the rule that match quality is not proof of identity, registration or control.
-  Federated registration roles (governance authority, registrar, discovery provider) and the content of registration evidence.
-  Binding identifier, metadata, endpoint, evidence and status to one subject, independent of identifier scheme.
-  Issuer acceptance, revocation and freshness rules for cross-border recognition.
-  Reaching and verifying a known agent when any one registry is unavailable or hostile.
 
.. _out-of-scope--non-goals:
 
Out of Scope / Non-Goals
~~~~~~~~~~~~~~~~~~~~~~~~
 
-  The working group will not define encodings, schemas, wire formats or protocols. Agentic AI protocols are outside the FG-TIDA ToR (clause 2); connection-level discovery is addressed by IETF DAWN.
-  Use cases and terminology are addressed by FG-TIDA WG0. This working group takes submitted use cases as input and proposes new terms to WG0.
-  Identity schemes for agents whose composition changes, and enforcement decisions on agent actions, are addressed by FG-TIDA WG2.
-  Identity issuance and lifecycle in general are addressed by ITU-T X.1285 and related SG17 work. This working group addresses only the pointer and binding a discovery record carries to identity evidence.
-  Remote attestation mechanisms are addressed by FG-TIDA WG1.
-  The provenance and standing of the authority behind an agent is addressed by the work under FG-TIDA/themes#5.
-  Whether a connection between parties should exist and remain in force is addressed by the work under FG-TIDA/themes#29.
-  Trust-state registries are addressed by the work under FG-TIDA/themes#59 and #61.
-  Agent risk information and configuration fingerprints are addressed by the work under FG-TIDA/themes#47 and #49. Discovery records may reference them.
 
.. _5-programme-of-work-and-deliverables:
 
5. Programme of Work and Deliverables
-------------------------------------
 
.. list-table::
   :header-rows: 1
   :widths: 6 29 43 22
 
   * - #
     - Deliverable
     - Short description
     - Input documents
 
   * - 1
     - Agent discovery: requirements (technical report)
     - Requirements for finding and verifying agents, derived from submitted use cases.
     - fg-tida-wg0/use-cases#26, #37, #52, #82, #83, #84; FG-TIDA/themes#45, #10, #19, #53
 
   * - 2
     - Discovery evidence: requirements and analysis (technical report)
     - The identity, credential, registration and status evidence a discovered agent's record points to, and the requirements it must meet, described independently of any encoding or protocol.
     - fg-tida-wg0/use-cases#26, #27, #32, #38, #39, #52, #60; FG-TIDA/themes#29, #5, #4, #39, #44; FG-TIDA-INCUBATION-003; FG-TIDA-INCUBATION-004
 
   * - 3
     - Cross-border recognition: requirements (technical report)
     - Issuer acceptance, revocation and freshness across jurisdictions (ToR A.3.2).
     - fg-tida-wg0/use-cases#33, #37, #52; FG-TIDA/themes#8, #29, #5; FG-TIDA-INCUBATION-003; FG-TIDA-INCUBATION-004
 
   * - 4
     - Gap analysis of existing discovery work (technical report)
     - Deliverables 1 to 3 compared with IETF DAWN, A2A agent cards and DID methods.
     - FG-TIDA/themes#2, #4, #10; external specifications
 
.. _6-milestones:
 
6. Milestones
-------------
 
.. list-table::
   :header-rows: 1
   :widths: 30 70
 
   * - Target date
     - Milestone
 
   * - First FG-TIDA meeting, Paris (2026-11)
     - Charter presented; outline of deliverable 1 available in the repository.
 
   * - Second FG-TIDA meeting, Geneva (2027-01)
     - First draft of deliverable 1; outlines of deliverables 2 and 3.
 
   * - Third FG-TIDA meeting (2027)
     - Deliverable 1 agreed by the working group; first drafts of deliverables 2, 3 and 4.
 
   * - Fourth FG-TIDA meeting (2027)
     - Deliverables 2 and 3 agreed by the working group and submitted to the FG-TIDA plenary.
 
   * - Final FG-TIDA meeting
     - Deliverable 4 agreed and submitted to the FG-TIDA plenary.
 
.. _7-coordination-dependencies-and-liaisons:
 
7. Coordination, Dependencies and Liaisons
------------------------------------------
 
.. list-table::
   :header-rows: 1
   :widths: 30 70
 
   * - Group / Organization
     - Coordination or dependency
 
   * - FG-TIDA WG0
     - Source of use cases and terminology; receives proposed terms, including alignment with "Agentic Resource Discovery" (FG-TIDA/themes#51, #52).
 
   * - FG-TIDA WG1
     - Attestation evidence that a discovery record may reference.
 
   * - FG-TIDA WG2
     - Design-invariant identity that a discovery record may reference; WG2 consumes verified discovery results.
 
   * - Governance Anchors and Cross-Border Recognition group (FG-TIDA-INCUBATION-011)
     - Who may issue each kind of fact, and how recognition between jurisdictions is governed. WG3 states the acceptance rules a relying party applies to discovery evidence, and its issuer-acceptance rules can reference that group's recognition framework.
 
   * - Work under FG-TIDA/themes#5 and #29
     - Authority behind an agent, and whether a connection should exist.
 
   * - Work under FG-TIDA/themes#59 and #61
     - Registry and ReferenceRecord definitions referenced by deliverable 2.
 
   * - ITU-T SG17
     - Parent group; X.1285 identity work, complemented without duplication. The deliverables define no data model, terminology or protocol; deliverable 2 is offered as input to Question 10/17's work on agentic AI identity, including X.aiidm and X.gaiv.
 
   * - IETF DAWN
     - Input to deliverable 4. DAWN's charter names FG-TIDA as a coordination body; no liaison established.
 
.. _8-working-methods:
 
8. Working Methods
------------------
 
Each deliverable will be tracked in its own issue in the working group repository. Input issues in FG-TIDA/themes and fg-tida-wg0/use-cases will be cross-linked, not duplicated. Virtual interim calls will be held between plenary meetings. Contributions folded into a deliverable will remain attributed at clause level.
 
.. _9-security-and-privacy-considerations:
 
9. Security and Privacy Considerations
--------------------------------------
 
A discovery result is a hint, never an authorization. The deliverables must keep locating an agent separate from trusting it, so a lookalike listing cannot pass itself off as a principal. An agent that makes first contact without having been discovered is treated the same way: its declaration of who it is and whom it acts for is a discovery result, a hint, never an authorization. They must also assume the discovery service is not neutral: any single operator can delist, rank down or quietly omit an agent.
 
Privacy cuts both ways. Published metadata exposes the publisher, revealing business relationships and enabling profiling, and discovery services hold trust information about every agent they list (FG-TIDA/themes#19). The lookup exposes the requester, because what you search for says what you intend to do. The deliverables must limit what is exposed on both sides, and to whom.
 
.. _10-success-criteria-and-conclusion:
 
10. Success Criteria and Conclusion
-----------------------------------
 
The working group will have completed its chartered work when deliverables 1 to 4 have been submitted to the FG-TIDA plenary.
 
Following completion, the deliverables may be offered as input to ITU-T Study Groups, in particular SG17, and to IETF DAWN, as decided by the Focus Group. The measure of success is a relying party in one jurisdiction that can find an agent operated in another and know whose it is, without asking any single registry for permission.
 
.. _11-revision-history:
 
11. Revision History
--------------------
 
.. list-table::
   :header-rows: 1
   :widths: 15 20 65
 
   * - Version
     - Date
     - Change
 
   * - 0.1
     - 2026-11-15
     - First draft
 
   * - 0.2
     - 2026-11-16
     - Aligned with WG1/WG2 charters; deliverables as technical reports; use cases and terminology deferred to WG0
 
   * - 0.3 (proposed)
     - 2026-12-08
     - Proposed from FG-TIDA/themes#62 and the Paris meeting, for the co-chairs' approval: co-chair and co-proposers; further inputs to deliverables 1 to 3; ToR Annex A.2.2; coordination with the Governance Anchors and Cross-Border Recognition group and with SG17 Question 10; first contact in section 9
 
