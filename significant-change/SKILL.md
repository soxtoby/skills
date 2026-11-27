---
name: significant-change
description: Screen a change for ISO 27001 significance and, once its design is settled, record a significant one as an ADR. Use when starting a new project or prototype, or when a change alters where something is deployed, what data is stored or where, which third parties receive data or access, how authentication or access control works, how data is backed up and recovered, or removes a security control.
---

# Significant change

A **significant** change alters the risks a system carries. ISO 27001 (clause 8.2, control 5.8) expects it to be risk-assessed before it happens, and the ADR this skill produces is the record an auditor reads. A **routine** change alters what a system does while leaving how it is built, hosted, and exposed as it was, and needs no record.

The user's attention is the scarce resource. You do the assessment; they correct a one-screen draft.

1. **Screen** the change against the criteria below, reading the repository and conversation for the facts. A routine change ends this skill unmentioned: carry on with the request.
2. **Hold until the design is settled:** the user has chosen an approach or asked for it to be built. While the design is still open, tell the user once, in a sentence, that the change will need a risk assessment before it is built. Then do the design work they asked for and let the fired criteria's considerations inform it.
3. **Draft the ADR** yourself, once the design is settled and before it is built, using [writing-adrs](../writing-adrs/SKILL.md) extended as described under "The ADR". Settle the considerations of every criterion the settled design fires, from the repository and conversation. Where they leave one open, assume the design the user most likely intends and write it as the decision. Save the ADR as `proposed`.
4. **Ask for corrections** in one message holding only a line saying why the change needs a risk assessment, the draft ADR in full, your questions, and a closing line that gives the ADR's path and asks the user to accept or correct it. Most drafts need no questions. Ask one only when no sensible assumption exists and its answer would change the decision, three at most.
5. **Apply the reply** to the ADR, and set it to `accepted` when the user accepts the draft.

## Criteria

A change is significant when any criterion fires. Each lists the considerations for you to settle while drafting.

- **New system:** A new project, service, or application headed for production or real users. It also fires Data, Hosting, and Access, being new in each. Consider who uses it, the impact of it being unavailable or wrong, and how its security is tested before go-live.
- **Data:** The change stores or processes a new kind of sensitive information (personal, financial, health, credentials, customer-confidential), puts held data to a new purpose, or adds or moves a data store. Consider whose data it is and how sensitive, where it lives and what constrains that, who can read or change it, protection in transit and at rest, retention and deletion, and backup.
- **Hosting:** The change moves a system to a different provider, region, or runtime platform, reshapes its network layout, or exposes a new endpoint to the internet or another organization. Consider what becomes reachable from outside and what protects it, how connected systems authenticate each other, where secrets live, and who can deploy and roll back.
- **Third parties:** A supplier or external service new to the organization receives data or system access, AI and LLM APIs included, or an existing supplier's role grows substantially. Consider what they receive, where and how long they keep it and whether they use it themselves, the assurance behind them, and the exit if they fail.
- **Access:** The change alters authentication, authorization, session handling, cryptography, or secrets management. Consider what changes about who can do what, the attacks the design must withstand, and how existing users, sessions, or keys migrate.
- **Recovery:** The change alters backup, redundancy, or failover, or includes a data migration that cannot be reversed. Consider tolerable downtime and data loss, how restore or failover is tested, and the fallback once a migration has run.
- **Controls:** The change removes or weakens a security control, such as logging, rate limiting, input validation, or an approval gate. Consider which risk the control treated and what treats it now.

A prototype stays routine while it uses only synthetic or public data, runs in an isolated non-production environment, is reachable only by its team, and calls only services already in use. Departing from any of these, or deciding to take it to production, makes it significant.

## The ADR

- **Summary:** Include the facts the screening turned on: what data, where it runs, which third parties, and any legal or contractual obligation that shaped the decision.
- **Considered Options:** Include when the design discussion set alternatives aside, or when a reviewer would ask about an obvious one.
- **Risks:** Add a `## Risks` section holding the five most serious risks at most, worst first, as `{What could go wrong}: {treatment}.` Propose each treatment yourself. A risk the user accepts untreated reads `accepted` with their reason. Something you could neither settle nor sensibly assume becomes a risk prefixed `Open:`.
- **Frontmatter:** `status` is `proposed` until the user accepts the draft. `owner` is the person accountable for the decision and its risks, assumed to be the user until they name someone else.

```md
---
status: proposed
owner: Sam Rivera
---

# Store uploaded invoices in a private S3 bucket in eu-central-1

Customers will upload supplier invoices, which hold personal and financial data. They go in a private S3 bucket in eu-central-1, beside the existing application, because customer contracts require EU storage and AWS is already an assessed supplier.

## Considered Options

- Database BLOB columns: backups and restores slow down as files accumulate.
- Azure Blob Storage: adds a second cloud supplier to assess.

## Risks

- A misconfigured bucket exposes invoices publicly: public access blocked at the account level, downloads only through short-lived signed URLs.
- Invoices outlive the seven-year contract term: a lifecycle rule deletes them at seven years.
- A regional outage makes invoices unavailable: accepted, since customers can wait a day for a download.
- Open: restoring a deleted invoice from versioning is untested.
```
