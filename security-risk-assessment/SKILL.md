---
name: security-risk-assessment
description: Screen a change for security significance and, once a significant change's design is settled, record its security risk assessment as an ADR. Use when starting a new project or prototype, or when a change alters where something is deployed, what data is stored or where, which third parties receive data or access, how authentication or access control works, how data is backed up and recovered, or removes a security control. Also use for an ISO 27001 risk assessment or significant change.
---

# Security risk assessment

A **significant** change alters the risks a system carries, and is risk-assessed before it happens. The ADR this skill produces is the assessment's **record**: the document a reviewer or auditor reads. Where ISO 27001 applies, the record meets clause 8.2 and control 5.8. A **routine** change alters what a system does while leaving how it is built, hosted, and exposed as it was, and needs no record.

The user's attention is the scarce resource. You do the assessment; they correct a one-screen draft.

1. **Screen** the change against the criteria below, reading the repository and conversation for the facts. A routine change ends this skill unmentioned: carry on with the request.
2. **Hold until the design is settled:** the user has chosen an approach or asked for it to be built. While the design is still open, tell the user once, in a sentence, that the change will need a risk assessment before it is built. Then do the design work they asked for and let the fired criteria's considerations inform it.
3. **Assess** the settled design before it is built: settle the considerations of every criterion it fires, from the repository and conversation. Where they leave one open, assume the design the user most likely intends and treat it as decided. The assessment is done when you can state how the design handles every aspect the fired criteria cover, and name the risks it leaves.
4. **Record** the assessment as an ADR, using [writing-adrs](../writing-adrs/SKILL.md) extended as described under "The record". Save it as `proposed`.
5. **Ask for corrections** in one message holding only a line saying why the change needs a risk assessment, the draft ADR in full, your questions, and a closing line that gives the ADR's path and asks the user to accept or correct it. Most drafts need no questions. Ask one only when no sensible assumption exists and its answer would change the decision, three at most.
6. **Apply the reply** to the ADR, and set it to `accepted` when the user accepts the draft.

## Criteria

A change is significant when any criterion fires. Each lists the considerations for you to settle while assessing.

- **New system:** A new project, service, or application headed for production or real users. It also fires Data, Hosting, and Access, being new in each. Consider who uses it, the impact of it being unavailable or wrong, and how its security is tested before go-live.
- **Data:** The change stores or processes a new kind of sensitive information (personal, financial, health, credentials, customer-confidential), puts held data to a new purpose, or adds or moves a data store. Consider whose data it is and how sensitive, where it lives and what constrains that, who can read or change it, protection in transit and at rest, retention and deletion, and backup.
- **Hosting:** The change moves a system to a different provider, region, or runtime platform, reshapes its network layout, or exposes a new endpoint to the internet or another organization. Consider what becomes reachable from outside and what protects it, how connected systems authenticate each other, where secrets live, and who can deploy and roll back.
- **Third parties:** A supplier or external service new to the organization receives data or system access, AI and LLM APIs included, or an existing supplier's role grows substantially. Consider what they receive, where and how long they keep it and whether they use it themselves, the assurance behind them, and the exit if they fail.
- **Access:** The change alters authentication, authorization, session handling, cryptography, or secrets management. Consider what changes about who can do what, the attacks the design must withstand, and how existing users, sessions, or keys migrate.
- **Recovery:** The change alters backup, redundancy, or failover, or includes a data migration that cannot be reversed. Consider tolerable downtime and data loss, how restore or failover is tested, and the fallback once a migration has run.
- **Controls:** The change removes or weakens a security control, such as logging, rate limiting, input validation, or an approval gate. Consider which risk the control treated and what treats it now.

A prototype stays routine while it uses only synthetic or public data, runs in an isolated non-production environment, is reachable only by its team, and calls only services already in use. Departing from any of these, or deciding to take it to production, makes it significant.

## The record

The record holds the assessment's outcome: the decision, the design as it bears on private information, and the risks the design leaves. A reader learns what private information is handled and how it is protected from the Design section alone, and what could still go wrong from Risks.

- **Frontmatter:** `type: security risk assessment` marks the ADR as an assessment's record rather than an ordinary decision. `status` is `proposed` until the user accepts the draft. `owner` is the person accountable for the decision and the risks it leaves, assumed to be the user until they name someone else.
- **Summary:** The decision, its scope, and its main reason, as prose of two or three short sentences.
- **Design:** A `## Design` section of short one-sentence bullets, each labelled with one of these aspects, in this order, covering each aspect the fired criteria cover:
  - **Data:** what private information the change handles, whose it is, and how sensitive.
  - **Storage:** where it lives and what protects it there.
  - **Access:** who can read or change it, and what enforces that.
  - **Exposure:** what is reachable from outside, and what guards it.
  - **Third parties:** who outside the organization receives it or decides access to it.
  - **Retention:** when it is deleted.
  - **Recovery:** how it is backed up and restored, or that it isn't.

  A bullet states one control, or a few that work together; an aspect with more takes further bullets under the same label. Each control is one a reader needs to judge the risk to the data, stated here, once; the rest of the design is built, not recorded.
- **Considered Options:** Alternatives set aside for a security reason that a reviewer would ask about, each as `{Option}: {the risk that set it aside}`.
- **Risks:** A `## Risks` section holding the **material** residual risks, worst first, each one sentence as `{What could go wrong}: {treatment}.` A residual risk is one the design alone leaves untreated, which makes a failure of the design's central control, such as a broken access check, the usual first line. It is material when it is both plausible over the system's life, as a faulty change, an author's mistake, a supplier outage, or an attack on anything internet-facing is, and costly if it happens: a real loss of confidentiality, integrity, or availability, such as private data exposed, data altered or misrepresented to the people relying on it, data lost that can't be recreated, work stopped that can't wait, or a legal or contractual obligation broken. Its treatment catches that failure or covers what the design leaves: a test, a check, or a practice, which you propose yourself. A material risk left untreated reads `accepted` with a reason you propose for the user to confirm. Something you could neither settle nor sensibly assume gets a line prefixed `Open:`, whatever its weight.
- **Consequences:** A downside the change accepts is a Design fact, such as "uploads aren't backed up", and a material one is also an accepted risk, so the record has no Consequences section.

```md
---
status: proposed
owner: Sam Rivera
type: security risk assessment
---

# Store uploaded invoices in a private S3 bucket in eu-central-1

Customers will upload supplier invoices to the existing application. They go in S3 in eu-central-1 because customer contracts require EU storage and AWS is already an assessed supplier.

## Design

- Data: supplier invoices hold names, bank details, and amounts owed, which are personal and financial data.
- Storage: a private bucket in eu-central-1, encrypted at rest, with public access blocked at the account level.
- Access: only the application's role reads and writes the bucket, and a customer downloads an invoice through a signed URL that expires after five minutes.
- Retention: a lifecycle rule deletes an invoice at seven years, the contract term.

## Considered Options

- Database BLOB columns: the invoices would reach every database backup and replica, and everyone who can read those.
- Azure Blob Storage: adds a second cloud supplier to assess and trust with the data.

## Risks

- A fault in the application lets one customer download another's invoice: tests cover each download route with a customer who doesn't own the invoice.
- A regional outage stops customers paying suppliers on time: accepted, since the region's outages have lasted hours, not days.
- Open: restoring a deleted invoice from versioning is untested.
```
