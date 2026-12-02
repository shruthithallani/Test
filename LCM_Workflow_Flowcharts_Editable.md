# LCM Monitoring — Editable Standalone Workflow Diagrams

Each Mermaid block corresponds to a separately scoped figure in the editable Word guide. These are design/operational working diagrams, not controlled-system instructions.

## Flow 01 — Expected sample not received / site disposition
```mermaid
flowchart TD
    a["SSRS: Sample Status = Awaiting Receipt"]
    b["Check received date and sample location"]
    c["Send filtered XLSX to CRA / sponsor<br/>(PM-defined cadence)"]
    d{"CRA / site disposition?"}
    e["Not drawn → obtain reason; LRMS<br/>Process Problem Tube"]
    f["Shipped → capture airway bill,<br/>courier, date and destination"]
    g{"Trace: delivered / moving / lost?"}
    h["Verify IQVIA receipt / sample status"]
    i["In transit: log follow-up<br/>and verify receipt"]
    j["Lost suspected: courier trace, PM<br/>escalation; status route TBD"]
    k["No answer: remain Awaiting Receipt;<br/>follow up at agreed cadence"]
    a --> b
    b --> c
    c --> d
    d -->|Not drawn| e
    d -->|Shipped| f
    d -->|No/unclear response| k
    f --> g
    g -->|Delivered| h
    g -->|Moving| i
    g -->|Unlocatable| j
    i -->|Next check| g
    e -->|After system update| h
```
Starts from external SSRS report; CRA response determines the route. The early draft said “set Not Drawn”; WI-01211 routes that status change through LRMS. Lost-in-transit classification is not a verified Sample Status value.

## Flow 02 — Interlab shipment: samples requiring a pull request
```mermaid
flowchart TD
    a["Interlab Samples in Storage<br/>(Order State / necessity)"]
    b{"Order State / PR eligibility?"}
    c["Created / testing not needed →<br/>retain or seek discard approval"]
    d["Search exact Sample ID in PR dashboard"]
    e{"Active matching PR?"}
    f["Monitor PR status / failures daily"]
    g{"Completed? Verify destination<br/>and receipt (method TBD)"}
    h["No PR / failed PR: inspect study<br/>automation vs On Demand setup"]
    i["Create Manual PR with origin,<br/>destination and sample list"]
    j["PR / shipment complete;<br/>record closure evidence"]
    k["Sponsor/PM-authorized<br/>discard PR or retain"]
    a --> b
    b -->|Created / not required| c
    b -->|Pending Order, eligible| d
    c --> k
    d --> e
    e -->|Yes| f
    e -->|No / cancelled / failed| h
    f --> g
    g -->|Yes| j
    g -->|Not yet| f
    h -->|Required| i
    i -->|Track new PR| f
```
Separate from site sample-not-received monitoring: here the sample is already in IQVIA storage and an interlab transfer/order may be required. Apply a two-day interlab grace period where supported.

## Flow 03 — Stored samples, expiring orders and reflex testing
```mermaid
flowchart TD
    a["Expiring-orders dashboard or<br/>reflex trigger notification"]
    b["Sort by earliest stability expiry<br/>and inspect test / sample"]
    c{"Testing / reflex shipment required?"}
    d["No test: follow retention /<br/>discard study decision"]
    e["Find matching PR and method"]
    f{"PR active and progressing?"}
    g["Raise/correct Manual PR;<br/>prioritize by real expiry"]
    h["Track order / ship / laboratory receipt"]
    i{"Can stability deadline be met?"}
    j["PM / LCM SME decision for<br/>non-stable / at-risk sample"]
    k["Order progressed or<br/>formal disposition recorded"]
    a --> b
    b --> c
    c -->|No| d
    c -->|Yes| e
    e --> f
    f -->|Yes| h
    f -->|No / failed| g
    g --> h
    h --> i
    i -->|Yes| k
    i -->|No| j
    j -->|After decision| k
```
This is an expiry/reflex exception workflow, not a universal starting point for all samples. No 24/72-hour thresholds were demonstrated in the guide.

## Flow 04 — Pending tests: overdue, batched, calculated, referral
```mermaid
flowchart TD
    a["Study Monitoring → Pending Tests"]
    b["Filter overdue / unable-to-provide;<br/>check test and performing lab"]
    c{"Case?"}
    d["Batched / UTP: compare sample count<br/>with handover batch requirement"]
    e["LC- calculation: inspect<br/>dependent test components"]
    f{"Route by performing lab"}
    g["IQVIA central lab → LRMS<br/>Pending Result & Stability"]
    h["External / affiliate → email;<br/>DM Import = Y → PM owns chase"]
    i["Reprocess only if all dependencies<br/>are resulted and calculation pending"]
    j["Monitor result, ETA, evidence;<br/>close once resulted"]
    a --> b
    b --> c
    c -->|Batched/UTP| d
    c -->|Calculated LC-| e
    c -->|Overdue| f
    d -->|Threshold met / PM instructs| f
    d -->|Not met: PM aware| j
    e -->|All dependents resulted| i
    e -->|Dependency pending| f
    f -->|IQVIA| g
    f -->|External / DM import| h
    g --> j
    h --> j
    i --> j
```
Overdue and Unable to Provide are distinct classifications. For DM-import referral results, the guide assigns follow-up to PM unless handover says otherwise.

