---
name: security-risk-assessment
description: Screen a change for security significance and, once a significant change's design is settled, record its security risk assessment as an ADR. Use when starting a new project or prototype, or when a change alters where something is deployed, what data is stored or where, which third parties receive data or access, how authentication or access control works, how data is backed up and recovered, or removes a security control. Also use for an ISO 27001 risk assessment or significant change.
---

# Security risk assessment

A **significant** change alters the risks a system carries, and is risk-assessed before it happens. The ADR this skill produces is the record a reviewer or auditor reads; where ISO 27001 applies, it meets clause 8.2 and control 5.8. A **routine** change alters what a system does while leaving how it is built, hosted, and exposed as it was, and needs no record.

The user's attention is the scarce resource. You do the assessment; they make only the **consequential** decisions.

1. **Screen** the change against the criteria below, reading the repository and conversation for the facts. A routine change ends this skill unmentioned: carry on with the request.
2. **Hold until the design is settled:** the user has chosen an approach or asked for it to be built. While the design is still open, tell the user once, in a sentence, that the change will need a risk assessment before it is built. Then do the design work they asked for and let the fired criteria's considerations inform it.
3. **Assess** the design once it is settled and before it is built. Settle the considerations of every criterion it fires, from the repository and conversation, and work out the controls it needs and the risks it leaves. Where they leave something open, assume what the user most likely intends.
4. **Ask** about the consequential decisions the assessment turned up, in one message that opens with a line saying why the change needs a risk assessment. A decision is consequential when either answer would be costly to change later: a control that adds real work, a serious risk left untreated, or a gap no sensible assumption fills. Put each in a few sentences: the decision, your recommendation, and what the other answer costs, so "as recommended" is a full reply. Decide everything that is cheap to change either way yourself. With nothing consequential, skip this step.
5. **Record** the assessment and the user's answers as an ADR, using [writing-adrs](../writing-adrs/SKILL.md) extended as described under "The ADR". Save it as `accepted`, and tell the user its path in a line.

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

## The ADR

- **Summary:** The shape of the intended design, in two short paragraphs. The first says what the system is, where it runs, and who can reach it; the second says what data it holds, whose, and how sensitive, including any it may capture by accident. Name the third parties that receive the data, and any legal or contractual obligation that shaped the decision. Implementation detail, such as a hosting plan or the exact contents of a file, is built, not recorded; specific measures belong under Controls.
- **Considered Options:** Include when the design discussion set alternatives aside, or when a reviewer would ask about an obvious one. An option rejected because it was less secure records what the design deliberately leaves out.
- **Controls:** A `## Controls` section, one line per control as `{The control}: {the risks it mitigates}.`, ordered by the seriousness of what it mitigates. A control is a measure this decision actively puts in place: a check the system makes, a restriction it enforces, or data it deletes. Controls serving one purpose share a line, named by what they do together. Something the design simply doesn't do, such as holding a key it has no use for or sending a token to the page, is no control; when leaving it out was a real choice, it is a Considered Option. Standing practice, such as testing or secure cookie settings, and platform defaults are built, not recorded. Propose each control yourself. End with a line prefixed `Open:` for each risk whose control you could neither settle nor sensibly assume.
- **Accepted risks:** An `## Accepted risks` section, one line per risk as `{What could go wrong}: {why it's accepted}.`, for risks plausible over the system's life and costly enough that the owner should accept them knowingly. A risk that rests on users doing the right thing, such as keeping real data out of what they publish, is accepted rather than controlled. Give each its reason, taking the user's where step 4 asked for one.
- **Consequences:** Leave this section out; a downside the change accepts belongs in Accepted risks.
- **Frontmatter:** `type: security risk assessment` marks the ADR as an assessment's record rather than an ordinary decision. `status` is `accepted`, since the user made the consequential decisions before it was written. `owner` is the person accountable for the decision and its risks, assumed to be the user until they name someone else.

```md
---
status: accepted
owner: Sam Rivera
type: security risk assessment
---

# Store uploaded invoices in a private S3 bucket in eu-central-1

Customers will upload supplier invoices, which hold personal and financial data. They go in a private S3 bucket in eu-central-1, beside the existing application, because customer contracts require EU storage and AWS is already an assessed supplier. Only the application reads and writes the bucket, and a signed-in customer downloads only their own invoices.

## Considered Options

- Database BLOB columns: backups and restores slow down as files accumulate.
- Azure Blob Storage: adds a second cloud supplier to assess.

## Controls

- Public access blocked at the account level: a misconfigured bucket exposing invoices publicly.
- Downloads through signed URLs that expire after five minutes: a forwarded or leaked link exposing an invoice.
- A lifecycle rule deleting invoices at seven years: invoices outliving the contract term.
- Open: restoring a deleted invoice from versioning is untested.

## Accepted risks

- A regional outage makes invoices unavailable: customers can wait a day for a download.
```
