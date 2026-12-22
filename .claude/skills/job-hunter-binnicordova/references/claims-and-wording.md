# Claims and wording

The sources of truth, in order: the current `public/Binni_Cordova_Resume.pdf`, what he confirmed
in conversation (memory notes and `scripts/confirmed_terms.txt`), then nothing. When this file and
the PDF's header comment in `resume/resume.html` disagree, the comment and memory win.

## The role boundary (memory: architect-role-boundary)

His process is: he proposes a design, a software architect validates it, they refine it together,
he implements it. So write "Propose and implement ... refining designs with a software architect".

Never: "Architect" as a verb or title, "Mobile/Solutions/Software Architect", "leads architecture
reviews", "Solutions architecture". Allowed: "offline-first architecture" (a pattern), the TECSUP
Certificate in Software Architecture (a credential), lowercase "software architect" naming the
person who validates his designs, "design reviews". The phrase "architecture reviews" only where a
posting keyword gate truly needs it, as "bring designs to architecture reviews".

"Rebuilt", not "Redesigned". The offline-first rebuild ran "while 1,500+ sellers kept using the
app"; never "zero downtime". Mentoring is confirmed for Itaú and Platanitos only, and leading a
team for Platanitos only. Do not extend either to Coca-Cola or NFL+, and do not expand mentoring
into "manage".

## Interest-only terms

For a skill the posting asks for and he lacks:
- One sentence, in the Summary only, next to the real equivalent. Not in Skills, not in a bullet,
  not in Keywords as experience.