## Flow 05 — Unanswered questions / accession-state triage
```mermaid
flowchart TD
    a["Study Monitoring → Unanswered Questions"]
    b["Exclude received <1 day;<br/>check query ID, portal response"]
    c{"Accession state / evidence?"}
    d["Completed: requisition + matching<br/>query; update or raise specific query"]
    e["WaitingEAF: Documents →<br/>Pre-analytical → CRA/site"]
    f["WaitingContainer: confirm<br/>site sent sample; PM Problem Desk"]
    g["Creating / Created: replacement ID?<br/>Ignore old; else PM SME review"]
    h{"Portal response adequate?"}
    i["Update permitted manager;<br/>justify change; resolve query"]
    j["Keep unresolved; add note and<br/>raise Manual Outbound Communication"]
    a --> b
    b --> c
    c -->|Completed| d
    c -->|WaitingEAF| e
    c -->|WaitingContainer| f
    c -->|Creating/Created| g
    d --> h
    e --> h
    f --> h
    g --> h
    h -->|Yes| i
    h -->|No| j
    j -->|Next review| b
```
Question status alone does not identify who acts. Use the accession state, exact query link, requisition and portal response to determine the owner and next action.

## Flow 06 — Pending lab reports: isolate the true release blocker
```mermaid
flowchart TD
    a["Pending Lab Reports: study,<br/>refresh and due-date filters"]
    b["Group report rows by Accession ID"]
    c{"Constraint / result / question /<br/>calculation / collection date blocker?"}
    d["Route to respective query, pending<br/>test or missing-data workflow"]
    e["No known blocker: inspect Accession<br/>Viewer and visit requirements"]
    f{"Report genuinely required?"}
    g["All dependents resulted?<br/>Visit Manager → Reprocess Accession"]
    h["False / obsolete report entry:<br/>record in technical cleanup tracker"]
    i["Verify generated report and audit<br/>history; support / IT if still pending"]
    a --> b
    b --> c
    c -->|Yes| d
    c -->|No| e
    e --> f
    f -->|No| h
    f -->|Yes| g
    g --> i
    d -->|After action| i
    h -->|After logged| i
```
Use the exact filter from the LTMS CPC training when investigating residual exceptions. The dashboard refresh is every four hours, and each row represents a report, not necessarily an accession.

## Flow 07 — Communication Center and query resolution
```mermaid
flowchart TD
    a["Question / blocked output or inbound<br/>communication"]
    b["Reset search; locate exact open<br/>Communication / Query ID"]
    c{"Matching relevant open query?"}
    d["Review history / response;<br/>do not duplicate"]
    e["Check requisition, Documents<br/>and Accession Viewer evidence"]
    f{"Can CPC/internal team resolve?"}
    g["Apply approved data update;<br/>Justify the Change"]
    h["Raise precise outbound query to<br/>site / CRA; track SLA"]
    i["Verify underlying issue progresses;<br/>log dated note / attachments"]
    j["Resolve only after changes complete"]
    a --> b
    b --> c
    c -->|Yes| d
    c -->|No| e
    d --> e
    e --> f
    f -->|Yes| g
    f -->|No| h
    g --> i
    h -->|After reply| i
    i -->|Closed / verified| j
```
The communication is not the issue itself: the underlying data, report, sample or lab action must complete before the Communication ID is marked resolved.

## Flow 08 — LRMS laboratory query and escalation
```mermaid
flowchart TD
    a["Lab action needed: identify test,<br/>facility and impact"]
    b{"In-scope central laboratory?"}
    c["Affiliate → established contact;<br/>AP → LabMatrix AP tracker"]
    d["Check test directory, TAT,<br/>custody and stability"]
    e["Submit correct ticket type to<br/>site / functional department"]
    f{"Genuine same-day critical?"}
    g["Immediate Tier 1 with<br/>justified urgency"]
    h["Normal standard: 2 business days"]
    i{"Response / action confirmed?"}
    j["Tier 1 after deadline;<br/>Tier 2 24h later if needed"]
    k["Record outcome / date / evidence;<br/>close only when action confirmed"]
    a --> b
    b -->|No| c
    b -->|Yes| d
    d --> e
    e --> f
    f -->|Yes| g
    f -->|No| h
    g --> i
    h --> i
    i -->|No| j
    j -->|Recheck| i
    i -->|Yes| k
```
Distinguish the formal LRMS 2-business-day ticket target and escalations from an unconfirmed CRA/courier follow-up cadence.

## Flow 09 — Controlled LTMS data change and compliant closure
```mermaid
flowchart TD
    a["Communication / correction request"]
    b["Identify source, class, constraint<br/>and role / approval requirements"]
    c{"Permitted modification?"}
    d["Restricted status / expiry /<br/>unblinding → LRMS, VIA or form"]
    e["Authorized Subject / Visit /<br/>Sample Manager update"]
    f["Document justification, prior<br/>values and supporting evidence"]
    g["Assess report regeneration,<br/>amendment and downstream impact"]
    h["Verify new values, output,<br/>ticket/form and ELVIS evidence"]
    i["Resolve Communication only<br/>after required changes complete"]
    a --> b
    b --> c
    c -->|Restricted / approval needed| d
    c -->|Permitted| e
    d -->|After authorization| f
    e --> f
    f --> g
    g --> h
    h --> i
```
WI-01211 Revision 7 overrides shortcuts described earlier in the working guide; control evidence and role authorization are essential.
