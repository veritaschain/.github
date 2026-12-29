<p align="center">
  <img src="https://veritaschain.org/assets/img/logo.png" alt="VeritasChain Standards Organization (VSO)" width="180"/>
</p>

<h1 align="center">VeritasChain Standards Organization (VSO)</h1>

<p align="center">
  <strong>VAP / VCP — specifications and research tools for verifiable records</strong><br/>
  <em>"Verify, Don't Trust" — Encoding Trust in the Algorithmic Age</em>
</p>

<p align="center">
  <a href="https://veritaschain.org/vso/">About VSO</a> •
  <a href="https://github.com/veritaschain/vap-spec">VAP framework</a> •
  <a href="https://github.com/veritaschain/vcp-spec">VCP specification</a> •
  <a href="https://veritaschain.org/incidents/">Incident records</a> •
  <a href="https://veritaschain.org/certified/">Assessment information</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/VAP-v1.2_Draft_3-blue?style=flat-square" alt="VAP v1.2, Draft Specification (Draft 3)"/>
  <img src="https://img.shields.io/badge/VCP_spec-v1.2_GA-blue?style=flat-square" alt="VCP v1.2 specification GA; not a product certification"/>
  <img src="https://img.shields.io/badge/License-CC%20BY%204.0-green?style=flat-square" alt="License"/>
  <img src="https://img.shields.io/badge/Languages-EN%20|%20JA%20|%20ZH-orange?style=flat-square" alt="Languages"/>
</p>

---

## AI needs a Flight Recorder

