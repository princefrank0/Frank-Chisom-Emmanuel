# A data leak that wasn't ours: attributing a breach to a third party

**Role:** DFIR lead · **Tooling:** breach intelligence (Have I Been Pwned), threat actor posting analysis, open-source reporting · **Environment:** a university notified of a data leak by its national cybersecurity regulator (client details withheld)

## Summary

A national regulator notified a university that its data had appeared in a threat actor's posting, and the university asked for a DFIR process to be triggered. Before treating the university's own network as breached, I tested the alternative: that the data came from somewhere else. It had. The records came from a breach of a third-party e-learning platform, and the university's infrastructure was not compromised.

## Approach

**1. Triage and containment first.** The response plan covered containment, scoping, the regulator's notification duties and data protection law, evidence handling with chain of custody, and the sources to examine: EDR telemetry, SSO and identity provider logs, and BI tool exports.

**2. Look at what was actually leaked.** The posting was attributed to a known data-extortion group. The university's exposure came down to **two student email addresses** in the posted data.

**3. Find where those records came from.** Both addresses appeared in a breach of a third-party e-learning platform, about 1.4 million customer records, confirmed through breach intelligence and public reporting. Students had registered on that platform with their university email.

**4. Conclusion.** The university was an **affected third party, not the breached entity**. Its systems held no evidence of compromise linked to the posting.

## Communication

The update for the client's stakeholder was written for a non-technical reader: what happened, why the university was not breached, and what to do next.

## Recommendations

- Password resets for affected users, and guidance against reusing university credentials on outside platforms
- A full domain check in breach intelligence to find every university address in known breaches
- A preliminary incident report to the national CERT, since notification duties can apply even when the breach is elsewhere

## Lessons

- Test "it came from somewhere else" before treating the client as breached. It is quicker to rule out, and it changes the whole response.
- Institutional email addresses on outside platforms create exposure that is not the institution's own breach, but is still its problem.
- Regulators need a clear statement of what was and was not compromised, with the evidence for each.
