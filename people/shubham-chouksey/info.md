# Shubham Chouksey

- **Role:** Senior Software Engineer at [New Relic](https://www.newrelic.com/) (Hyderabad, India) — promoted May 2026 (Software Engineer 2, August 2024 - May 2026)
- **Email:** shubhamchouksey1998@gmail.com
- **GitHub:** [ShubhamChouksey123](https://github.com/ShubhamChouksey123)
- **LinkedIn:** [contact-shubham-chouksey](https://www.linkedin.com/in/contact-shubham-chouksey/)
- **Portfolio:** [shubhamchouksey123.github.io/portfolio](https://shubhamchouksey123.github.io/portfolio/)
- **Education:** B.Tech, Indian Institute of Technology (IIT), Patna (2017 - 2021)

## Work Experience

This matches the trimmed bullets in `cv.tex` (kept in sync — update both together). The full, untrimmed detail this was distilled from lives in the FY26 performance review material (see Notes below) if more context is ever needed.

### Senior Software Engineer — New Relic (May 2026 - present)

- Promoted to Senior Software Engineer for technical leadership and reliability engineering; continuing to own the Secrets Store platform with expanding architecture scope.
- Designed a multi-agent Spec-Driven Development (SDD) workflow with Claude Code (research agent, planning step, dev/test agents, and an automated spec-drift review step), now standardized team-wide, driving a ~20% productivity gain.

### Software Engineer 2 — New Relic (August 2024 - May 2026)

- Built and owned the Secrets Store platform (three-layered encryption, 30K RPM throughput, high availability, low latency).
- Built an internal REST API and a customer-facing GraphQL API for the Secrets Store, holding a 99.99% SLA across availability, latency, and error rate.
- Designed a Signing and Verification platform from scratch: key generation/rotation APIs, JWKS distribution via AWS S3 and Cloudflare CDN, and audit logging, with >90% test coverage.
- Built and maintained most of the Secrets Store infrastructure as Terraform-managed IaC — database, S3 buckets, AWS KMS keys, and New Relic alerts/service levels.
- Maintained 100% on-call availability and zero Sev 1-3 incidents across 197 merged PRs (82.8% merge rate); resolved a recurring connection-pool-exhaustion incident.
- Performed 200+ code reviews (~45% of the team's total pull requests), mentoring engineers on code quality, architecture, and observability.
- Used AI-assisted tools throughout day-to-day development, code review, and documentation work.

### Associate Team Lead — Cognam (June 2023 - July 2024)

- Led design and development of a blockchain-based backend driving over $1 billion in monthly revenue for a leading international payment processor.
- Managed a 6-member back-end team — sprint planning, task allocation, and stakeholder management in an agile/scrum setup.

### Software Engineer — Cognam (June 2021 - May 2023)

- Delivered 30+ scalable APIs for a bank's enterprise mobile app: registration, login, profile updates, money transfers, and notifications.
- Built a block-reader system syncing a database with blockchain at up to 100,000 transactions/sec, adding decentralized capability to traditional banking systems.
- Automated ML-powered KYC on the Issuer Server, cutting manual work by 95%.

## Extended achievements (not in `cv.tex` — no room on a 1-page resume, but real and verified; source for LinkedIn and interview prep)

Pulled from `/Users/schouksey/Documents/personal-projects/behavioral-interview-prep` (read in full 2026-11-04). These are additional real stories/metrics beyond what's already in the Work Experience section above — use them for LinkedIn's Experience section (which has more room than the resume) and keep them in mind for interviews.

- **"Review Roulette"** — unprompted, created a fortnightly peer-review session plus a shared PR-status sheet to fix an unowned code-review backlog; mean time-to-merge dropped from 5 days to 3-4 days.
- **Public-key CDN cost optimization** — built a quantified cost model for serving ~100M requests/month of public keys (S3 direct: $48.58/mo, CloudFront: $83.64/mo, Cloudflare: $10.49/mo flat-rate) and chose Cloudflare — 4-5x cheaper than S3, ~8x cheaper than CloudFront, while also winning on performance and security (not a cost/quality trade-off).
- **Hot-path sidecar architecture pivot** — drove a full architecture pivot (CDC-only pipeline → event-driven sidecar with Bulk API bootstrap) after a downstream team needed sub-10ms access the original design couldn't hit; formally defended the new design against real pushback in a design review and won.
- **REST API Usage Guidelines documentation** — authored a 32-section internal doc, 1,511 views, revised 66 times; became the standard onboarding reference for other teams.
- **More specific technical depth than the resume's generic phrasing**: EdDSA (Ed25519) key signing, a two-tier Fine-Grained Access Control (FGA) authorization model, the Guava `Striped<Lock>` concurrency pattern, and HikariCP connection-pool tuning.
- **RCCA authorship** — has authored and driven resolution of multiple RCCAs (Root Cause Corrective Action) at New Relic, on top of the specific connection-pool-exhaustion incident already noted below.
- **Team context**: on New Relic's IAM (Identity and Access Management) team directly — not just adjacent to identity/access work.
- **Design-doc authorship**: has authored several CDDs (Change Design Documents), IDDs (Implementation Design Documents), and DACIs — the hot-path sidecar pivot above is one example of this, not a one-off.

**Nuance to keep straight if asked directly in an interview** (not a contradiction with the resume, but a detail to get right): the connection-pool-exhaustion incident involved two root causes. Shubham's fix (credential-cache pre-warming + striped locking) addressed the query-spike mechanism; a teammate found a second, deeper structural bug (duplicate HikariCP pool initialization) three weeks later. Say "I diagnosed and fixed one mechanism; a teammate found the other" rather than implying full solo resolution.

## CV variants

- `cv.tex` — primary resume, published by CI as the default (`make`).
- `cv-long.tex` — expanded/verbose variant with the same structure; build with `make NAME=cv-long`.

## Keyword shortlist for cv.tex (ATS / recruiter screening at product companies)

Candidate keywords for the Skills section (and, where relevant, Work Experience bullets) in `cv.tex`, aimed at ATS/recruiter screening at product-based companies (Google, Salesforce, Meta, Amazon, Microsoft-style bars). Checked items (`[x]`) are already present in `cv.tex` today; unchecked are candidates to shortlist. Mark the ones you want added, and note any that aren't actually true of your experience — don't add a keyword you can't back up in an interview.

### Languages
- [x] Java
- [x] Python
- [x] JavaScript
- [x] SQL
- [x] C/C++
- [ ] TypeScript
- [x] Go — less than 6 months hands-on experience at Cognam (not primary language)
- [ ] Kotlin

### System design & architecture
- [x] System Design — in "Some More Skills"
- [x] Distributed Systems — in "Some More Skills"
- [x] Scalability — in Skills ("Some More Skills")
- [x] High Availability — in "Some More Skills" and Work Experience bullet
- [x] Low Latency — "low latency" in Work Experience bullet (Skills list still says "High Availability" only, not "Low Latency" itself)
- [ ] Fault Tolerance
- [x] Concurrency / Multithreading — Guava `Striped<Lock>` pattern; see "Extended achievements" above (not in `cv.tex`, 1-page constraint)
- [x] Event-Driven Architecture — "event-driven secret propagation" in Work Experience bullet
- [ ] Caching (Redis/Memcached)
- [ ] Load Balancing
- [ ] Rate Limiting
- [ ] Idempotency
- [ ] Data Modeling
- [ ] Database Sharding / Partitioning
- [ ] Object-Oriented Design (OOD)
- [x] Design Patterns
- [x] Microservices

### Cloud & infrastructure
- [x] AWS — confirmed 2026-11-04, specific products used: AWS KMS, AWS Aurora PostgreSQL, AWS S3, AWS IAM
- [x] GCP
- [ ] Azure
- [x] Kubernetes — confirmed real hands-on experience 2026-11-04; in Skills ("Technologies \& Tools")
- [x] Docker
- [x] Terraform — in Skills ("Technologies \& Tools") and Work Experience bullet
- [x] Infrastructure as Code (IaC) — "provisioned via Terraform" in Work Experience bullet
- [ ] Serverless / Lambda
- [ ] Service Mesh

### APIs, data & messaging
- [x] RESTful APIs — in Skills ("Technologies \& Tools") and Work Experience bullet
- [x] GraphQL — in Skills and Work Experience bullet
- [ ] gRPC
- [ ] Protocol Buffers
- [x] Kafka
- [ ] Event Streaming
- [x] Change Data Capture (CDC) — "CDC" in Work Experience bullet (not yet in Skills)

### Databases
- [x] MySQL
- [x] PostgreSQL — "PostgreSQL" appears in the Work Experience bullet, though the Skills row still says "Postgres"; confirmed 2026-11-04 specifically as AWS Aurora PostgreSQL
- [x] MongoDB
- [ ] Redis
- [ ] DynamoDB
- [ ] Elasticsearch
- [x] Database Indexing / Query Optimization — confirmed real hands-on experience 2026-11-04

### Security
- [x] OAuth2 / OIDC — confirmed real hands-on experience 2026-11-04 ("OAuth 2.0" in Skills); note this supersedes the "no OAuth2/OIDC experience" gap disclosed in the Rubrik cover letter, which was written before this was confirmed
- [x] JWT — confirmed real hands-on experience 2026-11-04; in Skills ("Technologies \& Tools")
- [x] Encryption (AES/RSA) — "three-layered encryption" in Work Experience bullet (AES/RSA not spelled out)
- [x] Key Management (KMS) — "AWS KMS" in Work Experience bullet
- [x] IAM — on the IAM team at New Relic directly (confirmed 2026-11-04); also backed by the two-tier Fine-Grained Access Control (FGA) authorization model in "Extended achievements" above, and by hands-on use of AWS IAM specifically (confirmed 2026-11-04)
- [ ] Zero Trust
- [x] Role-Based Access Control (RBAC) — confirmed real hands-on experience 2026-11-04; in Skills ("Some More Skills")

### Reliability & observability (SRE-flavored — strong fit given on-call/reliability content already in Work Experience)
- [x] Site Reliability Engineering (SRE) — in "Some More Skills"
- [x] SLA / SLO / SLI — confirmed real hands-on experience with all three (not just SLA) 2026-11-04; "99.99\% SLA" in Work Experience bullet
- [x] Observability — confirmed 2026-11-04 as good hands-on depth across the full stack: Logging, Metrics, Events, and Traces; in Work Experience bullet
- [x] Monitoring & Alerting — confirmed good hands-on depth 2026-11-04; in Skills ("Some More Skills")
- [x] Incident Management — in Skills ("Some More Skills")
- [x] Logging — confirmed real hands-on experience 2026-11-04
- [x] Metrics — confirmed real hands-on experience 2026-11-04
- [x] Distributed Tracing / Traces — confirmed real hands-on experience 2026-11-04
- [x] Events (telemetry) — confirmed real hands-on experience 2026-11-04
- [x] Postmortems / Root Cause Analysis (RCA) — confirmed 2026-11-04: has authored and resolved multiple RCCAs (Root Cause Corrective Action) at New Relic
- [x] CI/CD

### Testing & quality
- [x] JUnit
- [x] Unit Testing
- [x] Integration Testing — confirmed 2026-11-04: current work at New Relic is increasing integration test coverage
- [x] Test-Driven Development (TDD) — confirmed real hands-on experience 2026-11-04; in Skills ("Some More Skills")
- [x] Mocking (Mockito) — confirmed 2026-11-04: writes JUnit tests with Mockito
- [ ] Static Analysis

### Practices & collaboration
- [x] Agile / Scrum — "agile/scrum" in Cognam Work Experience bullet
- [x] Technical Design Docs / RFCs — confirmed 2026-11-04: has authored several CDDs (Change Design Documents), IDDs (Implementation Design Documents), and DACIs at New Relic
- [x] Code Review — literal phrase in Work Experience bullet ("Performed 200+ code reviews...")
- [x] Mentorship — "mentoring engineers" in Work Experience bullet
- [x] AI-Assisted Development / AI Tools — in Skills ("Some More Skills") and Work Experience bullet
- [x] Claude Code — "with Claude Code" in the new multi-agent SDD Work Experience bullet
- [x] Spec-Driven Development (SDD) / Multi-Agent Workflows — same bullet
- [x] Cross-functional Collaboration — confirmed real hands-on experience 2026-11-04; also backed by the hot-path sidecar pivot (defended design against the Ingest team) and the REST API Usage Guidelines doc adopted by other teams, both in "Extended achievements" above

### Keyword form variants (deliberate — same concept, different surface form, to hedge against exact-match ATS parsers)
- [x] "API" (singular) — "an internal REST API and a customer-facing GraphQL API" in Work Experience; "API Design" in Skills
- [x] "APIs" (plural) — "key generation/rotation APIs" (Work Experience), "scalable APIs" (Cognam bullet), "RESTful APIs" (Skills)

## Notes

Source of truth for work history is the FY26 performance review material
(`/Users/schouksey/Documents/work/learn/performance-review`) — pull from there when
updating the New Relic bullets in `cv.tex`, and sanitize out internal-only details
(Jira/DACI ticket IDs, internal PR links, internal tool names) before adding to the CV.
