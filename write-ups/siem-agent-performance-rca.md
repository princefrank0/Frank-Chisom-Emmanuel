# Was it the SIEM agent? Evidence-based root cause for a production slowdown

**Role:** Investigator and report author · **Tooling:** FortiSIEM, Windows performance data, application monitoring · **Environment:** payment processing servers at a financial institution (client details withheld)

## Summary

Production servers behind two payment services slowed down badly. The client's system administrators assumed the SIEM agent was responsible and uninstalled it from the affected servers without consulting the SOC. I investigated, showed that the agent was not the cause, and wrote the incident report that set the record straight.

## The evidence

**1. The slowdown continued after the agent was removed.** Servers with the agent uninstalled stayed degraded. If the agent were the cause, removing it would have fixed them.

**2. Servers still running the agent performed well under heavy load.** Two servers that kept the agent each handled about 1.7 to 1.8 million requests at roughly 170 to 180 ms average response time, with a success rate of about 99.9%.

**3. Another process was consuming the resources.** On the degraded servers, `java.exe` (the payment application's runtime) was the dominant CPU and memory consumer. The agent's own usage was minor.

Put together, the agent was present on healthy servers and absent from degraded ones. The variable that tracked the slowdown was the application.

## The report

The report used the client's incident template:
- detection table and incident description
- evidence section with annotated screenshots, ordered so the decisive comparison (degraded without the agent, healthy with it) came first
- containment, eradication and recovery, and post-incident recommendations

**A correction during drafting:** two screenshots had been read the wrong way round. Once corrected, the evidence section was rewritten so each claim pointed at the right image with its metrics. In a report meant to settle a dispute, one misread figure undoes the rest.

## Recommendations made

- Reinstall the agent, since removing it had left the servers unmonitored without fixing anything
- Investigate the Java application's resource use (heap size, thread pools, garbage collection, recent releases)
- Route future changes to security tooling through the SOC, so monitoring is not removed during an incident

## Lessons

- When security tooling gets blamed, the fastest defence is a controlled comparison: with and without, under the same load.
- Removing monitoring during an incident costs visibility exactly when you need it.
- Evidence order matters. Lead with the comparison that answers the question.
