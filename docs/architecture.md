# Technical architecture and sustainability
Status: proposed, subject to implementation decisions

## Architecture
Static-first modular web application. Candidate stack: Next.js/React/TypeScript, CSS/Tailwind and restrained animation, Zod schema validation, SVG or React Flow for graph views. No microservices, dedicated graph database or student database initially. Evaluate alternatives against performance and authoring simplicity.

Separate the experience renderer from versioned content. Suggested repository layout:
- app/ — routes, rendering and navigation
- components/ — reusable story blocks, role cards, graph and optional interactive components
- content/experiences/ — structured stories
- content/graph/ — concepts, roles, contributions, projects, impacts and edges
- content/reviews/ — revision-specific certifications
- public/media/ — optimized licensed assets or references
- docs/ — living design and governance decisions

Suggested experience fields: id, revision, title, hook, audience band, human impact, horizon, evidence, scenes, roles, concept links, classroom recognition, next step, assets, credits, review references. Graph edges include source/target IDs, relationship type, why, example and evidence. Asset metadata includes license, origin, alt text and AI/illustrative disclosure. Validate references and required fields at build time.

Use trusted, allowlisted components rather than executing arbitrary contributor-supplied code. Review custom simulations as code. Keep unpublished or uncertified material separate from the student-facing published index. CI can validate schemas and links; human certification remains necessary.

## Guided discovery delivery
Use a static course catalog and versioned course-to-experience index mapping supported course IDs (and aliases) to reviewed, published story IDs. A deterministic curated default or simple rotation can select a story; no inference call is needed. Provide a certified general fallback and clearly label related rather than exact matches. Story scenes render in an authored sequence with accessible navigation, optional skip/back/exit and no required decisions. Related stories are explicit metadata or graph-derived links shown after the ending.

Keep course selection and scene position in ephemeral client state for the MVP. No authentication, student profile database, persistent personalization, tracking identifier or collection of names, grades or career preferences. Avoid third-party trackers and minimize infrastructure logs; do not promise zero incidental network metadata. Any later persistence or analytics needs separate privacy review. The graph is a content model first; rendering a full graph is optional.

## Sustainability
Keep core student exploration free. Serve pregenerated certified content, optimized media and client-side interactions; do not require paid inference per visit. AI-assisted content development can be offline and budgeted. No hosting provider or pricing decision yet.

Set a founder-approved monthly spending ceiling, alerts, provider quotas where supported, rate limits, restricted upload sizes and graceful suspension of expensive features. Alerts alone are not spending caps. Start with static hosting; monitor actual bandwidth and storage before adding services.

Later: public monthly operating meter showing actual infrastructure/AI/media costs, donations received, remaining target and reserve. Allow donations from adults, transparent reporting and a contingency plan if funding falls short. No donation prompts targeted at minors. Establish legal/tax/payment arrangements before accepting funds; no claim of tax deductibility without appropriate status.

## Open decisions
Stack and hosting, content schema details, media production workflow, asset and code licenses, governance/quorum, accessibility testing, funding/legal structure, flagship sources and pilot methodology. These are proposals to revisit before implementation, not commitments.
