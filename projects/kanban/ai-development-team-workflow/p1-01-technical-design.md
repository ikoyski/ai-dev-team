# P1-01 — Kanban AI Development Workflow Architecture and Technical Design

**Status:** Draft for independent technical QA and coordinator review  
**Work item:** P1-01 Task 1 — Architecture, data model, API contract and file-ownership map  
**Design owner:** ChatGPT — Architect  
**Independent technical QA:** Dev1 — Claude Code  
**Coordinator review:** Claude.ai — traceability, sequencing, ownership and handoff readiness  
**Scope:** Design only. No implementation code, schema change, deployment, merge, or Kanban mutation is included in this PR.

## 1. Executive decisions

This design retains Kanban as a general-purpose board application and adds a per-board, opt-in software-development workflow profile. Existing columns and ordinary board behavior remain unchanged. Workflow data and authoritative validation belong in the backend. The browser frontend presents the workflow. MCP remains a stateless adapter over the same backend contract.

The main design decisions are:

1. **Acceptance criteria:** use a normalized, individually addressable criterion record per card criterion, not one unstructured JSON field. This supports stable source references, per-item completion, ordering, evidence, audit history and import/export remapping.
2. **Participants:** use a board-scoped participant catalog. Authenticated contributors link to existing board members and their stable Kanban user IDs. External/non-login participants may be listed but cannot authenticate, act, approve or receive permissions through catalog membership.
3. **Checkpoints:** use an extensible, controlled taxonomy for independent QA, senior review, merge authorization, test deployment, test acceptance, production authorization and production verification. These remain card metadata and activity, not new mandatory columns.
4. **Team Lead:** do not equate every Board Owner with the Team Lead. Multiple Owners are permitted. Store one explicit Team Lead user ID in the board workflow profile, and require that user to remain an OWNER.
5. **Protected decisions:** merge-to-develop authorization, test ACCEPTED/REJECTED and production-promotion authorization require both the authenticated mapped Team Lead and a cryptographically verified OAuth client ID equal to kanban-web. Unknown and MCP client IDs are denied by default. These operations have no MCP mutation tools.
6. **Senior review:** ChatGPT is the designated senior reviewer and has its own authenticated Kanban user. The Team Lead may human-operate that account to relay ChatGPT's review; record the origin as `TEAM_LEAD_RELAY` so the entry is not presented as autonomous ChatGPT activity. Developers and QA reviewers cannot record senior-review outcomes.
7. **Import/export:** extend the existing board JSON format with versioned workflow metadata. The current import path recreates cards and columns, so the implementation must remap source IDs to newly generated IDs before restoring relationships. Legacy exports remain importable.
8. **Migrations:** reserve backend Flyway V3–V6 for P1-02 through P1-05. V1 and V2 are immutable. All new migrations are additive and preserve existing data.
9. **Security gaps:** the inspected Auth Server does not issue a signed access-token client_id claim. A separately approved Auth Server change is required before protected decisions can enforce the requested positive allowlist. The Team Lead has clarified that `webtools-kanban-mcp.yaml` routes MCP requests to the API Gateway at `localhost:8090`; this bypasses Cloudflare ingress only, not the API Gateway. The MCP README routing correction is now committed on the MCP `develop` branch at [`83431569ebd7`](https://github.com/ikoyski/webtools-kanban-mcp/tree/83431569ebd71b8deaa740b47a28d6866dee5174). The correction documents MCP-to-Gateway calls and the Gateway's Eureka-backed `lb://` routes; it does not close the remaining runtime trust-path verification or signed-client-ID prerequisite.
10. **Branches:** all four service repos default to master and contain develop. The target policy is feature branches from develop, PRs into develop for test integration, and a separately authorized promotion from develop to master for production. Current CI does not yet consistently validate develop; details are in §3.

This is a design proposal for Dev1 QA and Claude.ai coordination review. The security gaps are explicit prerequisites, not permission to silently expand P1-05.

## 2. Baseline and repository inspection

### 2.1 Requirements baseline

The design uses the supplied approved requirements reference:

- Path: projects/kanban/ai-development-team-workflow/requirements.md
- Revision supplied in the task: c850fc38e4684fa2d177bae60ab68197bbdfc70b
- Retrieved file blob SHA: 8031e0b71b6653cba36e37f4cdec0017cf5c6cf4

The approved requirements revision is `c850fc38e4684fa2d177bae60ab68197bbdfc70b`. Its §17 approval block already records **Approved** by the Human Team Lead on 2026-11-27 against that exact revision. The header status line still says “In Review — Team Lead approval pending”; that header is stale metadata. This design uses the approved §17 record and does not alter the approved requirements content.

### 2.2 Source access confirmation

I confirmed source access, not merely README access. The following source material was readable and inspected.

| Repository | Branch / source ref inspected | Commit SHA inspected | Source inspected |
|---|---|---|---|
| ikoyski/kanban | master | e9ea2a7b5f311e7a40cdb2a91c26cd5d9fbe1da4 | API client, import/export orchestration, card actions, card UI/modal and Playwright workflow |
| ikoyski/webtools-kanban-backend | master | 383b819c30149c8fd3ee5d10709e6d5e7483d45d | V1/V2 Flyway SQL, entities, request/response DTOs, controllers, services, role checks, actor resolver and Maven workflow |
| ikoyski/webtools-kanban-mcp | develop | 83431569ebd71b8deaa740b47a28d6866dee5174 | README routing correction, JWT decoder/filter, request token context, backend API client, modern tool repository, legacy tool catalog/config and Maven workflow |
| ikoyski/webtools-auth | master | 6b9e294945b61a7379838e0d48f9f3f873e9f755 | Authorization server config, JWT customizer, JWK config, registered-client seeder, SecurityConfig, database migrations and Maven workflow |
| ikoyski/webtools-api-gateway | develop | 12b410c759338416bbef1d71a6e56eb47e8ffd9d | AuthenticationFilter, JwtDecoderConfig, filter tests, protected route behavior and Maven workflow |
| ikoyski/webtools-config-server | develop | 61fc094244c94e33aa6b7b082f0f88c81fe9e026 | Relevant private/public Kanban Gateway and MCP route configuration documents; private homelab configuration remains restricted |

Repository links at the inspected revisions:

- https://github.com/ikoyski/kanban/tree/e9ea2a7b5f311e7a40cdb2a91c26cd5d9fbe1da4
- https://github.com/ikoyski/webtools-kanban-backend/tree/383b819c30149c8fd3ee5d10709e6d5e7483d45d
- https://github.com/ikoyski/webtools-kanban-mcp/tree/83431569ebd71b8deaa740b47a28d6866dee5174
- https://github.com/ikoyski/webtools-auth/tree/6b9e294945b61a7379838e0d48f9f3f873e9f755

The four Kanban application repositories and the Gateway source were readable. The Config Server is private; only the relevant configuration documents needed to confirm the route paths were inspected, and its homelab configuration remains Team Lead-controlled. The MCP repository has no Flyway migration directory; persistence migrations are in the backend repository. No application-source access blocker is raised.

### 2.3 Shared platform architecture

The Kanban services use shared platform components for externalized configuration, Eureka service registration/discovery and API routing. Their responsibilities are distinct: Eureka supplies instance locations to load-balancer-aware callers; the API Gateway performs the HTTP routing and JWT/identity-context boundary; Config Server supplies environment-specific route and service configuration.

| Platform component | Responsibility in the architecture | Design implications |
|---|---|---|
| Config Server | Centralized external configuration consumed by services. For example, `webtools-kanban-mcp.yaml` sets the MCP API client base URL to the local API Gateway, and `webtools-api-gateway.yaml` defines private Gateway routes. | Review the environment-specific Config Server document for actual route destinations. Do not infer runtime behavior from service README files or repository defaults alone. Config Server supplies configuration, not authorization decisions. |
| Service Registry (Eureka) | Registers service instances and makes their advertised addresses available to discovery-aware clients. | Eureka does not proxy HTTP requests, act as general-purpose DNS, or authenticate/authorize callers. In the homelab, Spring Cloud Gateway uses Spring Cloud LoadBalancer to resolve its `lb://` route destinations against Eureka. MCP registers as a discoverable destination for the Gateway's `lb://webtools-kanban-mcp` route; MCP's outbound Kanban API `RestClient` does not use Eureka to resolve the backend. |
| API Gateway | Performs HTTP routing and validates JWTs on protected routes. It overwrites the current backend identity headers (`X-User-Id`, email, display name, avatar and scopes) from verified token claims. | Both Cloudflare-originated web traffic and MCP's localhost API call pass through the Gateway. The current filter does not yet sanitize arbitrary identity/client headers or inject a signed OAuth client ID; those remain explicit security requirements. Backend application authorization remains authoritative for Kanban permissions. |

The request and discovery paths differ between the homelab and Render test environments:

```text
Web client ──> Cloudflare ──> API Gateway ──> Kanban Backend
                                      └── homelab: lb://webtools-kanban-backend (Eureka)
                                      └── Render test: explicit HTTPS backend URL

MCP client ──> Cloudflare ──> API Gateway ──> Kanban MCP
                                      └── homelab: lb://webtools-kanban-mcp (Eureka)
                                      └── Render test: explicit HTTPS MCP URL

Kanban MCP ──> API Gateway ──> Kanban Backend
   homelab: http://localhost:8090/kanban-backend/v1
   Render test: https://webtools-test-api-gateway.onrender.com/kanban-backend/v1
                              └── homelab backend route: lb://webtools-kanban-backend
                              └── Render test: explicit HTTPS backend URL

Config Server supplies the environment-specific URLs and Gateway routes.
```

For the homelab deployment, MCP and the Gateway run on the same machine, so MCP calls `http://localhost:8090/kanban-backend/v1`. This bypasses Cloudflare ingress only; it does **not** bypass the API Gateway. MCP forwards the original caller token in an ordinary `RestClient` request to that Gateway URL. The Gateway's backend route then resolves `lb://webtools-kanban-backend` through Eureka and Spring Cloud LoadBalancer. The Gateway also resolves MCP itself through `lb://webtools-kanban-mcp` for inbound MCP traffic.

For Render test, the public MCP configuration disables Eureka and points MCP at the test API Gateway HTTPS URL. The public Gateway configuration also disables Eureka and uses explicit HTTPS upstream URLs for the backend and MCP. Thus Eureka/`lb://` is an internal homelab Gateway routing mechanism, not a universal service-to-service calling convention.

Cloudflare is an external ingress/proxy layer, not the system's JWT authentication boundary. Eureka provides service discovery, not identity validation; Config Server provides configuration, not authorization. The API Gateway must validate the delegated token on both the public and localhost backend paths, then replace untrusted identity headers with verified claims. The backend remains responsible for application-level authorization.

The MCP README routing correction is recorded at [`83431569ebd7`](https://github.com/ikoyski/webtools-kanban-mcp/tree/83431569ebd71b8deaa740b47a28d6866dee5174). The design reflects the checked-in private and public Config Server documents; live deployed configuration, Eureka registration/advertised addresses and direct backend reachability remain operational verification items under §4.2.

### 2.4 Current architecture confirmed from code

| Component | Confirmed ownership and source locations |
|---|---|
| Frontend | src/js/api.js is the shared REST client. src/js/app/card-actions.js and src/js/ui/card-detail.js coordinate and render card detail. src/components/modals/card-detail-modal.html is the card modal. src/js/app/data-transfer.js handles browser import/export orchestration. |
| Backend | REST controllers are under src/main/java/com/ikoyki/webtools/kanban/backend/controller. Entities, repositories, DTOs and services own persistence and business rules. BoardAccessService enforces board membership and OWNER/EDITOR/VIEWER role checks. |
| MCP | Stateless adapter. ModernKanbanToolRepository declares modern tools; LegacyMcpConfig declares legacy tools; KanbanApiClient owns backend API requests, validation and error mapping. MCP forwards the caller's bearer token instead of using a shared service account. |
| Auth Server | AuthorizationServerConfig configures token generation and claims; JwkConfig configures RSA signing and JWKS; ClientSeeder creates registered OAuth clients. |

The backend and Auth Server are Spring Boot 3.4.2 / Java 21 services. The backend uses Flyway and Springdoc OpenAPI. The MCP server is a separate Spring Boot 4 / Java 21 service. The repository contains no standalone OpenAPI contract file; the proposed contract in §8 is the design source for API documentation and DTO/controller implementation.

## 3. Branch model and current branch state

### 3.1 Per-repository branch comparison

The default branch was verified from repository metadata. Branch presence, commit SHAs and ancestry were checked using GitHub branch and compare endpoints with base=develop and head=master.

| Repository | Default branch | develop exists | master SHA | develop SHA | Relationship |
|---|---|---|---|---|---|
| kanban frontend | master | Yes | e9ea2a7b5f311e7a40cdb2a91c26cd5d9fbe1da4 | e9ea2a7b5f311e7a40cdb2a91c26cd5d9fbe1da4 | Identical; 0 ahead / 0 behind |
| Kanban backend | master | Yes | 383b819c30149c8fd3ee5d10709e6d5e7483d45d | 383b819c30149c8fd3ee5d10709e6d5e7483d45d | Identical; 0 ahead / 0 behind |
| Kanban MCP | master | Yes | a8d35469c86906d4934c5d99f7923b416826a7c1 | 83431569ebd71b8deaa740b47a28d6866dee5174 | master contains develop via the PR #13 merge commit |
| Auth Server | master | Yes | 6b9e294945b61a7379838e0d48f9f3f873e9f755 | 1835b2ece046306fbddecdee11e44a9df10b186b | master is ahead by 1 commit; develop is behind by 1 |

For Auth Server, develop at 1835b2e is the merge base and master at 6b9e294 is the one-commit-ahead merge commit titled “Merge develop: public-client refresh token fix”. Thus the feature work already on develop is included in master; master has the merge commit on top. This is not a divergent-history conflict.

The frontend and backend repositories currently have identical master and develop pointers. Kanban MCP's README correction was merged by PR #13: develop contains commit `83431569ebd71b8deaa740b47a28d6866dee5174`, and master contains it through merge commit [`a8d35469c869`](https://github.com/ikoyski/webtools-kanban-mcp/commit/a8d35469c86906d4934c5d99f7923b416826a7c1). This is a documentation-only change, not an application implementation change.

### 3.2 Target branch and environment policy

Use the same policy in all four repositories:

- master is the production/release branch and remains the GitHub default branch. Production releases are promoted here only after the Team Lead's separate production authorization.
- develop is the integration and test branch. Feature PRs target upstream develop; the test environment should run the integrated develop revision.
- Each DevN contributes through a personal fork of public repositories. The fork is `origin`; the central `ikoyski/<repository>` repository is `upstream`. Feature branches are created from the latest upstream `develop` and pushed only to the developer's fork.
- Dev1 and Dev2 have Read access to public upstream repositories and no Write permission there. They submit PRs from their forks to upstream `develop`; no feature PR targets master directly.
- A feature PR is merged to develop only after CI, independent QA, senior review and explicit Team Lead authorization for the exact PR head SHA. ChatGPT performs the merge after that authorization using the accepted shared Team Lead GitHub credential context; GitHub actor identity alone cannot distinguish human and AI-attributed work.
- Test acceptance is recorded against the deployed develop commit.
- Production promotion is a separate reviewed PR or controlled release from develop to master, using only accepted changes. The Team Lead authorizes the exact release commit SHA separately.
- Dev1 and Dev2 must use the Render test web/MCP environment for Kanban work only. They must not use homelab LAN URLs or call the LAN Backend directly. This is an operating restriction, not technical network isolation.
- Developers do not merge their own PRs. GitHub branch protections and required checks remain hard controls. Kanban records the human decision; it does not replace GitHub controls.

If develop contains unaccepted work, do not blindly merge the full develop tip to master. Use a reviewed release branch or another controlled promotion strategy that contains only accepted work, and record the exact release SHA and included cards.

### 3.3 Current CI configuration is not yet aligned

Source inspection found the following:

| Repository | Current GitHub Actions triggers | Production image publishing |
|---|---|---|
| kanban frontend | Playwright workflow push/PR targets master only | No image publish in this workflow |
| Kanban backend | Maven workflow push/PR targets master only | Docker image ikoyski/webtools-kanban-backend:latest published on push to master only |
| Kanban MCP | Maven workflow push/PR targets master only | Docker image ikoyski/webtools-kanban-mcp:latest published on push to master only |
| Auth Server | Maven workflow push/PR targets develop and master | Docker image ikoyski/webtools-auth:latest published on push to master only |

Therefore, current PRs targeting develop do not trigger frontend/backend/MCP CI workflows. Auth Server already triggers on develop and master, but its Maven/Sonar command also depends on `SONAR_TOKEN`, which is unavailable to fork PR workflows. The target model is:

- Run secret-free compile/build/unit/integration checks on every PR to upstream develop and master, including PRs opened from forks. These jobs must use minimal read-only `GITHUB_TOKEN` permissions and must not require repository secrets.
- Split SonarCloud analysis from the secret-free build/test job. Run Sonar only on trusted upstream branch pushes or other trusted events where secrets are available. Do not run fork-controlled code in `pull_request_target` with secrets.
- Configure the repository's first-time contributor workflow approval policy; a maintainer may need to approve the first fork workflow run. This approval is an Actions safety gate, not a replacement for QA or Team Lead merge authorization.
- Preserve Docker image publishing only on pushes to master. Never publish a fork PR or develop test build as the production `latest` image. Test deployments must use a distinct service/tag and must not overwrite production artifacts.
- Auth Server already has develop/master branch triggers, but its fork-PR workflow must still avoid attempting the secret-dependent Sonar step when `SONAR_TOKEN` is unavailable.

The frontend README documents a Render test URL and test API/Auth environment, but no checked-in render.yaml was found in the inspected source tree. The exact Render service branch settings were not verified in this task because the Render workspace was not selected for read access. Thus master-as-production and develop-as-test are the approved target branch convention and are supported by the Docker publish rules; the live Render branch-to-service mapping remains an operational verification item. Do not claim that current Render services are already configured to deploy those exact branches.

**Proposed card update:** add an implementation task to align CI with develop and make fork PRs secret-safe. At minimum, update frontend Playwright and backend/MCP Maven triggers to include develop and master; keep Auth's branch triggers and split its Sonar step from fork-safe build/test. All fork PRs must receive meaningful secret-free checks; Sonar runs only on trusted upstream events; Docker publishing remains master-only. Configure first-time contributor workflow approval and minimal read-only token permissions. Add verification of the live Render test/prod branch mapping as an operational prerequisite to the first test deployment.

## 4. Current-state findings that constrain design

### 4.1 Board Owner is not uniquely the Team Lead

The backend BoardRole enum has VIEWER, EDITOR and OWNER. BoardAccessService.requireAtLeast compares the membership role. BoardMemberService permits an OWNER to add members and update other members' roles; more than one OWNER can exist. Therefore OWNER is a board-administration role, not a unique Team Lead identity.

**Decision:** store one team_lead_user_id in the board workflow profile. That user must have current OWNER membership on the same board. Protected decisions require the authenticated actor to equal this exact mapped user and the user's current role to remain OWNER. A different OWNER is not a Team Lead solely by being an OWNER. Transfer of the Team Lead mapping is a separate audited OWNER action. The mapped Team Lead cannot be removed or demoted until the mapping is transferred.

### 4.2 Backend actor resolution relies on trusted API Gateway context

AuthUserArgumentResolver reads X-User-Id, X-User-Email, X-User-Display-Name and X-User-Avatar-Url. Its source comments say the API Gateway replaces these values after JWT validation. UserProvisioningService similarly assumes the central UUID comes from a trusted gateway. The inspected backend POM does not include the OAuth2 resource-server starter, and its source tree contains no backend JWT resource-server security configuration. This is consistent with an architecture in which the gateway is the JWT authentication boundary and the backend consumes gateway-asserted identity context.

The Team Lead clarified that Config Server's `webtools-kanban-mcp.yaml` configures MCP to call the API Gateway at `localhost:8090`, because MCP and the Gateway run on the same homelab machine. Thus the MCP request bypasses Cloudflare ingress, but it does **not** bypass the API Gateway in its intended configuration. The request paths converge at the Gateway:

- Web client → Cloudflare → API Gateway (:8090) → Kanban Backend
- MCP server → API Gateway (`localhost:8090`) → Kanban Backend

The MCP README's prior direct MCP-to-backend routing description was corrected in develop commit [`83431569ebd7`](https://github.com/ikoyski/webtools-kanban-mcp/tree/83431569ebd71b8deaa740b47a28d6866dee5174) and merged to master by PR #13 at [`a8d35469c869`](https://github.com/ikoyski/webtools-kanban-mcp/commit/a8d35469c86906d4934c5d99f7923b416826a7c1). The checked-in MCP `McpConfig` creates a regular `RestClient` using `kanban.api.base-url`; the private Config Server sets this to `http://localhost:8090/kanban-backend/v1`. The private Gateway config routes the backend path to `lb://webtools-kanban-backend`, while the Render test config uses explicit HTTPS URLs and disables Eureka. Thus MCP bypasses Cloudflare only and still traverses the API Gateway.

#### Gateway implementation and route behavior reviewed (2026-11-28)

The Gateway `develop` source at [`12b410c75933`](https://github.com/ikoyski/webtools-api-gateway/tree/12b410c759338416bbef1d71a6e56eb47e8ffd9d) was inspected:

- `JwtDecoderConfig` constructs a Nimbus reactive decoder restricted to RS256 and applies Spring's default issuer and timestamp validators using the configured issuer. This validates the signature against the configured JWK set, issuer and standard token time claims (including expiry and not-before).
- `AuthenticationFilter` requires a Bearer token, requires nonblank `uid` and `email`, requires `uid == sub`, checks the exact route `aud` when configured, and checks `scope` for the configured method rule. GET/HEAD require the route's read scope; other non-OPTIONS methods require its write scope. The protected Kanban Backend route sets its audience and both scopes.
- The Gateway's MCP ingress routes set the MCP audience and protected-resource metadata but no read/write scopes because Streamable HTTP uses POST for both reads and writes. This does not mean MCP API operations skip scope checks: MCP's `BearerTokenFilter` independently validates the incoming token's issuer/time and MCP audience; `TokenContext` retains the original bearer; `McpConfig` forwards it through the ordinary `RestClient` to the configured API Gateway URL. The Auth Server customizer adds the Kanban Backend audience to Kanban MCP access tokens. Each MCP Backend API request therefore traverses the Gateway's separate Backend route, where the Backend audience and HTTP-method read/write scope are checked. Scope enforcement is at that protected Gateway Backend route, not in the Backend itself.
- On successful validation, the filter overwrites `X-User-Id` and `X-User-Email`, sets or removes `X-User-Display-Name` and `X-User-Avatar-Url`, and replaces `X-User-Scopes` from token claims. It does **not** blanket-strip every possible `X-User-*`, `X-Client-*` or `X-User-Client-*` header. In particular, an unrecognized caller-supplied client-identity header can pass through untouched. The filter also cannot inject a verified `client_id` because the Auth Server does not issue that signed claim. Current code therefore protects the named existing identity headers but does not yet provide a complete trusted actor/client context for P1 decisions.
- `AuthenticationFilterTest` covers a spoofed `X-User-Id`, UID/subject mismatch, missing identity claims, configured audience, read/write scopes, and invalid/missing tokens. It does not test the full set of forwarded identity headers, caller-supplied client identity headers, a real JWKS/signature/issuer/expiry integration path, or the deployed ingress paths.

The checked-in homelab Config Server document `webtools-api-gateway.yaml` sets protected Backend and MCP routes. The Backend route includes `audience`, `readScope` and `writeScope`; the MCP routes use the MCP audience. `webtools-kanban-mcp.yaml` points MCP to `http://localhost:8090/kanban-backend/v1`, and the Gateway listens on port 8090. The Auth Server config binds the Kanban MCP resource and its additional Backend resource audience. Thus both web requests routed through Cloudflare and MCP's local outbound API calls converge on the same protected Gateway Backend route. Cloudflare is not the JWT validation boundary.

#### Render test environment: direct Backend bypass found

The active Render test Gateway, Config Server and Backend services are configured on `develop`; the latest live deploys inspected were Gateway commit `12b410c759338416bbef1d71a6e56eb47e8ffd9d`, Config Server commit `61fc094244c94e33aa6b7b082f0f88c81fe9e026`, and Backend commit `383b819c30149c8fd3ee5d10709e6d5e7483d45d`. The Render test Backend is a public Web Service with its public `onrender.com` URL and an allow-list of `0.0.0.0/0`.

This is a trust-boundary failure for Render test. The Backend has no OAuth2 resource-server dependency or JWT validation configuration; `AuthUserArgumentResolver` reads `X-User-Id`, `X-User-Email` and profile headers as if they came from the Gateway, and `UserProvisioningService` provisions/upserts a local profile from those values. A direct caller that reaches the public Backend service can bypass Gateway JWT validation and submit forged identity headers. Board membership/role rules still exist, but the actor identity reaching them is not cryptographically authenticated on this direct path. No exploit request was sent and no data was changed; this is a finding from the live Render service exposure plus checked-in Backend code.

The Team Lead confirmed that the homelab Cloudflare Tunnel has only three origins: Auth Server, API Gateway and Homelab Management MCP. Neither the Kanban Backend nor the Kanban MCP is exposed as a Cloudflare Tunnel origin. Kanban web and MCP traffic normally enters through the API Gateway; the Gateway reaches the Kanban Backend and Kanban MCP through internal Eureka/`lb://` routes, while Kanban MCP's configured outbound Backend calls return through `localhost:8090` on the Gateway. This describes the intended route, not technical isolation from other LAN clients.

Dev1 and Dev2 run on the homelab LAN and can potentially reach the LAN Backend directly. The Team Lead's operating rule is that both agents use the Render Kanban web/MCP environment only and never use homelab LAN endpoints or call the LAN Backend directly. This is a policy restriction, not network isolation: it does not technically prevent either runtime from connecting to the Backend. Accordingly, the human-only guarantee against these agents on the LAN currently depends on their compliance with the Render-only operating rule. Do not describe the LAN as a trusted boundary against AI developer runtimes. P1-11 must verify and record the operating restriction and its limits; a stronger technical guarantee requires network isolation or an independently authenticated Backend boundary.

#### Required resolution before P1-05

1. Confirm the homelab active Gateway/Config Server revisions and run negative/positive requests through both Cloudflare → Gateway and MCP → `localhost:8090` → Gateway: missing/invalid/expired/wrong-issuer/wrong-audience tokens must be rejected; read/write scope failures must return 403; the Backend audience must be present on MCP-forwarded API calls.
2. Verify every identity/client context header that the Backend consumes or may consume is removed or overwritten before forwarding. Add tests for spoofed `X-User-Id`, email, display name, avatar, scopes, and all client-ID/actor-context headers; do not rely on a future Backend allowlist until the value is derived from a signed token claim.
3. Close the Render test Backend's public direct-access bypass by making the Backend private/reachable only from the Gateway, or by adding an independently verified Backend token-validation boundary. Then test that direct unauthenticated and spoofed-header requests cannot reach protected operations.
4. Dev1 and Dev2 are instructed to use Render only and not to connect to homelab LAN services or call the LAN Backend directly. Because their runtimes are located on the LAN and may be technically capable of direct access, this is an operating restriction rather than a technical control. The human-only guarantee against those agents on the LAN therefore depends on compliance with that rule. P1-11 must explicitly test/document this limitation; do not claim the Backend is technically isolated from AI runtimes. Stronger enforcement requires network isolation or independent Backend authentication.
5. Add a real decoder integration test against test JWKs for signature, issuer, timestamp and audience validation, in addition to the existing mocked filter tests.

Source references reviewed: [Gateway AuthenticationFilter](https://github.com/ikoyski/webtools-api-gateway/blob/12b410c759338416bbef1d71a6e56eb47e8ffd9d/src/main/java/com/ikoyski/webtools/apigateway/filter/AuthenticationFilter.java), [Gateway JwtDecoderConfig](https://github.com/ikoyski/webtools-api-gateway/blob/12b410c759338416bbef1d71a6e56eb47e8ffd9d/src/main/java/com/ikoyski/webtools/apigateway/config/JwtDecoderConfig.java), [homelab Gateway config](https://github.com/ikoyski/webtools-config-server/blob/61fc094244c94e33aa6b7b082f0f88c81fe9e026/src/main/resources/config/webtools-api-gateway.yaml), [Render test Gateway config](https://github.com/ikoyski/webtools-config-server/blob/61fc094244c94e33aa6b7b082f0f88c81fe9e026/src/main/resources/config-public/webtools-test-api-gateway-public.yaml), [Backend AuthUserArgumentResolver](https://github.com/ikoyski/webtools-kanban-backend/blob/383b819c30149c8fd3ee5d10709e6d5e7483d45d/src/main/java/com/ikoyki/webtools/kanban/backend/security/AuthUserArgumentResolver.java), [Backend UserProvisioningService](https://github.com/ikoyski/webtools-kanban-backend/blob/383b819c30149c8fd3ee5d10709e6d5e7483d45d/src/main/java/com/ikoyki/webtools/kanban/backend/service/UserProvisioningService.java), [MCP BearerTokenFilter](https://github.com/ikoyski/webtools-kanban-mcp/blob/83431569ebd71b8deaa740b47a28d6866dee5174/src/main/java/com/ikoyski/webtools/kanban/mcp/auth/BearerTokenFilter.java), [MCP outbound RestClient](https://github.com/ikoyski/webtools-kanban-mcp/blob/83431569ebd71b8deaa740b47a28d6866dee5174/src/main/java/com/ikoyski/webtools/kanban/mcp/config/McpConfig.java).

### 4.3 Auth Server does not issue a signed OAuth client_id claim

The inspected Auth Server token customizer sets the stable central identity UUID in uid, email and optional profile claims, and resource URI(s) in aud. The Spring Authorization Server 1.4.1 JwtGenerator supplies standard issuer, subject, timestamps and token identifiers. The customizer does not add an access-token client_id claim.

The customizer uses the registered OAuth client when constructing the audience, but then replaces the default client-id audience with resource URI audience(s). The aud claim is therefore the resource audience, not a safe substitute for OAuth client identity.

The current registered client seeder defines kanban-web, kanban-claude and kanban-antigravity; client configuration does not itself provide the backend with a signed client identifier in the access token.

Source references:
- Auth Server AuthorizationServerConfig: https://github.com/ikoyski/webtools-auth/blob/6b9e294945b61a7379838e0d48f9f3f873e9f755/src/main/java/com/ikoyski/webtools/authserver/config/AuthorizationServerConfig.java
- Auth Server ClientSeeder: https://github.com/ikoyski/webtools-auth/blob/6b9e294945b61a7379838e0d48f9f3f873e9f755/src/main/java/com/ikoyski/webtools/authserver/config/ClientSeeder.java
- Auth Server JWK setup: https://github.com/ikoyski/webtools-auth/blob/6b9e294945b61a7379838e0d48f9f3f873e9f755/src/main/java/com/ikoyski/webtools/authserver/config/JwkConfig.java
- Spring Authorization Server 1.4.1 JwtGenerator: https://github.com/spring-attic/spring-authorization-server/blob/1.4.1/oauth2-authorization-server/src/main/java/org/springframework/security/oauth2/server/authorization/token/JwtGenerator.java
- Spring Boot 3.4.2 dependency management: https://github.com/spring-projects/spring-boot/blob/v3.4.2/spring-boot-project/spring-boot-dependencies/build.gradle

**Result:** the current signed claim set cannot satisfy AC-24. Do not infer client ID from aud, request parameters, agent labels, MCP headers or caller-supplied attribution.

**Separate scoped change required:** add a signed access-token claim such as client_id, populated only from the server-side registered client in JwtEncodingContext (for example, context.getRegisteredClient().getClientId()). Preserve uid, issuer, scopes and resource audiences. Test authorization-code issuance and refresh-token issuance for kanban-web, kanban-claude, kanban-antigravity and an unrecognized registered client. The backend allowlist must still accept only kanban-web; all missing/unknown claims deny. This Auth Server modification is out of P1-01 and P1-05 scope until separately approved.

## 5. Resolved data and workflow decisions

### 5.1 Board workflow profile

A profile is optional and board-scoped. No profile or enabled=false means ordinary Kanban behavior; workflow-specific validation is inactive. Enabling/disabling the profile is OWNER-only.

The profile contains:
- enabled flag and schema/profile version
- one team_lead_user_id
- designated senior_reviewer_participant_id
- mappings from existing board column IDs to canonical workflow states
- created/updated timestamps and actor references

Do not add mandatory columns. Preserve the existing Backlog, Ready, In Progress, In Review, Revision, Blocked and Done columns. Map column IDs to canonical workflow states rather than relying on mutable titles. “Ready to Merge” is logical eligibility within the review lifecycle, not a new mandatory column.

### 5.2 Participant catalog

Use a board-scoped participant catalog with:
- stable participant ID and board ID
- participant key (for example team-lead, claude-coordinator, dev1, dev2, chatgpt-architect)
- type: HUMAN, AI_AGENT or EXTERNAL
- nullable linked Kanban user ID
- display name, tool family, active status and timestamps

Rules:
- Authenticated HUMAN and AI_AGENT participants link to an existing board member and stable Kanban user ID.
- Each active DevN has its own participant record and distinct authenticated Kanban identity. OAuth client ID identifies the client application type, not the DevN person/runtime.
- EXTERNAL participants may have no user ID. They are descriptive assignees only and cannot act, authenticate or satisfy authenticated QA/approval gates.
- Catalog membership never grants board access. Board membership and OWNER/EDITOR/VIEWER role remain authoritative.
- ChatGPT is the designated senior-review participant and has its own authenticated Kanban user ID. The Team Lead may human-operate the ChatGPT account to relay ChatGPT-authored senior reviews; record the origin as `TEAM_LEAD_RELAY`. This is a human-operated relay, not autonomous ChatGPT activity.
- Claude.ai is the coordinator; the catalog entry does not imply repository access.
- Participant name, agent label or request-body user ID is never proof of identity.

### 5.3 Acceptance criteria: normalized records

Use a dedicated card_acceptance_criterion table/entity instead of a JSON-only list.

Fields:
- criterion ID, card ID and optional source AC ID
- text, display order, required flag
- checked state and checked-by actor/timestamp
- optional evidence note and links

A criterion checkbox represents task progress only. It is not the Team Lead test acceptance decision. Test ACCEPTED/REJECTED is a separate protected decision bound to a deployed revision.

This entity design is preferred because individual criteria need stable IDs, independent editing, traceable source references, ordering, evidence, activity events, and import/export ID remapping.

### 5.4 Checkpoint taxonomy

Use a controlled, extensible checkpoint type vocabulary for Phase 1:

| Type | Purpose | Who can record |
|---|---|---|
| INDEPENDENT_QA | QA PASS/FAIL, checks, findings, limitations, evidence and exact PR head SHA | Assigned QA participant only |
| SENIOR_REVIEW | Senior review result, findings and exact PR head SHA | Designated ChatGPT senior-review participant through its authenticated Kanban user; relayed entries use `TEAM_LEAD_RELAY` provenance |
| MERGE_AUTHORIZATION | Permission to merge a specific PR head SHA into develop | Mapped Team Lead through kanban-web only |
| TEST_DEPLOYMENT | Test environment, deployed SHA, result/time and evidence | Authorized operator/editor; provenance recorded |
| TEST_ACCEPTANCE | Human ACCEPTED/REJECTED against exact tested revision | Mapped Team Lead through kanban-web only |
| PRODUCTION_AUTHORIZATION | Permission to promote exact release candidate SHA | Mapped Team Lead through kanban-web only |
| PRODUCTION_VERIFICATION | Production release and verification evidence | Authorized operator; provenance recorded |

For `INDEPENDENT_QA` and `SENIOR_REVIEW`, support `PASS`, `FAIL` and `NEEDS_CLARIFICATION` (as well as `IN_PROGRESS` and `CHANGES_REQUESTED` where appropriate). Other checkpoint types use outcomes appropriate to their purpose, e.g. `AUTHORIZED`, `ACCEPTED`, `REJECTED`, `VERIFIED` and `STALE`. Store every attempt as a new record. Never overwrite prior evidence. A changed target SHA makes the old evidence/authorization stale by comparison with the current target.

### 5.5 Senior-review recording rights and ChatGPT relay

The backend rule for SENIOR_REVIEW is to allow only the authenticated user ID mapped to the designated ChatGPT senior-review participant. The Team Lead may human-operate that dedicated ChatGPT Kanban account to enter a ChatGPT-authored review, with the origin recorded as `TEAM_LEAD_RELAY`; the Team Lead's ordinary user account is not a substitute senior-review identity. A developer or QA reviewer cannot record a senior review even if they are an EDITOR or another OWNER. The backend must compare the authenticated user against the profile and role; a self-asserted reviewer name is not enough.

ChatGPT is the designated senior reviewer and has a dedicated authenticated Kanban user. The Team Lead human-operates that ChatGPT account when entering a ChatGPT-authored review into Kanban. Use this prefix:

[ChatGPT | Architect/Senior Reviewer | TEAM_LEAD_RELAY]

Persist the authenticated actor as the dedicated ChatGPT Kanban user, the senior-review participant as ChatGPT, and the origin as `TEAM_LEAD_RELAY`; bind the review to the exact PR head SHA. The origin makes clear that the entry was human-operated/relayed and must not be described as an autonomous ChatGPT API action. Where the system captures the human operator separately, record the Team Lead as the relay operator. Do not use the Team Lead's ordinary Kanban identity, Dev1 or Dev2 to impersonate the ChatGPT reviewer.

### 5.6 Protected Team Lead decisions

Three separate protected decisions exist:
1. merge authorization to develop
2. test acceptance or rejection
3. production-promotion authorization

Each write is accepted only when:
1. JWT signature, issuer, expiry and expected resource audience have been validated by the trusted backend security boundary;
2. actor identity is extracted from verified token/gateway context, never the request body or untrusted headers;
3. actor user ID equals the workflow profile's team_lead_user_id;
4. the mapped Team Lead still has OWNER membership on that board;
5. the OAuth client ID comes from a cryptographically verified access-token claim and equals exactly kanban-web;
6. the target PR/test/release revision is present and the decision is bound to the exact SHA;
7. the web UI displays the exact SHA and requires the manual comparison confirmation described by AC-23.

All MCP clients and unknown/future OAuth client IDs are denied by default. This is a positive allowlist, not a denylist. No user/body/header parameter can override actor, client ID, role, origin or decision authority. MCP may read decisions, but must never create, edit or reverse them. A correction or reversal is a new append-only record that supersedes the earlier decision.

The current Auth Server claim gap and gateway trust mismatch mean this rule is a design target, not an already implemented or verified live control.

### 5.7 Revision-aware evidence

Bind:
- QA and senior review to exact PR head SHA
- merge authorization to exact PR head SHA
- test deployment and acceptance to exact deployed/tested commit SHA
- production authorization and verification to exact release candidate/release SHA

A changed SHA makes relevant evidence stale by default. Only the requirements' narrowly defined mechanical, conflict-free rebase delta-check may refresh QA or senior review without a full repeat. It must identify old/new SHAs, demonstrate unchanged effective patch, show required CI reruns and issue fresh evidence for the new SHA. QA delta evidence never substitutes for senior review. A changed merge or production target SHA always requires a new Team Lead authorization.

## 6. Proposed persistence model and Flyway reservation

The following are proposed table names and responsibilities, not existing implementation. Backend V1 and V2 are immutable.

| Reserved version | Card | Tables / persistence | Scope |
|---|---|---|---|
| V3__kanban_workflow_profile_participants_card_metadata.sql | P1-02 | board_workflow_profile, board_workflow_state_mapping, board_participant, card_work_item, card_acceptance_criterion | Per-board profile; Team Lead and senior reviewer mapping; participant catalog; card type, developer/QA, requirement refs and criteria |
| V4__kanban_dependencies_activity_delivery_references.sql | P1-03 | card_dependency, card_activity_event, card_delivery_reference | Same-board dependency edges; append-oriented history; GitHub/deployment refs with manual/verified provenance |
| V5__kanban_revision_bound_checkpoints.sql | P1-04 | card_checkpoint_record | QA/senior/deployment checkpoint evidence with outcome, exact revision, actor, summary, findings, limitations and links |
| V6__kanban_protected_team_lead_decisions.sql | P1-05 | card_protected_decision | Append-only merge, test acceptance/rejection and production authorization records bound to exact SHA and verified actor/client context |

### 6.1 Data constraints and behaviors

- board_workflow_profile: one profile per board. It references the designated Team Lead and senior reviewer.
- board_workflow_state_mapping: maps existing column IDs to canonical state keys. Column must belong to same board.
- board_participant: unique participant key per board. Authenticated participant references a board member; external participant has no user ID.
- card_work_item: one-to-one card extension for work type, developer, QA, requirement URL and requirement/AC references.
- card_acceptance_criterion: one row per criterion; preserve order/source AC/evidence.
- card_dependency: directed prerequisite relationship; same board, no self edge, no cycles. Serialize dependency writes per board or otherwise prevent concurrent writes from introducing a cycle.
- card_activity_event: append-oriented actor/time/event record with optional verified OAuth client, optional participant attribution, revision SHA and structured event payload.
- card_delivery_reference: repository/branch/PR/commit/test deployment/production release; environment, SHA, provenance and verification state. User/MCP submissions are MANUAL; only future trusted integration may mark VERIFIED.
- card_checkpoint_record: append-only review/deployment checkpoint attempts.
- card_protected_decision: append-only protected human decisions; corrections/reversal supersede but do not delete old decisions.

Use FKs and indexes for board/card/participant/criterion/decision retrieval. Where the existing model lacks a composite board/card key, enforce same-board relationships transactionally and add DB constraints where practical. Do not truncate or recreate existing board/card data.

### 6.2 Backward compatibility and rollback

- No profile row or enabled=false preserves ordinary Kanban behavior.
- Existing cards remain valid with no workflow metadata or new child records.
- Keep existing API endpoints and response fields compatible with the current frontend and MCP.
- Make new fields optional for legacy boards.
- Upgrade tests must start from a populated V2 database and preserve boards, columns, cards, memberships, comments and archive state.
- Disable the workflow profile or roll back the affected service through the established deployment process if the new workflow gates regress; never delete data to recover.
- Do not edit V1/V2. Do not allocate these reserved version numbers to another change.

## 7. Workflow gate rules

Backend validation is authoritative; frontend validation is usability support only.

| Operation | Required condition when profile enabled |
|---|---|
| Enable profile | Board OWNER; column mappings valid; designated Team Lead is an OWNER; senior reviewer participant is valid |
| Backlog → Ready | Clear scope and task criteria; dependencies resolved; active developer and different authenticated QA participant assigned; non-code exception explicit |
| Ready → In Progress | Assigned developer accepts/starts the task; authenticated actor recorded |
| In Progress → In Review | Reviewable PR/reference exists (normally PR targeting develop); developer handoff and evidence recorded |
| QA result | Authenticated actor is assigned QA; exact PR head SHA; checks/findings/limitations/evidence |
| Senior review | Authenticated actor is designated senior reviewer or mapped Team Lead; actor must not be developer/QA; exact PR head SHA |
| Merge authorization | Mapped Team Lead + verified client_id=kanban-web; exact PR head SHA; UI manual comparison confirmation |
| Test deployment | Environment, deployed SHA, time/result, evidence and provenance |
| Test acceptance | Mapped Team Lead + verified client_id=kanban-web; exact tested SHA; ACCEPTED or REJECTED |
| Ready to Merge eligibility | QA and senior review passed for current PR head SHA; exact merge authorization; test deploy verified; Team Lead accepted the deployed revision |
| Production authorization | Mapped Team Lead + verified client_id=kanban-web; exact release candidate SHA; UI manual SHA confirmation |
| Done | Separate production authorization and required production verification recorded; a non-code task can use its documented completion rule |

Do not create a Ready to Merge column. This is a logical eligibility state within the existing card workflow.

## 8. Proposed REST API contract

All paths are relative to the existing backend /v1 base URL. Use typed DTOs, validation, board membership checks and service-level authorization. Actor and OAuth client context come only from verified server-side authentication context, never from a request body.

| Method and path | Request / result | Authorization |
|---|---|---|
| GET /boards/{boardId}/workflow-profile | Read enabled state, column mapping, Team Lead and senior reviewer | Board member |
| PUT /boards/{boardId}/workflow-profile | Set enabled state, mapping and designated users/participants | OWNER; Team Lead must be existing OWNER |
| GET /boards/{boardId}/participants | List board participants | Board member |
| POST /boards/{boardId}/participants | Add existing board member as participant or create descriptive EXTERNAL participant | OWNER; does not add membership |
| PATCH /boards/{boardId}/participants/{participantId} | Update display/tool metadata or active status | OWNER |
| GET /cards/{cardId}/workflow | Read work type, developer/QA and requirement refs | Board member |
| PUT /cards/{cardId}/workflow | Set work type, developer, QA, requirement URL and FR/AC references | EDITOR; enforce distinct developer and QA |
| GET /cards/{cardId}/acceptance-criteria | List criterion IDs, text, source refs, order, checked state and evidence | Board member |
| POST /cards/{cardId}/acceptance-criteria | Add {sourceAcId?, text, order, required} | EDITOR |
| PATCH /cards/{cardId}/acceptance-criteria/{criterionId} | Edit text/order or check/evidence state | EDITOR; audit actor |
| GET /cards/{cardId}/dependencies | List prerequisite cards and cards blocked by this card | Board member |
| POST /cards/{cardId}/dependencies | Add {dependsOnCardId}; reject cross-board, self and cyclic edges | EDITOR |
| DELETE /cards/{cardId}/dependencies/{dependsOnCardId} | Remove relationship and append activity event | EDITOR |
| GET /cards/{cardId}/checkpoints | Read checkpoint attempts and stale state | Board member |
| POST /cards/{cardId}/checkpoints/qa | {prHeadSha, outcome, summary, checks[], findings[], limitations[], evidenceUrls[]} | Assigned QA only |
| POST /cards/{cardId}/checkpoints/senior-review | {prHeadSha, outcome, summary, findings[], evidenceUrls[]} | Designated senior reviewer or Team Lead only |
| POST /cards/{cardId}/checkpoints/test-deployment | {environment, deployedSha, url?, result, verifiedAt?, evidenceUrls[]} | Authorized operator/editor; provenance explicit |
| POST /cards/{cardId}/checkpoints/production-verification | {environment, releaseSha, releaseUrl?, result, evidenceUrls[]} | Authorized operator/editor; provenance explicit |
| POST /cards/{cardId}/handoffs | {recipientParticipantId, checkpointType, summary, nextAction, outcome, evidenceUrls[]} | EDITOR; sender derived from auth context |
| GET /cards/{cardId}/activity | Paginated chronological workflow history | Board member |
| GET /cards/{cardId}/delivery-references | Read manual/verified GitHub and deployment refs | Board member |
| POST /cards/{cardId}/delivery-references | {referenceType, url, revisionSha?, environment?}; server sets MANUAL provenance | EDITOR |
| GET /cards/{cardId}/protected-decisions | Read merge, test acceptance and production decisions | Board member |
| POST /cards/{cardId}/decisions/merge-authorization | {prUrl, prHeadSha, manualShaComparisonConfirmed, reason?} | Mapped Team Lead + verified kanban-web only |
| POST /cards/{cardId}/decisions/test-acceptance | {testedSha, result: ACCEPTED or REJECTED, notes?, evidenceUrls[]} | Mapped Team Lead + verified kanban-web only |
| POST /cards/{cardId}/decisions/production-authorization | {releaseSha, releaseUrl?, manualShaComparisonConfirmed, reason?} | Mapped Team Lead + verified kanban-web only |

Protected decisions have no update/delete endpoint. A reversal or correction is a new append-only decision referencing the prior record. Reject client-supplied actor ID, client ID, role, origin or approval attribution when presented as authoritative values.

The merge and production authorization UI must show the exact target SHA prominently and require the Team Lead to confirm the manual comparison. Label this as manual comparison, not GitHub verification.

## 9. Proposed MCP tool signatures and boundary

MCP remains stateless. ModernKanbanToolRepository and LegacyMcpConfig must expose the same supported tools; KanbanApiClient owns outbound requests, input validation and error mapping. Backend owns authorization, transitions, persistence and business rules.

Existing tools remain. Add these tools:

| MCP tool signature | Purpose |
|---|---|
| get_workflow_profile(boardId) | Read profile and state mapping |
| list_participants(boardId) | Read participant catalog |
| get_card_workflow(cardId) | Read structured work fields and requirement links |
| update_card_workflow(cardId, workItemType?, developerParticipantId?, qaParticipantId?, requirementDocumentUrl?, requirementRefs?, acceptanceCriteriaRefs?) | Update permitted metadata |
| list_acceptance_criteria(cardId) | Read criteria and completion |
| add_acceptance_criterion(cardId, text, sourceAcId?, order?, required?) | Add one criterion |
| update_acceptance_criterion(cardId, criterionId, text?, order?, checked?, evidenceNote?) | Update criterion or check state; not human acceptance |
| list_card_dependencies(cardId) | Read blockers and blocked cards |
| add_card_dependency(cardId, dependsOnCardId) | Add same-board validated dependency |
| remove_card_dependency(cardId, dependsOnCardId) | Remove edge and record activity |
| list_card_checkpoints(cardId) | Read checkpoint history/stale state |
| record_qa_result(cardId, prHeadSha, outcome, summary, checks[], findings[], limitations[], evidenceUrls[]) | Record only when actor is assigned QA |
| record_senior_review(cardId, prHeadSha, outcome, summary, findings[], evidenceUrls[]) | Backend allows designated senior reviewer or Team Lead; Dev1/Dev2 as developers/QA are rejected |
| record_handoff(cardId, recipientParticipantId, checkpointType, summary, nextAction, outcome, evidenceUrls[]) | Append structured handoff |
| list_card_activity(cardId) | Read chronological activity |
| add_delivery_reference(cardId, referenceType, url, revisionSha?, environment?) | Add a MANUAL reference; MCP cannot mark VERIFIED |
| list_protected_decisions(cardId) | Read Team Lead decisions |

There are intentionally no MCP mutation tools for merge authorization, test acceptance/rejection, or production authorization. The backend must also reject crafted REST mutations from MCP and unknown clients; omission from the tool catalog is defense in depth, not the authorization boundary. MCP may read protected decisions.

Tool writes are reported as successful only after the backend confirms success. Errors and permission denials must be returned as errors, not optimistic success. Never pass client-supplied agent or actor names as authoritative identity.

## 10. Import/export design and ownership

### 10.1 Existing location confirmed

Import/export is implemented across frontend and backend:
- Frontend orchestration: src/js/app/data-transfer.js
- Frontend API wrapper: src/js/api.js (exportBoard and importBoard)
- Backend endpoints: BoardController.exportBoard and BoardController.importBoard
- Backend import persistence: BoardService.importBoard
- Backend export DTO mapping: BoardMapper
- Backend input DTO: ImportBoardRequest

The current backend import deletes existing cards and columns for the target board and recreates them from the supplied maps. Newly generated IDs must therefore not be assumed to match the IDs in the import file.

### 10.2 Proposed versioned transfer behavior

Export:
- Add top-level schemaVersion=2.
- Preserve the existing name/columns/cards structure.
- Add a workflow extension with profile, participant references, card work fields, criteria, dependency edges, checkpoint/activity evidence and delivery references.
- Never export/import board membership, role grants, secrets, OAuth tokens or permission-bearing identity data. The exported role is caller context, not a portable permission.
- Export authenticated participant identity as a reference; do not interpret it as a request to create membership in the target board.

Import:
1. Missing schemaVersion means legacy format; import it with workflow disabled and no workflow metadata.
2. Validate the entire document and all references before deleting/recreating existing board content.
3. Build source column ID → new column ID and source card ID → new card ID maps as the backend recreates columns/cards.
4. Restore metadata, criteria and dependencies only after the new cards exist; rewrite every relationship using the maps.
5. Resolve authenticated participants only to existing target-board members. Never auto-add users or grant board roles. An unresolved authenticated participant must cause a clear validation error or deliberate Team Lead remapping.
6. Preserve external participant keys as descriptive entries only.
7. Revalidate dependencies after remapping; reject cross-board, self and cyclic edges.
8. Preserve MANUAL vs VERIFIED provenance. Import cannot fabricate a VERIFIED claim or create a current protected Team Lead authorization.
9. Old exports remain importable. Unknown future schema versions must fail clearly or follow an explicit forward-compatibility rule; do not silently discard recognized workflow metadata.
10. Replace/rebuild the board transactionally so validation/persistence failure does not leave a partially replaced board.

P1-10 is split into P1-10A (backend import/export validation and persistence, Dev1) and P1-10B (frontend transfer orchestration, Dev2). P1-10A follows P1-03 and must coordinate any shared BoardService/CardService changes with P1-04. P1-10B follows P1-08 and P1-10A so it consumes the final backend contract.

## 11. File-ownership map: one writer per hot file

The following is the proposed single-writer allocation, aligned with the existing card split and repository access matrix. These are task-level write assignments, not claims that files have already changed.

### 11.1 Frontend — Dev2 owns Phase 1 frontend changes

| File or file group | Responsibility | Single writer / task |
|---|---|---|
| src/js/api.js | Shared REST client | Dev2; P1-06 then P1-07 then P1-08, sequential |
| src/components/modals/card-detail-modal.html | Card detail modal structure | Dev2; P1-06 → P1-07 → P1-08, sequential |
| src/js/ui/card-detail.js | Card modal rendering/events | Dev2; same sequential UI ownership window |
| src/js/app/card-actions.js | Card edit/action orchestration | Dev2; same sequential UI ownership window |
| src/js/ui/modals.js, src/js/app/events.js, src/js/app/board-interactions.js, src/js/ui/app-state.js | Shared modal/event/state hot paths | Dev2; only touched under the same sequential UI ownership window |
| New workflow profile/participant UI modules | Profile and assignment views | Dev2; P1-06 |
| New dependency/checkpoint/history UI modules | Blockers, handoffs, checkpoints and activity | Dev2; P1-07 |
| GitHub/deployment refs and Team Lead decision UI | Manual refs, SHA display and protected decision screens | Dev2; P1-08 |
| src/js/app/data-transfer.js | Browser-side board JSON export/import orchestration | Dev2; P1-10B, after P1-08 and P1-10A |
| .github/workflows/playwright.yml and tests/e2e | Frontend CI and browser tests | Dev2 owns writes; Dev1 reviews |

P1-06, P1-07 and P1-08 must be sequential because they share the card modal, REST wrapper and shared UI entry points. One active writer only.

### 11.2 Backend — Dev1 is the sole Phase 1 backend writer

| File or file group | Responsibility | Single writer / task |
|---|---|---|
| src/main/resources/db/migration/V3 through V6 | Ordered Flyway history | Dev1; one migration/PR at a time, P1-02 → P1-03 → P1-04 → P1-05 |
| entity/, repository/, new workflow DTOs | Workflow data model | Dev1; P1-02 → P1-04 sequential |
| BoardAccessService.java and AuthUserArgumentResolver.java | Authorization and actor-context boundary | Dev1; sensitive changes only after trust-path prerequisite is resolved |
| CardService.java and BoardService.java | Card and board domain behavior | Dev1; coordinate P1-03/P1-04; P1-10A import work after P1-03 |
| CardController.java, BoardController.java and new workflow controllers | Backend REST endpoints | Dev1; contract first, implementation P1-02 → P1-05 |
| BoardMapper.java and ImportBoardRequest.java | Board/card mapping and import DTO | Dev1; contract/data model first; P1-10A owns backend import-specific modifications after P1-03 |
| BoardService/CardService import/export handling and backend transfer tests | Server-side validation, transactional replacement and ID/participant remapping | Dev1; P1-10A, after P1-03 and coordinated with P1-04 file ownership |
| .github/workflows/maven.yml | Backend CI branch filters | Dev1; branch/CI alignment card |
| Backend unit/integration tests | Domain, API, authorization and migration tests | Dev1; independent QA Dev2 |

Use focused workflow services/controllers where practical. Do not put the complete workflow feature into one existing CardController. Dependent branches must be based on latest develop after prerequisite merges, not on another unmerged feature branch by default.

### 11.3 MCP — Dev1 owns adapter and both protocol catalogs

| File | Responsibility | Single writer / task |
|---|---|---|
| src/main/java/com/ikoyski/webtools/kanban/mcp/client/KanbanApiClient.java | Backend REST requests, validation and error mapping | Dev1; P1-09 |
| src/main/java/com/ikoyski/webtools/kanban/mcp/tools/ModernKanbanToolRepository.java | Modern MCP tools and schemas | Dev1; P1-09 |
| src/main/java/com/ikoyski/webtools/kanban/mcp/config/LegacyMcpConfig.java | Legacy MCP tool catalog and caller-token context | Dev1; P1-09 |
| .github/workflows/maven.yml | MCP CI branch filters | Dev1; branch/CI alignment card |
| MCP tests | Input validation, modern/legacy parity and permission failures | Dev1; independent QA Dev2 |

Every new MCP tool must be present consistently in the modern and legacy catalogs. Preserve caller-token forwarding; do not introduce a shared MCP service account.

### 11.4 API Gateway — separate trust-path work, not P1-01 implementation

The Gateway is a public repository and is part of the actor/client trust path. For an explicitly approved Gateway task, Dev1 is the proposed single writer and Dev2 the independent QA reviewer; both work from personal forks and submit PRs to upstream `develop` without upstream Write permission. Relevant ownership includes `AuthenticationFilter.java`, `JwtDecoderConfig.java`, their tests, and `.github/workflows/maven.yml`. Do not make Gateway code changes under P1-01 itself; coordinate them through the separately approved trust-path task.

### 11.5 Auth Server — separate signed-claim task, not P1-01 implementation

The signed client-ID claim is missing. The Auth Server is public, so Dev1 may own a separately approved token-claim task and Dev2 may independently QA it, each from personal forks. Do not change AuthorizationServerConfig or token behavior in this P1-01 design PR or silently add Auth Server work to P1-05. Create the separate Auth Server card only after explicit Team Lead approval, with its own scope, tests and PR.

### 11.6 Config Server — private, Team Lead-controlled configuration

The Config Server is private and contains homelab environment configuration. The Team Lead is the configuration owner/operator. Dev1 and Dev2 do not fork it and receive no direct repository access by default; do not place homelab configuration in their public forks or public design artifacts. For an approved task, the Team Lead may provide a narrowly scoped, sanitized configuration excerpt or apply the reviewed change directly. The Team Lead verifies the deployed configuration; ChatGPT may review the sanitized change. No DevN write ownership is assigned to this private repository.

### 11.7 Shared files and integration discipline

Before each PR, provide git diff --name-only develop...HEAD and compare touched paths with all open PRs. Only one active writer per shared hot file. Rebase against latest develop after prerequisites merge, run CI and refresh QA/senior review evidence for the exact new SHA. Never use a stacked branch without explicitly documenting its dependency and revalidation plan.

## 12. Dev1 / Dev2 repository access matrix

This is the target least-privilege plan. Dev1 and Dev2 contribute through personal forks; they do not receive Write permission on the central upstream repositories. The table describes the intended access model, not a claim that every fork or permission has already been verified.

| Repository | Visibility | Dev1 — Claude Code | Dev2 — Antigravity | Ownership / reason |
|---|---|---|---|---|
| `ikoyski/ai-dev-team` | Public | Own fork; Read upstream | Own fork; Read upstream | Shared standards and P1-01 design; central repository remains authoritative |
| `ikoyski/kanban` | Public | Own fork; Read upstream | Own fork; Read upstream | Dev2 owns frontend P1-06–P1-08 and P1-10B; Dev1 is independent QA |
| `ikoyski/webtools-kanban-backend` | Public | Own fork; Read upstream | Own fork; Read upstream | Dev1 owns backend P1-02–P1-05 and P1-10A; Dev2 is independent QA |
| `ikoyski/webtools-kanban-mcp` | Public | Own fork; Read upstream | Own fork; Read upstream | Dev1 owns MCP P1-09; Dev2 is independent QA |
| `ikoyski/webtools-auth` | Public | Own fork; Read upstream | Own fork; Read upstream | No Auth Server implementation is approved yet; Dev1 owner / Dev2 QA only if the separate claim task is approved |
| `ikoyski/webtools-api-gateway` | Public | Own fork; Read upstream | Own fork; Read upstream | Dev1 owner / Dev2 QA for the separately approved Gateway trust-path task |
| `ikoyski/webtools-config-server` | Private | No fork or direct access by default | No fork or direct access by default | Team Lead only; contains homelab configuration. Team Lead supplies sanitized extracts or applies approved changes |

For every public repository, each DevN's `origin` is its own fork and `upstream` is `ikoyski/<repository>`. DevN fetches upstream `develop`, creates a feature branch locally, pushes only to its fork and opens a PR from that fork to upstream `develop`. Dev1 and Dev2 have no upstream Write permission and do not push to upstream branches. Neither may merge its own PR. ChatGPT performs merges only after explicit Team Lead authorization for the exact head SHA.

The Kanban pilot runtime rule is separate from Git access: Dev1 and Dev2 use Render test Web/MCP endpoints only and must not call homelab LAN services or the LAN Backend directly. This instruction is an operating restriction, not technical network isolation; see §4.2 and §13.2.

The Team Lead retains upstream repository administration and human approval authority. ChatGPT and Claude.ai use the Team Lead's accepted GitHub credential context; the Team Lead and ChatGPT are therefore not distinguishable by GitHub actor identity alone. ChatGPT has its own Kanban user for attributed architecture/senior-review work, and the Team Lead may human-operate that account with `TEAM_LEAD_RELAY` provenance. Dev1 and Dev2 use their own separately provisioned GitHub identities, personal forks, distinct Kanban users and isolated credential contexts. The private Config Server remains Team Lead-controlled; no homelab configuration is copied into public forks or documents.

## 13. Dependency graph and sequencing

### 13.1 Existing card dependency graph

~~~text
P1-01 Architecture and contract
  |
  v
P1-02 V3 profile / participants / work-item / criteria persistence
  |
  v
P1-03 V4 dependencies / activity / delivery references
  |
  v
P1-04 V5 workflow gates / revision-bound checkpoint evidence
  |                                      \
  |                                       \-> P1-05 V6 protected Team Lead decisions
  |                                                |\
  v                                                | \-> P1-09 MCP workflow support
P1-06 frontend profile / assignments / criteria  |
  |                                                |
  v                                                |
P1-07 frontend dependencies / blockers / history  |
  |                                                |
  +-------------------+----------------------------+
                      v
P1-08 frontend delivery refs / protected decision screens

P1-03 -> P1-10A backend import/export preservation
P1-08 + P1-10A -> P1-10B frontend import/export integration

P1-06, P1-07, P1-08, P1-09, P1-10A, P1-10B
  |
  v
P1-11 cross-cutting regression / security / E2E
  |
  v
P1-12 pilot deployment and workflow validation

P1-13 search / filters / card summaries (Phase 2; not a Phase 1 dependency)
~~~

P1-06 depends on P1-04, not P1-05. P1-07 depends on P1-06 and P1-04, not P1-05. Only P1-08 (protected decision screens) and P1-09 (MCP protected-decision read-only behavior) depend on P1-05. P1-09 may run in parallel with the frontend after P1-05 is merged, provided the API contract is frozen. P1-10A follows P1-03 and owns backend import/export. P1-10B follows P1-08 and P1-10A and owns browser transfer orchestration. P1-06/P1-07/P1-08 remain sequential because they share UI hot files.

### 13.2 Proposed card changes

These are proposals only. This PR does not create or edit Kanban cards.

1. **P1-01 block list:** remove P1-13 from the P1-01 block list. P1-13 is Phase 2 and must not block the Phase 1 pilot.
2. **P1-05 prerequisites:** add dependencies on the separately approved Auth Server signed-client-claim task and the resolved backend actor/client trust-path work. Do not add Auth Server code into P1-05.
3. **P1-05 scope:** keep the backend allowlist and Team Lead check, but explicitly block implementation until the verified `client_id` claim and a trusted backend actor/client context are available. P1-05 must not claim the LAN operating rule is technical isolation.
4. **P1-11 scope:** test the Auth claim, direct MCP/backend paths, spoofed headers, non-Team-Lead Owner rejection, all known MCP clients and an unknown client ID. Also record that Dev1/Dev2 are required to use Render only while LAN reachability may still exist; test and document the limit of this operating restriction. Keep feature-level tests in P1-02 through P1-10B.
5. **CI alignment:** add a task before implementation PRs depend on develop CI. Update frontend Playwright and backend/MCP Maven triggers for develop/master; retain Auth's branch triggers but separate secret-free fork PR tests from SonarCloud analysis. Fork PR jobs must not access upstream secrets; first-time contributor runs may require maintainer approval. Keep Docker publishing only on upstream master and verify Render branch mapping.
6. **P1-10 split:** create P1-10A for backend import/export (Dev1, QA Dev2) after P1-03; create P1-10B for frontend transfer orchestration in `src/js/app/data-transfer.js` (Dev2, QA Dev1) after P1-08 and P1-10A. Both preserve ID remapping, transactional safety, participant resolution, relationships and legacy import compatibility.

### 13.3 Additional scoped cards proposed

**Proposed security card A — Auth Server: add signed OAuth client_id claim**

- Repository: webtools-auth only.
- Set a signed access-token claim from the server-side RegisteredClient during token creation/refresh.
- Preserve uid, email/profile, issuer, scope and resource audience behavior.
- Test kanban-web, kanban-claude, kanban-antigravity and unknown registered clients, including refresh issuance.
- No database migration is expected for a token-customizer-only change.
- Blocks P1-05. Requires explicit Team Lead approval before implementation.

**Proposed security card B — Prove and close backend actor/client trust path**

- Inspect Backend, MCP, API Gateway, Auth Server and Config Server source plus the active homelab and Render test service configuration.
- Verify JWT signature (RS256/JWKS), issuer, expiry/not-before, exact audience, required method scopes and fail-closed behavior on both Cloudflare→Gateway and MCP→Gateway (`localhost:8090`) paths. For MCP tool operations, verify that the forwarded bearer token is checked again by the Gateway's protected Backend route with the Backend audience and method-specific read/write scope.
- Verify that every Backend-consumed or planned actor/client context header is overwritten or stripped. Current code replaces the named `X-User-*` fields but does not blanket-strip arbitrary client identity headers; add coverage before any new identity header is trusted.
- Close the Render test Backend's public direct-access bypass (public service URL, `0.0.0.0/0` allow-list) by making it Gateway-only or independently validating bearer tokens at the Backend. Basic Auth between Gateway and Backend may be defense in depth but does not replace a trusted actor/client validation boundary. Verify that direct requests and spoofed identity headers are rejected.
- Dev1 and Dev2 must use Render test only and must not access homelab Kanban LAN endpoints or call the LAN Backend directly. Their homelab runtime location may still make the Backend technically reachable, so this is an operating restriction rather than network isolation. The human-only guarantee against agents on the LAN depends on compliance. P1-11 must verify/document the rule and residual limitation; a stronger guarantee requires a technical control such as network isolation or independent Backend authentication.
- Add decoder integration tests for signature, issuer and timestamps, plus filter tests for all spoofed identity/client headers and attempted direct Backend access to the public Render test service.
- The MCP routing README correction was merged by PR #13 to master at [`a8d35469c869`](https://github.com/ikoyski/webtools-kanban-mcp/commit/a8d35469c86906d4934c5d99f7923b416826a7c1). This documentation change does not close runtime trust-path verification.
- Blocks P1-05. Any implementation scope must be separately approved if it extends existing cards.

**Proposed CI card C — Align branch CI for fork-based contributions**

- Repositories: Kanban frontend, Backend, MCP and Auth Server workflows.
- Trigger secret-free compile/build/unit/integration checks on PRs to develop and master, including fork PRs; use minimal read-only `GITHUB_TOKEN` permissions and no upstream secrets.
- Split SonarCloud from the normal build/test job. Run Sonar only on trusted upstream branch pushes or trusted same-repository events where `SONAR_TOKEN` is available. Do not use `pull_request_target` to execute fork code with secrets.
- Configure/verify first-time contributor workflow approval in GitHub Actions; an upstream maintainer may need to approve the first fork run.
- Change frontend Playwright and Backend/MCP Maven triggers to include develop and master. Auth already has both branch triggers but its secret-dependent Sonar execution must be separated from fork-safe checks.
- Preserve Docker Hub publishing only on pushes to upstream master. Do not publish fork PR artifacts or develop test builds as production `latest`.
- Verify develop checks are required for upstream feature PRs and master checks for promotions. Confirm Render test services track develop and production services track master.
- Owner: Dev1 for Backend/MCP/Auth workflows and Dev2 for frontend Playwright; QA is the other DevN. Both work through forks and no upstream Write permission.

**Operational verification item — Render branch mapping**

The frontend README references a Render test site, but no render.yaml or Render service branch setting was visible in the checked-in source. Confirm in the Render control plane that each test service tracks develop and each production service tracks master (or document an approved alternative). Do not infer branch configuration from the service URL.

## 14. Traceability: FR / AC to P1-02 through P1-13

This table maps requirements to implementation and verification cards. P1-11 cross-cutting tests do not replace feature-level tests in P1-02 through P1-10.

| Requirement | Primary implementation card(s) | Verification / pilot card(s) | Notes |
|---|---|---|---|
| FR-1 work item type | P1-02, P1-06 | P1-11 | Structured field and UI |
| FR-2 developer assignment | P1-02, P1-06 | P1-11 | Assignment does not grant access |
| FR-3 independent QA assignment | P1-02, P1-04, P1-06 | P1-11 | Backend enforces distinct participants |
| FR-4 participant catalog | P1-02, P1-06 | P1-11 | DevN identities and ChatGPT relay |
| FR-5 requirement traceability | P1-02, P1-06 | P1-11 | URL and FR/AC links |
| FR-6 task acceptance criteria | P1-02, P1-06 | P1-11 | Normalized criterion records |
| FR-7 dependencies | P1-03, P1-07, P1-09 | P1-11 | Backend validation, UI and MCP |
| FR-8 blocker details | P1-03, P1-07 | P1-11 | Reason, owner, impact, next action |
| FR-9 review checkpoint | P1-04, P1-07, P1-09 | P1-11 | No extra mandatory columns |
| FR-10 QA outcome | P1-04, P1-09 | P1-11 | Assigned QA, exact PR SHA |
| FR-11 senior review | P1-04, P1-09 | P1-11 | Designated senior reviewer or Team Lead only |
| FR-12 merge authorization | P1-05, P1-08 | P1-11 | Signed claim prerequisite; SHA bound |
| FR-13 test deployment evidence | P1-03, P1-04, P1-08, P1-09 | P1-11 | Manual vs verified provenance |
| FR-14 human acceptance | P1-05, P1-08 | P1-11 | Team Lead and kanban-web only |
| FR-15 production authorization | P1-05, P1-08 | P1-11, P1-12 | Explicit auth plus release verification |
| FR-16 structured handoff | P1-03, P1-04, P1-07, P1-09 | P1-11 | Append-only activity |
| FR-17 revision cycle | P1-04, P1-07, P1-09 | P1-11 | New SHA requires fresh evidence |
| FR-18 activity history | P1-03, P1-07, P1-09 | P1-11 | Append-oriented events |
| FR-19 GitHub references | P1-03, P1-08, P1-09 | P1-11 | Manual references in Phase 1 |
| FR-20 deployment references | P1-03, P1-08, P1-09 | P1-11, P1-12 | Test and production distinct |
| FR-21 manual vs verified facts | P1-03, P1-08, P1-09 | P1-11 | No false VERIFIED state |
| FR-22 Ready validation | P1-04 | P1-11 | Backend gate, profile enabled |
| FR-23 In Review validation | P1-04 | P1-11 | PR or non-code exception |
| FR-24 Ready to Merge validation | P1-04, P1-05 | P1-11 | QA/senior/human/deploy/acceptance gates |
| FR-25 Done validation | P1-04, P1-05 | P1-11, P1-12 | Production authorization/verification |
| FR-26 MCP workflow support | P1-09 | P1-11 | Permitted writes, human decisions read-only |
| FR-27 confirmed MCP operations | P1-09 | P1-11 | Backend response is authoritative |
| FR-28 permissions and human-only decisions | P1-05, P1-09 | P1-11 | Positive kanban-web allowlist |
| FR-29 general-purpose operation | P1-02, P1-06 | P1-11 | Profile disabled by default |
| FR-30 workflow profile | P1-02, P1-06 | P1-11 | Per-board opt-in |
| FR-31 card summary (Phase 2) | P1-13 | Phase 2 verification | Deferred |
| FR-32 workflow filters (Phase 2) | P1-13 | Phase 2 verification | Deferred |
| FR-33 responsive experience | P1-06, P1-07, P1-08 | P1-11 | Feature-level browser tests |
| FR-34 import/export | P1-10A, P1-10B | P1-11 | Backend validation/persistence and frontend transfer orchestration |

### Acceptance criteria traceability

| AC | Primary implementation card(s) | Verification / pilot |
|---|---|---|
| AC-1 existing boards/cards load | P1-02, P1-03, P1-10A, P1-10B | P1-11 |
| AC-2 profile toggle, no column changes | P1-02, P1-06 | P1-11 |
| AC-3 different developer and QA | P1-02, P1-04, P1-06 | P1-11 |
| AC-4 requirement and FR/AC refs | P1-02, P1-06 | P1-11 |
| AC-5 task-level checkable criteria | P1-02, P1-06 | P1-11 |
| AC-6 dependency validation/cycles | P1-03, P1-07, P1-09 | P1-11 |
| AC-7 blocker detail | P1-03, P1-07 | P1-11 |
| AC-8 checkpoint with no new columns | P1-04, P1-07, P1-09 | P1-11 |
| AC-9 QA/senior review exact revision | P1-04, P1-09 | P1-11 |
| AC-10 SHA-bound merge authorization | P1-05, P1-08 | P1-11 |
| AC-11 deployed SHA/evidence | P1-03, P1-04, P1-08 | P1-11 |
| AC-12 Team Lead acceptance | P1-05, P1-08 | P1-11 |
| AC-13 production authorization/release | P1-05, P1-08 | P1-11, P1-12 |
| AC-14 chronological actor/time history | P1-03, P1-07 | P1-11 |
| AC-15 base permissions plus MCP restriction | P1-05, P1-09 | P1-11 |
| AC-16 confirmed MCP writes/errors | P1-09 | P1-11 |
| AC-17 import/export legacy compatibility | P1-10A, P1-10B | P1-11 |
| AC-18 Phase 2 filters | P1-13 | Phase 2 |
| AC-19 automated tests | P1-02 through P1-10B feature tests | P1-11 cross-cutting |
| AC-20 full lifecycle pilot | P1-12 | Team Lead acceptance |
| AC-21 exact SHA and rebase policy | P1-04, P1-05, P1-09 | P1-11 |
| AC-22 MCP reads but never mutates human decisions | P1-05, P1-09 | P1-11 |
| AC-23 manual exact-SHA confirmation | P1-08 | P1-11 |
| AC-24 signed OAuth client ID and Team Lead | Auth claim prerequisite, trust-path prerequisite, P1-05 | P1-11 |

## 15. Operational limits and review requests

- Repository source access is confirmed for all required source files. The default branch SHAs, develop branch presence and ahead/behind state are in §§2–3.
- The Dev1/Dev2 matrix documents personal forks and Read-only upstream access for public repositories; fork existence, exact permissions and GitHub Actions approval settings must be verified per account. The private Config Server remains Team Lead-controlled.
- The Render test workspace and live service branch/deploy configuration were inspected on 2026-11-28: Gateway, Config Server and Backend are on `develop`, with active deploy commits `12b410c`, `61fc094` and `383b819` respectively. The active Render test Backend is publicly addressable with `0.0.0.0/0`; this is a confirmed direct-access trust-boundary gap, not a passed isolation check. The Render **Kanban MCP** service's attempted deploy of README-only commit `83431569` failed at startup after Config Server returned HTTP 429; the previous Render MCP deploy remains the last successful deploy record. Separately, the Team Lead confirmed the homelab Kanban MCP deployment and test passed.
- The Team Lead confirmed the homelab Cloudflare Tunnel exposes only Auth Server, API Gateway and Homelab Management MCP; the Kanban Backend and Kanban MCP are not direct Cloudflare origins. Dev1 and Dev2 must use the Render Kanban web/MCP environment only and must not use LAN URLs or call the LAN Backend directly. Their runtimes are on the LAN and may technically reach the Backend, so this is an operating restriction rather than technical isolation. The human-only guarantee against those agents on the LAN depends on compliance and is a residual limitation that P1-11 must test/document.
- The Team Lead clarified that Config Server's `webtools-kanban-mcp.yaml` routes MCP through the API Gateway at `localhost:8090`; this bypasses Cloudflare only. The MCP README correction was merged to master by PR #13 at [`a8d35469c869`](https://github.com/ikoyski/webtools-kanban-mcp/commit/a8d35469c86906d4934c5d99f7923b416826a7c1). Gateway code and checked-in route configuration support the intended JWT path, but homelab runtime token/scope validation and spoofed-header behavior over both ingress paths still require runtime verification. The LAN Backend is reachable from LAN-based AI runtimes under the current network arrangement; the Render-only rule is not technical isolation.
- ChatGPT has a dedicated authenticated Kanban user for architecture/senior-review attribution. The Team Lead may human-operate that account to relay ChatGPT-authored entries; use `TEAM_LEAD_RELAY` provenance and do not claim autonomous ChatGPT MCP activity unless independently confirmed.
- ChatGPT and Claude.ai use the accepted Team Lead GitHub credential context; Dev1 and Dev2 use their own GitHub identities and personal forks. GitHub actor identity, PR review and commit author fields alone do not prove which participant authored or reviewed work, nor do they prove human authorization.
- No implementation code or migration was added to any of the four service repositories.

### Dev1 — independent technical QA

Review this design against the approved requirements revision and inspected source baselines, including the Gateway. Config Server review is limited to Team Lead-provided/sanitized configuration excerpts; Dev1 has no direct access to the private homelab configuration repository. Focus on:
- Team Lead/OWNER distinction and least privilege
- Missing signed client_id claim and separate Auth Server card
- Backend/MCP actor trust path, gateway JWT validation on both ingress paths, header spoofing and alternate direct service access
- Flyway migration order, relational constraints and backward compatibility
- API/MCP consistency and modern/legacy tool parity
- revision/SHA staleness, append-only history and protected decision rules
- import/export ID remapping and transaction safety
- branch comparison, CI mismatch and file ownership

QA report must include the PR head SHA and PASS / FAIL / NEEDS CLARIFICATION, findings, evidence, checks performed and limitations. QA is read-only.

### Claude.ai — coordinator review

Review:
- FR/AC traceability and task boundaries
- P1-02 to P1-12 Phase 1 dependency sequencing; P1-13 remains Phase 2 and does not block the pilot
- removal of P1-13 from P1-01's Phase 1 block list
- single-writer assignments for hot UI/backend/MCP/Gateway/migration files and the Team Lead-controlled Config Server boundary
- separate security and CI prerequisite cards
- card scope and owner/QA changes before any implementation task enters Ready

Claude.ai performs the coordinator review against the actual upstream PR and design revision using its available repository access, then records the coordination result under its own Kanban identity. Repository actor attribution remains separate from the coordinator's Kanban identity.

### Team Lead

1. Correct only the requirements header status to reflect the existing §17 Approved record, preserving the approved content and exact revision reference.
2. Review and approve/adjust the architecture decisions and proposed scoped follow-up cards.
3. Have the coordinator update P1-01 dependency/block metadata: P1-13 is Phase 2 and must not block Phase 1 work.
4. Ensure CI on develop and master is in place before feature PRs depend on develop checks.
5. Confirm the live Render service mappings before the first test deployment.
6. Keep P1-05 protected decision implementation blocked until the signed client claim and verified backend actor/client trust path are resolved and separately approved.

**Draft only. No service source was changed, no Kanban status was changed, and nothing was merged.**