**Would you spot a price change after an order was signed?**
[Compare three cases for one sample order](https://github.com/veritaschain/vcp-sdk/tree/main/examples/explorer-demo)
in the VeritasChain Protocol (VCP) demo. See how a changed price differs from a
missing trusted key. Even the intact batch is indeterminate
without external anchor evidence.

[Try the offline SDK](https://github.com/veritaschain/vcp-sdk) ·
[Open VCP Explorer](https://veritaschain.org/explorer/app/) ·
[Read the trading specification](https://github.com/veritaschain/vcp-spec)

Read the [VCP SDK installation and verification guide](https://veritaschain.org/vcp/sdk/)
for version details and the limits of offline checks.

Follow **@veritaschain** for new verification examples and open questions about
AI records. VSO publishes these first-party examples for evaluation.

## What VSO publishes

VSO is operated by VeritasChain Co., Ltd. It aims for vendor neutrality through
public procedures and conflict-of-interest management. It publishes two layers
of specification.

- **Verifiable AI Provenance Framework (VAP)** is a cross-domain metaframework
  that defines minimum requirements for cryptographically verifiable AI decision
  trails. It makes AI decision records auditable, attributable and, at anchor
  granularity, completeness-verifiable after the fact. It is post-hoc only: it
  does not prevent, block or intercept any AI behaviour, and it does not warrant
  that any recorded decision was correct, fair or safe.
- **VeritasChain Protocol (VCP)** is the finance profile of VAP: an open
  specification for tamper-evident, cryptographically verifiable audit trails in
  algorithmic and AI-driven trading systems. Within the VAP family, only VCP
  carries the designation "Protocol".

VAP has not been adopted by, and carries no standing within, the IETF,
ISO/IEC JTC 1/SC 42, ITU-T or any other established standards body.

---

## Status

Checked 26 December 2026. Publication and implementation are separate statuses;
publication is not independent validation or certification.

| Item | Confirmed public status |
| --- | --- |
| **VAP** | **v1.2.0, Draft Specification (Draft 3)**. See the [framework repository](https://github.com/veritaschain/vap-spec) and its [known issues](https://github.com/veritaschain/vap-spec/blob/main/spec/v1.2/README.md#known-issues-in-v12-informative). |
| **VCP** | Finance profile; **v1.2 specification GA; tag `v1.2.0`, 2026-10-09** (the 2026-07-06 GA declaration is historical). See the [canonical specification](https://github.com/veritaschain/vcp-spec) and its [known issues](https://github.com/veritaschain/vcp-spec/blob/main/spec/v1.2/README.md#known-issues-in-v12-informative). This does not establish production suitability of every implementation. |
| **CAP, CPP** | CAP v1.0 and CPP v1.4 are released profile specifications. CAP has published a draft mapping against VAP v1.2 Draft 3 with unresolved divergences; CPP's mapping is unpublished. Conformance with VAP v1.2 is not established for either. |
| **DAP, SMP** | Cross-cutting capabilities, published as **Working Drafts** in [`vap-spec/capabilities`](https://github.com/veritaschain/vap-spec/tree/main/capabilities). A Working Draft is published for technical discussion and is not for production conformance claims. Neither has an implementation or a conformance test suite. |
| **SDK interfaces and reference code** | The [archived SDK interface repository](https://github.com/veritaschain/vcp-sdk-spec) retains the historical v1.0 Release Candidate and informative VCP v1.1 materials. The [VCP v1.1 reference implementation](https://github.com/veritaschain/vcp-rta-reference) is published. An [offline core for VCP v1.2](https://github.com/veritaschain/vcp-sdk) (unreleased development source; package metadata `0.1.0`; first-party; Python, TypeScript, MQL5) is published on GitHub only. None of these is a certified SDK or a package-registry distribution. |
| **Explorer** | [API](https://github.com/veritaschain/vcp-explorer-api) and [GUI](https://github.com/veritaschain/vcp-explorer-gui) repositories are published; consult each repository's implementation status and setup instructions. |
| **VAP research implementation and its reproduction kit (24 October 2026)** | **Experimental and unadopted**. Kit `b1af0dc`; subject `c8ccf97`. Internal validation is recorded; **independent third-party reproduction has not been established**. |
| **VCP reproduction kit (16 December 2026)** | A [first-party kit](https://github.com/veritaschain/vcp-reproduction-kit), separate from the research kit above. It reruns the vcp-sdk tests and the LTEP-CA01 checks at pinned commits and includes a first-party verifier written without the SDK source. The kit is **not itself an independent reproduction**. As of 29 December 2026 VSO had received one [reproduction report](https://github.com/veritaschain/vcp-reproduction-kit/issues/2) for it, with matching counts from the reporter's own server; [it is not counted](https://github.com/veritaschain/vcp-reproduction-kit#reports-received) as an independent reproduction. |
| **LTEP research and the CA01 case** | **Unadopted research** on preserving evidence over time. The synthetic [LTEP-CA01 case](https://github.com/veritaschain/vap-spec/blob/main/experiments/ltep/ca01/README.md) has 71 first-party tests in eight files ([VSO's local run of 21 December 2026](https://github.com/veritaschain/vap-spec/blob/7c60fba81cdcd013349fae40d014bc5a900dc280/experiments/ltep/ca01/first-party-results.md#recheck-on-21-december-2026)), plus one standalone verifier and three case reviews recorded as external. These are **not counted** as external implementations or independent reproductions. |

VCP v1.1 and v1.2 alignment with VAP v1.2 is under review, and full conformance
has not been established.

---

## Disclosures

**Implementation.** The [implementation disclosure](https://github.com/veritaschain/vap-spec#implementation-status-mandatory-disclosure),
reviewed on 11 November 2026, retains the counts published on 25 October 2026:
zero external implementations and zero Evidence Packs accepted in proceedings.
The review date does not assert a newly measured global count. A
[note of 15 December 2026](https://github.com/veritaschain/vap-spec/blob/main/disclosures/2026-12-15-ca01-external-reviews.md)
records that the external contributions on the synthetic LTEP-CA01 case leave
both counts at zero, and that VSO reports no count of independent verifications.
The later reviews and the reproduction report in the
[entry of 29 December 2026](#open-questions-and-change-control) change neither
statement.

**Commercial claims — correction of 24 October 2026.** The earlier commercial
contract figure has not been substantiated by reconciliation with primary
records and is withdrawn from current public claims pending review. This does
not establish a count of zero. See the [dated correction](https://github.com/veritaschain/vap-spec/blob/main/disclosures/2026-10-24-commercial-contracts.md).
Commercial service activity is separate from external implementations,
independent validation and accepted Evidence Packs.

**Assessment.** Consult the [assessment program information](https://veritaschain.org/certified/),
[policies](https://veritaschain.org/vso/policies/) and [CAB registry](https://veritaschain.org/certified/cab/)
for current published information. No launch date is asserted here. The
[current VAP repository disclosure](https://github.com/veritaschain/vap-spec#what-this-repository-is--is-not)
explains that the listed CAB, VeritasChain Co., Ltd., operates VSO and is not
independent of the scheme owner. Specification publication, reference code and
internal research tests do not establish independent certification. VCP tier
requirements belong to the canonical VCP specification. Regulatory mappings are
explanatory material, not regulator endorsement or a guarantee of compliance.

---

## Open questions and change control

Both specifications publish what is known to be wrong or undecided. The only
adopted changes below are the two VCP decisions of 13 December 2026 and the VCP
decision of 27 December 2026, which issued errata notices only. Every other item
is unadopted.

| Specification | Where open items are recorded | Change path |
| --- | --- | --- |
| **VAP v1.2** | [Known issues](https://github.com/veritaschain/vap-spec/blob/main/spec/v1.2/README.md#known-issues-in-v12-informative); [CHANGE-002 preparation register](https://github.com/veritaschain/vap-spec/blob/main/proposals/CHANGE-002-CANDIDATES.md); [working draft for the next revision](https://github.com/veritaschain/vap-spec/blob/main/proposals/next-revision-working-draft/README.md) (unadopted, version unassigned) | The change path of VAP v1.2 §10.3 is not yet operational; the decision inputs still needed are listed in the [proposed change-control preparation](https://github.com/veritaschain/vap-spec/blob/main/governance/PROPOSED-CHANGE-PROCESS.md). A [proposed interim procedure](https://github.com/veritaschain/vap-spec/blob/main/governance/CHANGE-CONTROL.md) (proposed VAP-PROC-001) has been under public review as [VAP-CP-2026-001](https://github.com/veritaschain/vap-spec/issues/166) since 21 December 2026, closing no earlier than 2027-01-20 00:17 UTC. It is not in effect, and the review is not one under §10.3. |
| **VCP v1.2** | [Known issues](https://github.com/veritaschain/vcp-spec/blob/main/spec/v1.2/README.md#known-issues-in-v12-informative); [change-proposal register](https://github.com/veritaschain/vcp-spec/blob/main/decisions/REGISTER.md); [working draft of a possible v1.3](https://github.com/veritaschain/vcp-spec/blob/main/proposals/v1.3-working-draft-2026-12-21/README.md) (unadopted, no version number assigned) | The interim change-control procedure ([VCP-PROC-001](https://github.com/veritaschain/vcp-spec/blob/main/CHANGE-CONTROL.md)) has been in effect since 13 December 2026. A change is adopted only when its [decision record](https://github.com/veritaschain/vcp-spec/tree/main/decisions) is merged. Decisions are made by a sole Editor affiliated with VeritasChain Co., Ltd.; no independent reviewer has been recorded and no independent appeals body exists. |

Recent entries:

- **29 December 2026.** VSO updated its record of reviews and reports. It had
  received one [reproduction report](https://github.com/veritaschain/vcp-reproduction-kit/issues/2)
  for the [VCP reproduction kit](https://github.com/veritaschain/vcp-reproduction-kit),
  filed on 24 December (UTC). The reporter ran the kit twice on their own server
  and reported the expected counts. The report says that this is not an
  independent verification of the specification. Since 15 December the VAP
  repository has also recorded five reviews of synthetic cases by named
  reviewers: two in
  [recovery evidence](https://github.com/veritaschain/vap-spec/blob/main/experiments/recovery-evidence/README.md)
  and three in
  [publication review](https://github.com/veritaschain/vap-spec/blob/main/experiments/publication-review/revisions.md).
  Those entries do not state the reviewers' relationship to VSO. None of the six
  is counted as an external implementation or an independent reproduction. No
  requirement or published count changed.
- **27 December 2026.** A third VCP decision record was merged.
  [VCP-DR-2026-003](https://github.com/veritaschain/vcp-spec/blob/main/decisions/VCP-DR-2026-003.md)
  issued three
  [errata notices for VCP v1.2](https://github.com/veritaschain/vcp-spec/blob/main/spec/v1.2/README.md#errata).
  They state limits in the published Merkle examples, in what the example
  AnchorRecord signature covers and in the handling of exact numbers. No
  specification text, schema, signature rule or the `v1.2.0` tag changed, and no
  repair is adopted. The 14-day public review received no comments, and the
  Editor decided alone. No independent reviewer was recorded. Anyone may request
  reconsideration within 30 days of the merge.
- **19–25 December 2026.** VSO proposed an
  [interim change-control procedure for VAP](https://github.com/veritaschain/vap-spec/blob/224b349eff84cb2de4753a46c5370754252d5c36/governance/CHANGE-CONTROL.md)
  and opened its public review
  ([VAP-CP-2026-001](https://github.com/veritaschain/vap-spec/issues/166),
  from 2026-12-21 00:17 UTC, closing no earlier than 2027-01-20 00:17 UTC).
  The procedure is not in effect, and the review is not one under VAP v1.2
  §10.3. Two working drafts each collect existing texts in one document: a
  [VAP draft for the next revision](https://github.com/veritaschain/vap-spec/blob/main/proposals/next-revision-working-draft/README.md)
  with no version assigned, and a
  [draft of a possible VCP v1.3](https://github.com/veritaschain/vcp-spec/blob/main/proposals/v1.3-working-draft-2026-12-21/README.md).
  Neither is adopted or a release, and neither opens a review. On 25 December
  VSO re-checked the regulatory and standards references in its public
  repositories against primary sources and updated eight of them. The
  [corrections log](https://veritaschain.org/vso/corrections/) lists what was
  wrong, and the
  [VAP review record](https://github.com/veritaschain/vap-spec/blob/main/maintenance/2026-12-25/regulatory-reference-review.md#4-not-verified)
  lists what was not verified. SCRAPI, which VAP v1.2 §11.1 lists as an
  Internet-Draft, was published as
  [RFC 10103](https://www.rfc-editor.org/info/rfc10103); the passage is
  recorded as a VAP known issue. Tokachi Kamimura sent two comments to the
  IETF Last Call on the SCITT working group's CCF profile
  ([19 December](https://mailarchive.ietf.org/arch/msg/last-call/PSJ9YCQnT4-XD-Blt3Hi7YDeU24/),
  [25 December](https://mailarchive.ietf.org/arch/msg/last-call/1F6ica1SLGKB4wq-N-IG15DGJe4/)).
  They are individual participation and change no VCP requirement. By
  24 December, staff at 99 of the 1,026 institutions that received VSO's
  [VAP technical enquiries](https://github.com/veritaschain/vap-spec/blob/7c60fba81cdcd013349fae40d014bc5a900dc280/disclosures/2026-12-16-vap-enquiries.md)
  had sent 114 replies, and none reported technical validation of VAP. The
  LTEP-CA01 case gained observation-order, authority and retry tests, which
  brings VSO's own tests to 71 in eight files. All of this is first-party and
  unadopted. No requirement or published count changed, and no proposal was
  adopted.
- **17–18 December 2026.** By 18 December VSO had sent its
  [VAP technical enquiries](https://github.com/veritaschain/vap-spec/blob/707902f69edaf27cd597c53a396696e77ce02ed9/disclosures/2026-12-16-vap-enquiries.md)
  to 1,026 institutions. As of 08:50 JST that day, staff at 56 of them had
  sent 63 replies, and none reported technical validation of VAP.
  Two public hosting incidents led VSO to record
  [four gaps in the VAP Internet-Draft](https://github.com/veritaschain/vap-spec/blob/main/proposals/hosting-environment-compromise/README.md)
  (register row P14,
  [discussion #140](https://github.com/veritaschain/vap-spec/issues/140)):
  where signing keys sit, who decides attribution, whether records are
  available during a provider outage, and how restored records are checked.
  The record is an informative discussion with no candidate text, and it makes
  no prevention claim. The offline
  [publication exercise](https://github.com/veritaschain/vap-spec/blob/main/experiments/publication-review/README.md)
  gained timeout, retry and recovery cases. A question on the SCITT list about
  replaying registration checks after a key rollover received replies. VSO's
  notes of
  [16 December](https://github.com/veritaschain/vap-spec/blob/main/maintenance/2026-12-16/scitt-registration-replay.md)
  and
  [17 December](https://github.com/veritaschain/vap-spec/blob/main/maintenance/2026-12-17/registration-check-reporting.md)
  record what it could confirm from public files, and the question remains
  open. All of this is first-party and unadopted. No requirement, candidate
  text or published count changed.
- **16 December 2026.** VSO reported on the
  [VAP technical enquiries opened on 14–16 December](https://github.com/veritaschain/vap-spec/blob/ca17ec1ee3fdecd9ce16dea0001f93de26223b84/disclosures/2026-12-16-vap-enquiries.md)
  (the report as it stood that day; later figures are in the entries above):
  staff at 23 of 483 institutions sent 28 replies, and none reported technical
  validation of VAP. The LTEP-CA01 case gained approval-scope and
  retry-evidence tests, which brings VSO's own tests to 58 in seven suites. A
  separate [offline exercise](https://github.com/veritaschain/vap-spec/blob/main/experiments/publication-review/README.md)
  compares a publication hold with the publisher's receipt and the text an
  observer saw. VSO also published a first-party
  [VCP reproduction kit](https://github.com/veritaschain/vcp-reproduction-kit)
  and has received no reproduction report for it. All of this is first-party
  and unadopted. No requirement, candidate text or published count changed.
- **14–15 December 2026.** Can a reviewer establish that a model was approved
  before it ran? VSO put that question to regulators, innovation teams and
  research organizations in
  [117 enquiries](https://github.com/veritaschain/vap-spec/blob/main/disclosures/2026-12-14-vap-outreach.md)
  and published
  [three PDFs for offline review](https://github.com/veritaschain/vap-spec/blob/main/research-distribution/2026-12-14-vap-review/README.md).
  In the synthetic LTEP-CA01 case, eight signatures verify and nine digest
  references match, yet the records leave the order of approval and deployment
  open. The enquiry record establishes no approval, adoption or conformance.
  Long-Term Evidence Preservation (LTEP) is unadopted research. No requirement,
  candidate text or published count changed.
- **13 December 2026.** Two VCP decision records were merged.
  [VCP-DR-2026-001](https://github.com/veritaschain/vcp-spec/blob/main/decisions/VCP-DR-2026-001.md)
  brought the interim change-control procedure into effect.
  [VCP-DR-2026-002](https://github.com/veritaschain/vcp-spec/blob/main/decisions/VCP-DR-2026-002.md)
  adopted a rule of precedence among the annex, normative text, JSON Schema,
  examples and translations (Class M). Neither changes a v1.2 file or the
  `v1.2.0` tag, and the precedence rule is not yet published in a versioned
  specification. Both public reviews received no comments, and the Editor
  decided alone. Three VCP proposals were then under public review and unadopted:
  integrity errata notices
  ([CP-2026-003](https://github.com/veritaschain/vcp-spec/issues/51), closing
  no earlier than 2026-12-27 06:11 UTC and since decided, as the entry of
  27 December says), an optional detached witness for
  retained evidence
  ([CP-2026-008](https://github.com/veritaschain/vcp-spec/issues/54),
  2027-01-12 06:41 UTC) and versioned event commitments with
  evidence-preserving migration
  ([CP-2026-009](https://github.com/veritaschain/vcp-spec/issues/55),
  2027-02-11 06:41 UTC). The VAP change path is unchanged.
- **5 December 2026.** Questions were recorded on renewing existing evidence
  before its signature, hash or trust assumptions deteriorate, and on the
  algorithm registry and hybrid-signature policy
  ([vap-spec #97](https://github.com/veritaschain/vap-spec/pull/97),
  [vcp-spec #48](https://github.com/veritaschain/vcp-spec/pull/48)). They are
  informative. No specification text, requirement or registry value changed,
  and no current algorithm break is asserted.
- **4 December 2026.** Two questions from the 30 November first-party review
  were entered as VAP known issues: detection of split-view presentation
  depends on the anchor target class, and three passages define the hashed
  bytes differently.
- **24 October 2026.** The integrity review of VCP against VAP v1.2 produced
  [technical-errata](https://github.com/veritaschain/vcp-spec/pull/3) and
  [normative-change](https://github.com/veritaschain/vcp-spec/pull/4) drafts.
  They are unadopted proposals, not an issued repair or a production-validation
  result.

These reviews are first-party and AI-assisted, and have not been independently
reviewed.

---

## Internet-Drafts (IETF)

The following five VSO individual Internet-Drafts are active in the IETF
Datatracker (checked 2026-12-26). None has been adopted by an IETF Working Group.

| Draft | Revision | Expires |
| --- | --- | --- |
| [`draft-kamimura-vap-framework`](https://datatracker.ietf.org/doc/draft-kamimura-vap-framework/) | -04 (2026-12-05) | 2027-06-08 |
| [`draft-kamimura-scitt-vcp`](https://datatracker.ietf.org/doc/draft-kamimura-scitt-vcp/) | -07 (2026-11-24) | 2027-05-28 |
| [`draft-kamimura-rats-behavioral-evidence`](https://datatracker.ietf.org/doc/draft-kamimura-rats-behavioral-evidence/) | -03 (2026-11-20) | 2027-05-24 |
| [`draft-kamimura-scitt-refusal-events`](https://datatracker.ietf.org/doc/draft-kamimura-scitt-refusal-events/) | -04 (2026-10-24) | 2027-04-27 |
| [`draft-vso-cpp-core`](https://datatracker.ietf.org/doc/draft-vso-cpp-core/) | -04 (2026-10-24) | 2027-04-27 |

The dates in this table are those printed in each draft. For the RATS draft they
differ by one day from the Datatracker record, which gives the `-03` posting as
2026-11-21 04:12 UTC and the expiry as 2027-05-25.

Individual submissions are works in progress. They are not RFCs or IETF-endorsed
standards and have no formal standing in the IETF standards process.

Every message VSO has sent to the IETF SCITT mailing list is listed, with notes on
wording VSO no longer uses, in the
[SCITT mailing-list activity record](https://veritaschain.org/standardization/ietf-activity/).
Mailing-list participation is individual participation, not Working Group adoption.

---

## Repositories

| Repository | Description | For |
|------------|-------------|-----|
| [**vap-spec**](https://github.com/veritaschain/vap-spec) | VAP framework, Draft 3; capability Working Drafts; current disclosures and preparation register | Framework and profile reviewers |
| [**vcp-spec**](https://github.com/veritaschain/vcp-spec) | Official VeritasChain Protocol (VCP) specification (canonical, versioned); change-proposal register | Protocol implementers |
| [**cap-spec**](https://github.com/veritaschain/cap-spec) | Content profile; VAP mapping draft published, conformance unestablished | Content provenance implementers |
| [**cpp-spec**](https://github.com/veritaschain/cpp-spec) | Capture profile; VAP conformance unestablished | Capture provenance implementers |
| [**vcp-sdk**](https://github.com/veritaschain/vcp-sdk) | Offline core for VCP v1.2 (Python/TypeScript/MQL5); unreleased development source; package metadata `0.1.0`; first-party, not certified | Implementers, auditors |
| [**vcp-reproduction-kit**](https://github.com/veritaschain/vcp-reproduction-kit) | First-party kit for rerunning the vcp-sdk tests and the LTEP-CA01 checks at pinned commits, with a first-party verifier written without the SDK source; not an independent reproduction | People reproducing the results |
| [**vcp-explorer-api**](https://github.com/veritaschain/vcp-explorer-api) | Explorer API; [GUI maintained separately](https://github.com/veritaschain/vcp-explorer-gui) | Verification and audit |
| [**vcp-rta-reference**](https://github.com/veritaschain/vcp-rta-reference) | Non-certified reference implementation (audit trail demo) | Evaluation, PoC |
| [**vcp-site**](https://github.com/veritaschain/vcp-site) | Official website, including the incident records | - |
| [**vcp-sdk-spec**](https://github.com/veritaschain/vcp-sdk-spec) | Archived: historical SDK v1.0 RC and informative VCP v1.1 materials | Historical reference |
| [**vcp-sidecar-guide**](https://github.com/veritaschain/vcp-sidecar-guide) | Archived: illustrative VCP v1.0 integration examples | Historical reference |
| [**vcp-market-intelligence**](https://github.com/veritaschain/vcp-market-intelligence) | Archived: report withdrawn pending source review | Withdrawal notice |

The organization has other repositories. Consult each repository's README for
its own status.

---

## Getting started

### SDK package availability — not verified

As checked on **2026-10-22 (JST)**, the public npm registry returned 404 for
`@veritaschain/sdk`, and PyPI returned 404 for `veritaschain`. These names are
not currently verified public VSO SDK releases. Do not install packages under
these names based on older examples; availability alone would not establish
VSO ownership or authenticity.

The PyPI package `vcp-sdk` belongs to **Value Context Protocol**, a separate
project. It is not a substitute for the VeritasChain Protocol (VCP) SDK.

For producing and verifying VCP v1.2 events offline, use
[vcp-sdk](https://github.com/veritaschain/vcp-sdk) (unreleased development source;
package metadata `0.1.0`; first-party), installed
from its GitHub repository; its README lists what it does and does not check, and
a `VALID` result from it is not a conformance claim. For historical VCP v1.1 interface guidance,
see the [archived SDK interface materials](https://github.com/veritaschain/vcp-sdk-spec)
or the [Python reference implementation](https://github.com/veritaschain/vcp-rta-reference).
For the Explorer API, follow its [local setup and implementation status](https://github.com/veritaschain/vcp-explorer-api#quick-start).
Official installation instructions will be added after package publication and
publisher verification.

### Canonical VCP specification

```text
vcp-spec/
 └─ spec/
    ├─ v1.2/   (current specification, GA)
    ├─ v1.1/   (legacy)
    └─ v1.0/   (legacy navigation page; English source at repository root)
```

The [v1.2 GA specification snapshot](https://github.com/veritaschain/vcp-spec/tree/v1.2.0/spec/v1.2)
is fixed by tag `v1.2.0` at the validated correction commit
[`b23acb2`](https://github.com/veritaschain/vcp-spec/commit/b23acb266f88df81d960d36d58fb64ceaa0dd5ed).
The tag does not target the earlier GA cutover PR #1 merge.
See the [canonical repository](https://github.com/veritaschain/vcp-spec) for later editorial corrections and known issues.

For v1.1 and v1.2, the English Markdown in the version directory is authoritative.
The preserved v1.0 English source is
[fixed at tag v1.0.0](https://github.com/veritaschain/vcp-spec/blob/v1.0.0/VCP-Specification-v1_0_en.md);
`spec/v1.0/index.html` is a navigation page. Other formats (HTML, PDF, translations)
are non-normative.

---

## What a VCP record can and cannot show

Given the required evidence, trusted keys and anchoring assumptions, a third party
can check alterations to recorded evidence and omissions relative to an anchored,
committed set. Valid signatures do not establish that every real-world action was
observed, that a record is factually true, or that the action was authorized.
VAP itself does not prevent AI misconduct or recover actions that were never recorded.

| Mechanism | Description |
|------------|-------------|
| **Hash chain** | Optional PrevHash linking of events at every tier since VCP v1.1 (RECOMMENDED for Gold and Platinum, VCP v1.2 HCH-002); Merkle batching and external anchoring are required at every tier |
| **Digital signatures** | Ed25519 signatures bind signed bytes to a key under the verifier's trust policy |
| **Merkle proofs** | RFC 6962 construction is required by VCP §6.2.1; the published builder and proof examples have known discrepancies under review. See the [pinned observations](https://github.com/veritaschain/vap-spec/blob/9fa5fbc68075079b4599e16940e9078db976cd59/experiments/vcp-v1.2-integrity-alignment/README.md) |
| **Evidence assessment** | Specification mappings support review; they do not establish regulatory approval or legal compliance |

---

## Incident verification records

VSO publishes [verification records of reported AI incidents](https://veritaschain.org/incidents/)
and an [incident library with a VAP mapping](https://veritaschain.org/incidents/library/).
Each record states what VSO verified on the date shown and is not updated as a
live case tracker. The records do not establish VAP implementation or
effectiveness in the reported incidents.

To cite a finding, include its record ID and review date. The
[press kit](https://veritaschain.org/press/#cite) and
[日本語の引用ガイド](https://veritaschain.org/press/ja/#cite) include an example and
BibTeX and RIS files for a dated snapshot.

---

## Unadopted research implementation and reproduction kit

[**Download the fixed research kit and preserved execution evidence**](https://github.com/veritaschain/vap-spec/releases/tag/research-kit-b1af0dc-20261024).
The distribution preserves the tested ZIP, SHA-256 checksums, complete internal CI
outputs and workflow logs separately from the specification release series.
It evaluates submitted evidence and a synthetic mock gate / OS-isolation experiment.
It does not modify current VAP v1.2, the existing verifier, gate, OS experiment or K3.

The internal record reports 27 package tests plus 138 existing regression tests,
and matching results for 16 OS, 15 gate and 14 verifier cases. These are internal
checks, not an independent reproduction, a certified product, or a claim that all
real-world actions are observed or blocked. Use the fixed [English instructions](https://github.com/veritaschain/vap-spec/blob/b1af0dc9d368b466bf74e7c1b2a6808fb41949ae/reproduction/os-isolation/README.md)
or [日本語手順](https://github.com/veritaschain/vap-spec/blob/b1af0dc9d368b466bf74e7c1b2a6808fb41949ae/reproduction/os-isolation/RUN-ja.md).

This research kit of 24 October 2026 is separate from the
[VCP reproduction kit](https://github.com/veritaschain/vcp-reproduction-kit) of
16 December 2026, which reruns the vcp-sdk tests and the LTEP-CA01 checks.

---

## Related proposal — Legal AI Profile (LAP)

VAP-LAP proposes a domain profile for legal AI workflows, including consultation,
document drafting, fact checking and human review. The published proposal is
[draft-ailex-vap-legal-ai-provenance-05][lap-draft]
(26 October 2026; profile version 0.6.0).

**Registry boundary:** `VAP-LAP` is the proposal's label, not a registered VSO
profile designation. LAP is outside the complete profile registry in VAP v1.2
§4.5.2. “Proposed” describes this related work; it is not a status in that registry.
Listing this proposal neither registers it nor changes the registry's status vocabulary.

Explore the [English overview][lap-en], [日本語][lap-ja] or [中文][lap-zh],
and the [proposal overview on GitHub][lap-github].
[AILEX is introduced as a product and use-case reference][ailex-reference]
for legal practice workflows. The overview explains the proposed profile's
registration and implementation status; product availability does not establish conformance.

### AILEX relationship disclosure

Tokachi Kamimura is the representative of both
[AILEX LLC](https://ailex.co.jp/company/) and
[VeritasChain Co., Ltd.](https://veritaschain.org/company/), which operates VSO.
The [LAP -05 editor](https://datatracker.ietf.org/doc/draft-ailex-vap-legal-ai-provenance/05/)
lists AILEX LLC / VSO as the affiliation. AILEX has a commercial interest in this
product reference; it is not evidence of adoption by an independent third party.
This listing does not establish LAP/VAP conformance, certification or an
independently validated implementation.

**日本語:** 上村十勝は、AILEX合同会社と、VSOを運営するVeritasChain株式会社の双方の代表です。
LAP -05編集者の所属はAILEX LLC / VSOと記載されています。
AILEXはこの製品紹介について商業上の利害を持ち、独立した第三者の採用例には当たりません。
掲載はLAP/VAPへの適合、認証、独立検証済み実装を示すものではありません。

**中文:** 上村十勝同时担任AILEX LLC及运营VSO的VeritasChain株式会社的代表。
LAP -05编辑者将所属列为AILEX LLC / VSO。AILEX对本产品参考具有商业利益，
因此不将本介绍作为独立第三方采用的证据，也不表示LAP/VAP符合性、认证或独立实现验证。

[lap-draft]: https://datatracker.ietf.org/doc/draft-ailex-vap-legal-ai-provenance/05/
[lap-en]: https://veritaschain.org/vap/lap/
[lap-ja]: https://veritaschain.org/vap/lap/ja/
[lap-zh]: https://veritaschain.org/vap/lap/zh/
[lap-github]: https://github.com/veritaschain/vap-spec/blob/main/proposals/legal-ai-profile/README.md
[ailex-reference]: https://veritaschain.org/vap/lap/#ailex

---

## Other publications

**Preprint.** *Hybrid Post-Quantum Signatures for Tamper-Evident Audit Trails:
Formal Security Analysis and Design Trade-offs.* Zenodo, 13 December 2025
(creator on the record: Tokachi Kamimura, affiliation VeritasChain Standards
Organization). https://zenodo.org/records/17920524

> This paper presents a research-oriented cryptographic design and formal security analysis;
> it is **not** a finalized protocol specification.

**Preprint.** *Why Open Cryptographic Standards Matter for AI Auditability: A
Systematic Case for Third-Party Verifiable Audit Infrastructure.* Zenodo,
16 December 2025 (creator on the record: Tokachi Kamimura, affiliation
VeritasChain Standards Organization). https://zenodo.org/records/17947483

**AI Decision Auditability Benchmark (v1.0).** A
[benchmark published in `vcp-spec`](https://github.com/veritaschain/vcp-spec/tree/main/benchmark)
for evaluating the auditability and evidence quality of AI and algorithmic
decision systems (10 criteria, 20-point scale). Its README carries a
consistency note dated 25 October 2026: the documents have not been re-reviewed
against VAP v1.2, the benchmark is not part of the VAP specification, and a
score is not a VAP or VCP conformance result. Its regulatory mappings do not
establish legal compliance.

---

## Contributing

Issues, questions and pull requests are welcome. See
[CONTRIBUTING.md](https://github.com/veritaschain/.github/blob/main/CONTRIBUTING.md)
for guidelines.

---

## Contact

| Channel | Link |
|---------|------|
| VSO overview | [日本語](https://veritaschain.org/vso/ja/) · [中文](https://veritaschain.org/vso/zh/) |
| Website | [veritaschain.org](https://veritaschain.org) |
| Email | [info@veritaschain.org](mailto:info@veritaschain.org) |
| Technical | [technical@veritaschain.org](mailto:technical@veritaschain.org) |
| LinkedIn | [VeritasChain Co., Ltd.](https://linkedin.com/company/110199945) |

---

<p align="center">
  <strong>VeritasChain Standards Organization (VSO)</strong><br/>
  <em>Maintainer of VAP and VeritasChain Protocol (VCP)</em><br/><br/>
  © 2025-2026 VeritasChain Standards Organization (VSO).
</p>
