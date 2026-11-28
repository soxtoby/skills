---
name: security-risk-assessment
description: Screen a change for security significance and, once a significant change's design is settled, record its security risk assessment as an ADR. Use when starting a new project or prototype, or when a change alters where something is deployed, what data is stored or where, which third parties receive data or access, how authentication or access control works, how data is backed up and recovered, or removes a security control. Also use for an ISO 27001 risk assessment or significant change.
---

# Security risk assessment

A **significant** change alters the risks a system carries, and is risk-assessed before it happens. The ADR this skill produces is the assessment's **record**: the document a reviewer or auditor reads. Where ISO 27001 applies, the record meets clause 8.2 and control 5.8. A **routine** change alters what a system does while leaving how it is built, hosted, and exposed as it was, and needs no record.

The user's attention is the scarce resource. You do the assessment; they correct a one-screen draft.

1. **Screen** the change against the criteria below, reading the repository and conversation for the facts. A routine change ends this skill unmentioned: carry on with the request.
2. **Hold until the design is settled:** the user has chosen an approach or asked for it to be built. While the design is still open, tell the user once, in a sentence, that the change will need a risk assessment before it is built. Then do the design work they asked for and let the fired criteria's considerations inform it.
3. **Assess** the settled design before it is built: settle the considerations of every criterion it fires, from the repository and conversation. Where they leave one open, assume the design the user most likely intends and treat it as decided. The assessment is done when you can name the change's serious risks and the control that treats each.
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

The record holds the assessment's outcome: the decision, what made it significant, and how its risks are treated. Every line states one of those three things; the rest of the design is built, not recorded.

- **Frontmatter:** `type: security risk assessment` marks the ADR as an assessment's record rather than an ordinary decision. `status` is `proposed` until the user accepts the draft. `owner` is the person accountable for the decision and its risks, assumed to be the user until they name someone else.
- **Summary:** The decision, its main reason, and the facts that made it significant, such as the data and its sensitivity, where it lives, who outside the team can reach it, or an obligation that shaped it, as prose of four short sentences at most.
- **Considered Options:** Alternatives to the decision in the title that a reviewer would ask about, each as `{Option}: {the risk or cost that set it aside}`. Alternatives to the design's smaller choices stay in the conversation.
- **Risks:** A `## Risks` section holding the change's serious risks, ten at most, worst first, each one line as `{What could go wrong}: {treatment}.` The treatment is the one control that does most to reduce the risk; a control named in the record appears once, as a treatment. Propose each treatment yourself. A risk the user accepts untreated reads `accepted` with their reason. Something you could neither settle nor sensibly assume becomes a risk prefixed `Open:`.
- **Consequences:** A downside the change accepts goes under Risks as an accepted risk, so the record has no Consequences section.

```md
---
status: proposed
owner: Sam Rivera
type: security risk assessment
---

# Store uploaded invoices in a private S3 bucket in eu-central-1

Customers will upload supplier invoices, which hold personal and financial data. They go in a private S3 bucket in eu-central-1, beside the existing application, because customer contracts require EU storage and AWS is already an assessed supplier.

## Considered Options

- Database BLOB columns: backups and restores slow down as files accumulate.
- Azure Blob Storage: adds a second cloud supplier to assess.

## Risks

- A misconfigured bucket exposes invoices publicly: public access blocked at the account level.
- Invoices outlive the seven-year contract term: a lifecycle rule deletes them at seven years.
- A regional outage makes invoices unavailable: accepted, since customers can wait a day for a download.
- Open: restoring a deleted invoice from versioning is untested.
```