- Vary the verb across sentences ("Eager to add", "Wants to grow into", "Ready to apply the same
  workflow with") so it does not read as one repeated line. Three or four sentences at most; if
  you need more, the verdict was SKIP, say so.
- Group related items in one sentence ("Docker, Kubernetes, and Terraform") when they belong
  together.

Always interest-only if the posting asks: Backend-for-Frontend, Codex, Cursor,
React Native New Architecture (JSI, TurboModules, Fabric), Kubernetes, Turborepo, Detox,
SSL/certificate pinning, Fastlane, Xcode Cloud, GitHub Copilot, FastAPI, Pydantic, pytest,
embeddings/vector search/RAG (pgvector), eval sets, LLM tracing (Langfuse, LangSmith), on-call.
Python and Docker are confirmed since 2026-12-20 (a Python service in production, Docker
containers; TypeScript stays his main language) and sit in the base PDF's Skills. Anything else that is not in the
PDF or confirmed (NestJS, Azure, PostgreSQL, PHP, Kafka, Terraform ...) follows the same rule.
`audit.py` fails a build that puts any of them outside the Summary.

## Equivalents that are real

Jenkins, Bitrise, GitHub Actions and EAS for Fastlane. Claude Code and a Claude Agent
SDK multi-agent system for GitHub Copilot or "AI coding tools". Serverless event-driven AWS
microservices for containerized services. AWS API Gateway, SNS/SQS, Cognito, KMS and CloudWatch
for their Azure counterparts. Datadog and CloudWatch for other observability tools.

## Numbers

Every number is in the PDF or the results ledger below. Copy it exactly (1,350,000+ orders, 1,500+
sellers, 100,000+ users, 90%+ coverage, 13 apps). A derived figure (for example "7+ years of React
Native", counted from Mar 2019) needs a `#number` line in the keywords file and a sentence in the
report. Do not round up, and do not invent a new metric.

Say whose number it is. A figure can belong to him, to his team, or to the product today, and each
is worded differently: "zero to 500,000+ downloads by Dec 2021 (1,000,000 today)" is honest and also
shows the work lasted. "Surpassed 1,000,000 downloads" read as his result and was wrong.

## Own apps and the App Store

He has 16 apps (2026-11-06; the base PDF still says 13): 3 run Claude Opus 5.5 with Vision Camera and
LLM features, and 13 React Native and Expo apps were built alone to test different architectures and
paradigms. Which store carries the 3 is not confirmed. None of the 13 could be found on the App Store
(memory: app-store-presence-unverified). Omit the App Store link and any claim of releasing his own apps to the
App Store until he supplies a developer URL. Releases at employers (TestFlight, App Store Connect
on the Itau app) are confirmed skills and may be stated.

## Style

- Plain, specific, evidence over adjectives. Avoid: passionate, leverage, spearhead, robust,
  seamless, cutting-edge, results-driven, synergy, "startup mindset", "bias for action".
- Canadian spelling (optimized, enrolment), "Full-Stack" hyphenated, numerals for counts,
  "Certificate" for TECSUP, language levels Basic / Intermediate / Advanced / Native.
- Typography: only plain ASCII punctuation. No em dash, en dash, curly quotes, ellipsis, middle
  dot, non-breaking space. Keep accented letters (Itau must be written Ita&uacute; in HTML,
  Tecnologico as Tecnol&oacute;gico). `audit.py` enforces this on the PDF text layer.
- Harvard layout: two-line entry heading (employer and place, title and dates), italic descriptor
  line under each role, bullets of at most two lines, 10pt Times, 2 pages.
- Education stays. Employers, titles and dates are never edited. Languages: keep Spanish and
  English; keep French when the posting serves French speakers; drop the rest if the posting
  does not use them.

## What to cut when the posting does not ask

Native Swift/Kotlin detail on a pure React Native posting, Jira, JasperReports, SQL, Google Cloud
and Firebase, New Relic, CodePush, on-device AI, WebSockets, Redux/Recoil lists, unrelated
packages, Italian and German. Keep React Native, Expo, TypeScript and AWS prominent whenever the
posting is anywhere near them. Never cut an employer to save space; trim its bullets.

## Presentation rules

From a career coach's review of the Abby Care variant (2026-11-02). They apply to every variant.

**Bullets.** Verb, what he did, how, what changed. "Took offline ordering from zero to 500+ orders a
month after the September 2026 production release, with 10% of sellers on the new app" beats
"Responsible for the offline module". Context about the product belongs in the italic descriptor;
bullets hold what he did about it.

**Ownership, not titles.** Things he did: proposed designs refined with a software architect, code
reviewer at Coca-Cola, owned store releases and mentored at Itaú and Platanitos, led three
developers at Platanitos. A reviewer asking for "technical leadership" or "architecture decisions"
gets exactly this and no more: a reference check is worth more than a stronger verb.

**Agents with their results.** Since 2026-12-07 the base leads with agents for FDE and AI roles.
State each with its real result: support tasks automated with a Claude multi-agent system, and a
multi-agent system he trained and configured that took Jira tickets and released fixes on its own.
In the Coca-Cola role the offline rebuild stays the first bullet (its number is the strongest); the
agent bullets follow it. On `#mobile-first` variants AI is a complement and sits lower.

**Earlier roles.** Name the stack, the team and the result. Where a role has no number, ask him;
do not invent one, and say so in the report if the answer is that none exists.

## Results ledger

Confirmed by him on 2026-11-02 (memory: confirmed-leadership-and-impact). Use this wording. If the
PDF and this table differ, ask him which is current.

| Role | Say | Never say |
|---|---|---|
| Coca-Cola | Offline orders from zero to 500+ a month after the Sep 2026 release, 10% of sellers on the new app. Claude AI support agents took over the team's support responsibility, moving its effort to development. Settled 2026-12-20 (supersedes 2026-12-07): a team of 9 Claude agents he trained and ran on Multica took on 346 Jira tickets in 1,434 runs, Aug 14 to Dec 14 2026, 97.4% of runs without failure. The human step is mixed by risk: low-risk tickets with a clear definition shipped on their own, he reviewed and merged the rest. Guardrails: read-only production access, no commit approved without a real-device recording. The role ENDED: Apr 2025 - Dec 2026, past tense. | 1,350,000+ orders as the result of his rebuild (that is the platform's volume). "All" support tasks, unless he can name them. People leadership. "3,500+ runs". "No human in the loop" for every ticket. |
| NFL+ | Native Android module adding the NFL+ catalog to the Fire TV home screen. Stabilized the video player. Recoil to Jotai. The NFL app grew from 50M+ to 100M+ downloads "during his time". | That he grew the app. A startup or memory percentage: he has none. |
| Itaú | Joined at the start and helped build the ITU app: zero to 50,000+ downloads by Feb 2024 (100,000+ today). Owned store releases, mentored new engineers. The descriptor's 100,000+ users is the app today. | That he built it alone, or took it to 100,000+. |
| Platanitos | Ran discovery with the business team, demoed to leadership, wrote the estimates they signed off on (confirmed 2026-12-20; his only employer with client-style discovery, the other is BrasPer). Led a team of three through the migration. Zero to 500,000+ downloads by Dec 2021 (1,000,000 today). Owned store releases, mentored the team. | "Surpassed 1,000,000 downloads" as his result. |
| GPI Group | The employer is GPI Group (Gruppo GPI); NGH is its product. 500+ forms for patients' hospital records used by doctors, in a system that started with none, with Angular 2, Bootstrap, and SQL. | NGH as the company. |

Also confirmed (2026-11-06, no employer named, so Summary and Skills only): LangGraph, LangChain, and LLM APIs (Claude, DeepSeek) called from TypeScript in a shipped product. Python for AI work was not confirmed.

Still open: the "3,000+ hospitals and clinics" figure. A GPI page says NGH, Patidok and WebHospital
are installed in 150+ facilities in Europe, so confirm it with him before leaning on it.
