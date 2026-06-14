Summary of changes:
I applied the same boolean grouping fix to the Spring repository query, the standalone H2 query, and the Oracle reference package. I also removed artificial request latency, added basic status/page/pageSize handling , Search and status changes now reset pagination to page 1.Groups search conditions together then applied status fileter togther outside that group

What I chose not to change:
I did not replace the native SQL with pageable Spring Data queries or redesign the API response shape. That would be a bigger refactor than this patch needs. I also did not run `npm audit fix`; npm reported 3 vulnerabilities, but dependency upgrades can change behavior and deserve a separate review.

Biggest remaining risk:
The backend still fetches every matching task and paginates in memory. That is acceptable for the tiny H2 demo data, but it will become slow and memory-heavy as real task volume grows.

Tools/AI used:
Used Codex to inspect the full stack, edit the focused patch, run `npm install`, build the Vite frontend, run the Maven backend verification, start both local servers, and probe the API behavior manually.
