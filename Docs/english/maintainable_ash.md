# Maintainable Ash

**Project coding standard for maintainable Ash domains, resources, actions, policies, and workflows**

Status: normative  
Audience: humans and code-generating agents  
Last reviewed: 2026-08-24

Ash is the default application/domain framework for this project. We use it to reduce hand-written plumbing, but declarative code can still become difficult to maintain when every contributor invents a different resource structure or bypasses the framework whenever a feature becomes non-trivial.

This document defines one uniform approach.

The keywords **MUST**, **SHOULD**, and **MAY** are intentional.

---

# 1. The mental model

Use this model consistently:

```text
Domain      = business capability boundary
Resource    = domain concept / entity / behavior
Action      = use case
Argument    = use-case input
Validation  = rule that can reject input/state
Change      = deterministic mutation of a changeset
Preparation = deterministic modification of a read/query
Calculation = derived value
Aggregate   = data-layer aggregate
Policy      = authorization rule
Code interface = application's public Elixir API to the domain
Reactor     = explicit multi-step / multi-resource workflow
Oban        = durable asynchronous execution
```

Do not recreate a parallel service-layer architecture next to Ash.

---

# 2. Canonical call path

Normal application code SHOULD flow through this path:

```text
Phoenix LiveView / Controller / API / Oban worker
                         ↓
                  Domain code interface
                         ↓
                      Action
              ┌──────────┼──────────┐
              ↓          ↓          ↓
         validation    policy      change
              └──────────┼──────────┘
                         ↓
                    data layer
                         ↓
                    PostgreSQL
```

Avoid this:

```text
LiveView
  ↓
Ash.Query.filter(...)
  ↓
Ash.read!(...)
  ↓
Repo.transaction(...)
  ↓
provider SDK
```

The web layer should describe user interaction, not assemble domain behavior.

---

# 3. Organize around domains and resources

Ash's own usage rules recommend organizing code around domains/resources and creating domain-specific actions instead of generic CRUD-only APIs.

Prefer capability boundaries such as:

```text
MyApp.Accounts
MyApp.Tenancy
MyApp.Sites
MyApp.Assets
MyApp.Billing
MyApp.Commerce
MyApp.Booking
```

Each domain contains resources that belong to that capability.

Avoid one enormous `Core` domain containing every resource.

Avoid creating a domain merely because files happen to share a database table prefix.

---

# 4. Resource names represent domain concepts

Good resources:

```text
Commerce.Product
Commerce.Order
Commerce.InventoryAdjustment
Billing.Subscription
Sites.TemplateVersion
Assets.Classification
```

Suspicious resources:

```text
Common.Record
Core.Item
Helpers.Configuration
Data.GenericEntity
```

If the name does not explain the domain concept, the model is probably under-specified.

A resource SHOULD be focused enough that its actions/policies can be understood as one coherent capability.

---

# 5. Actions are use cases, not database verbs

Generic actions are useful primitives, but the application contract SHOULD use domain language.

Prefer:

```text
register_user
invite_member
publish_site
verify_domain
approve_asset
place_order
reserve_inventory
cancel_booking
accept_quote
```

Avoid exposing only:

```text
create
update
destroy
```

when the operation has business semantics.

Specific action names make authorization, validation, telemetry, tests, and later behavior changes much easier to understand.

---

# 6. Put business logic in actions

If a rule belongs to an operation on a resource, model it in the action using Ash mechanisms first.

Preferred hierarchy:

1. attribute constraints;
2. action arguments;
3. built-in validations/changes/preparations;
4. expressions/calculations/aggregates;
5. reusable custom validation/change/preparation module;
6. action hooks where transaction timing matters;
7. generic/manual action where the operation is not CRUD-shaped;
8. Reactor for an explicit multi-resource workflow;
9. raw Ecto/SQL only as a justified escape hatch.

Avoid moving core business logic into arbitrary `Services.*` modules simply because the Ash DSL became unfamiliar.

Extract reusable implementation into named modules when it improves clarity, but keep the action as the domain entry point.

---

# 7. Define action inputs explicitly

Write actions MUST explicitly define what callers may provide.

Prefer:

```elixir
create :create_product do
  accept [:name, :description]

  argument :initial_price, :money do
    allow_nil? false
  end
end
```

Do not broadly accept every writable field on public actions.

Avoid:

```elixir
accept :*
```

for externally reachable actions unless there is an exceptional and reviewed reason.

Use action arguments for values that are part of the use case but not necessarily persisted directly.

Examples:

```text
password confirmation
invitation token
checkout idempotency key
requested plan
uploaded temporary object key
```

---

# 8. Do not duplicate validation

Use the narrowest native mechanism that expresses a constraint.

If an attribute already has:

```elixir
allow_nil? false
constraints min_length: 1
```

avoid adding another action validation that says the same thing.

Use action validations for domain rules that depend on the action or multiple inputs.

Custom validations SHOULD be atomic when possible so they remain correct with atomic/bulk operations.

Database constraints MUST still protect invariants that must survive races across multiple nodes.

---

# 9. Canonical Ash Resource section order

`Spark.Formatter` SHOULD enforce one section order for all resources.

Use this project default:

```text
resource
code_interface
actions
policies
pub_sub
preparations
changes
validations
multitenancy
attributes
relationships
calculations
aggregates
identities
```

Extension-specific sections may appear according to the formatter configuration.

Humans SHOULD NOT manually debate DSL section placement. The formatter decides.

---

# 10. Canonical Ash Domain section order

Use this order:

```text
resources
policies
authorization
domain
execution
```

Again, `Spark.Formatter` is the authority.

---

# 11. Domain code interfaces are the application API

Ash's current guidance explicitly prefers code interfaces instead of scattering direct `Ash.*` calls through application code.

Define normal application entry points on the domain:

```elixir
resources do
  resource MyApp.Commerce.Product do
    define :list_products, action: :read
    define :get_product, action: :read, get_by: [:id]
    define :create_product, action: :create_product
  end
end
```

Then call:

```elixir
Commerce.get_product!(id, scope: scope)
```

rather than:

```elixir
Product
|> Ash.Query.filter(id == ^id)
|> Ash.read_one!()
```

inside LiveViews/controllers.

Code interfaces form a discoverable, testable contract and allow internals to evolve.

---

# 12. Web modules must not become Ash query builders

LiveViews/controllers SHOULD NOT call `Ash.get!/2`, `Ash.load!/2`, `Ash.read!/1`, or manually build queries as their normal data-access pattern.

Prefer code-interface options:

```elixir
Commerce.list_products!(
  query: [
    filter: [active: true],
    sort: [inserted_at: :desc],
    limit: 25
  ],
  load: [:primary_image],
  scope: scope
)
```

If a query pattern becomes important/repeated, give it a named read action or code interface instead of duplicating query construction.

---

# 13. Keep domain interfaces cohesive

A domain's code interface SHOULD expose the set of operations that other layers need.

Do not expose every resource action automatically.

The code interface is intentionally an anti-corruption boundary between framework internals and application callers.

A useful review question is:

> Could a new contributor understand the capability by reading the domain's code interfaces?

If not, the domain API may be too implicit.

---

# 14. Use `get_by` and identities

When reading by a primary key or identity, prefer a code interface with `get_by`.

```elixir
define :get_tenant_by_slug, action: :read, get_by: [:slug]
```

Back it with an Ash identity/database unique constraint when uniqueness is part of the model.

Do not repeatedly hand-write uniqueness filters throughout callers.

---

# 15. Authorization is policy-driven

Authorization MUST live in Ash policies for Ash-controlled resources rather than being scattered across UI checks and controller branches.

UI conditions are presentation conveniences, not security.

A hidden button is not authorization.

Every externally reachable action must have an intentional authorization story.

---

# 16. Set actor/scope early

Current Ash guidance requires the actor/context to be set when building the query/changeset/input, not patched in after the fact.

With code interfaces, pass the project scope consistently:

```elixir
Commerce.place_order!(params, scope: socket.assigns.scope)
```

Inside hooks/callbacks, use the supplied action context rather than reconstructing authorization state manually.

Do not load an actor from random global/process state.

---

# 17. Policy logic must be readable

Ash policies evaluate with semantics that can surprise contributors if several `authorize_if` checks are treated mentally as AND conditions.

Use patterns deliberately:

```text
forbid_unless = condition that must be true
authorize_if  = condition that can decide authorization
bypass        = exceptional actor may bypass normal policies
```

Use bypass policies almost exclusively for clearly defined administrative access.

Complex reusable rules SHOULD be named checks instead of dense repeated policy expressions.

Field policies SHOULD protect sensitive fields when record access and field access differ.

---

# 18. `authorize?: false` is an escape hatch

Use `authorize?: false` only when the caller is an intentional trusted system/administrative path and authorization truly does not apply.

Do not use it to make a failing policy test pass.

Every production use SHOULD be easy to search and review.

In tests, `authorize?: false` is acceptable when authorization is not the subject of the test; authorization behavior itself MUST have dedicated tests.

---

# 19. Multitenancy is mandatory at the domain boundary

For tenant-owned resources, tenant context MUST come from a trusted resolved scope such as hostname/session/job metadata.

Never accept a tenant identifier from an arbitrary request body and then treat it as authorization.

Requirements:

- tenant context propagates through code interfaces;
- background jobs persist tenant context;
- cross-tenant admin operations use an explicit privileged path;
- tenant-owned resources are consistently configured for multitenancy;
- tests prove tenant A cannot read/update/delete tenant B's data.

Application multitenancy does not replace database constraints where a database invariant is required.

---

# 20. Relationships model semantics

Prefer explicit Ash relationships over manually passing foreign keys around application layers.

Use `manage_relationship` or appropriate relationship changes when the action's semantics are relationship management.

Foreign keys MAY still be accepted internally when doing so is simpler and safe, but public APIs should normally express domain intent rather than relational plumbing.

Relationships that imply uniqueness/ownership SHOULD have corresponding identities or database constraints where appropriate.

---

# 21. Use calculations and aggregates before post-processing

When a derived value belongs to the domain and can be expressed as an Ash calculation or aggregate, prefer that over loading large datasets and post-processing them in Elixir.

Benefits include:

- composable queries;
- consistent API behavior;
- data-layer execution;
- fewer N+1 patterns;
- reuse across LiveView/API/jobs.

Do not force calculations into the data layer when the logic is truly external or side-effecting.

---

# 22. Avoid N+1 loading patterns

Declare/load relationships intentionally through Ash.

Do not loop over records and issue one read per record unless the dataset is provably tiny and the behavior is explicit.

Prefer one shaped query/load plan.

Use code-interface `load:` options for caller-specific shaping when a separate named action is unnecessary.

---

# 23. State transitions are actions

When a resource has meaningful lifecycle states, transitions SHOULD be explicit domain actions and, where useful, `AshStateMachine` transitions.

Example:

```text
Order
  pending_payment
  paid
  processing
  fulfilled
  cancelled
  refunded
```

Prefer:

```text
capture_payment
fulfill_order
cancel_order
refund_order
```

over a generic:

```text
update(status: ...)
```

This makes policies, side effects, validation, and audit history attach to the transition that caused them.

---

# 24. Side effects respect transaction boundaries

Choose action hooks based on when a side effect is safe.

Use transaction-local hooks for logic that must participate in the transaction.

Use after-transaction/durable jobs for external side effects that cannot be rolled back, such as:

```text
email
webhook
payment-provider request
DNS update
AI inference
```

Do not perform an irreversible external side effect and then assume a database rollback will undo it.

For important external work, persist intent and execute/retry through Oban.

---

# 25. Multi-resource workflows are explicit

When a use case genuinely spans multiple resources and compensating/step semantics matter, use Reactor (and Oban when durable async execution is needed) rather than a giant action hook or an ad-hoc service module.

Example:

```text
ProvisionTenant
  create tenant
  install capabilities
  create owner membership
  clone template config
  allocate subdomain
  enqueue asset processing
  send ready notification
```

Keep each step's domain operation behind its normal code interface/action where practical.

---

# 26. Oban workers are orchestration shells

An Oban worker SHOULD NOT contain a second copy of business logic.

Preferred:

```elixir
def perform(%Oban.Job{args: %{"asset_id" => asset_id, "tenant_id" => tenant_id}}) do
  scope = Scope.system_for_tenant!(tenant_id)
  Assets.classify_asset(asset_id, scope: scope)
end
```

The Ash action remains testable independently of job execution.

Persist idempotency keys for provider/webhook workflows when retries can repeat an operation.

---

# 27. Database constraints are part of the Ash design

Ash validations provide good domain errors; PostgreSQL constraints provide race-safe truth.

Critical invariants SHOULD exist at both appropriate layers.

Examples:

- unique hostname;
- unique provider event ID;
- one active membership for a constrained identity;
- non-negative/consistent inventory semantics;
- booking collision constraints where applicable.

Do not rely only on an application-level `read then write` check for uniqueness under concurrency.

---

# 28. Prefer atomic operations for concurrent mutations

When multiple callers may update the same data, prefer Ash atomic operations / data-layer atomic expressions and database transactions over:

```text
read value
modify in Elixir
write value
```

Examples:

```text
inventory decrement
usage counter increment
credit consumption
attempt counter
```

If a custom validation/change can be atomic, implement its atomic callback.

---

# 29. Migrations are generated, then reviewed

Use Ash/Igniter/codegen tooling for resource/migration changes where supported.

Generated code is not exempt from review.

Before merging a migration, verify:

- locks and table rewrites are acceptable;
- indexes match query patterns;
- unique/check/exclusion constraints represent invariants;
- destructive changes have a rollout plan;
- backwards compatibility exists when old/new releases may overlap;
- down/rollback expectations are understood.

Never edit a migration already executed in production; create a new migration.

---

# 30. Use Ash extensions before building framework code

Before implementing a cross-cutting subsystem, check the Ash ecosystem.

Examples include:

```text
AshPostgres
AshAuthentication
AshOban
AshStateMachine
AshArchival
AshPaperTrail
AshRateLimiter
AshMoney
AshCloak
AshDoubleEntry
AshTypescript
AshAI
AshJsonApi
AshGraphql
```

An extension should still be reviewed for maturity, license, and fit, but project-specific reinvention is the last option.

---

# 31. Escape hatches have a narrow boundary

Raw Ecto, Repo calls, fragments, and handwritten SQL are allowed when they provide a material capability or performance benefit that Ash cannot express adequately.

Requirements for an escape hatch:

1. keep it behind a domain/code-interface boundary;
2. document why normal Ash facilities were insufficient;
3. add focused tests;
4. preserve tenancy/authorization expectations explicitly;
5. preserve telemetry/error conventions;
6. do not let the escape hatch become the casual pattern for new features.

---

# 32. Testing goes through code interfaces

Ash's current testing guidance prefers testing resource behavior through domain code interfaces.

Preferred:

```elixir
test "owner can publish a draft site" do
  site = generate(site_generator(status: :draft))
  owner = generate(owner_generator(site.tenant_id))

  assert %Site{status: :published} =
           Sites.publish_site!(site, scope: Scope.for(owner))
end
```

Also test:

- policy behavior using `Ash.can?/...` or generated authorization helpers;
- validation errors;
- tenant isolation;
- state-transition restrictions;
- database race/identity invariants;
- side-effect job enqueueing where contractual.

Use `Ash.Generator`/project generators for reusable test data.

Identity values in async tests MUST be globally unique to avoid intermittent deadlocks/conflicts.

---

# 33. Raising vs tuple interfaces

Use non-raising code-interface forms when failure is expected and part of the caller's control flow.

Use raising forms when the operation should succeed under the caller's invariant, especially in setup/tests or internal paths where crashing is preferable to silently continuing with invalid state.

Do not write:

```elixir
{:ok, user} = Accounts.register_user(params)
```

merely to force a crash. Prefer the generated `!` interface when the intent is explicitly "must succeed".

---

# 34. Keep error translation at boundaries

Ash error classes carry useful domain/framework information.

Do not stringify every error deep in the domain.

Translate errors into HTTP/UI/provider-facing representations at the boundary that knows the presentation contract.

For example:

```text
Ash.Error.Forbidden → HTTP 403 / hidden UI operation
Ash.Error.Invalid   → form/action validation feedback
provider timeout    → retryable job/provider error
```

Do not leak internal stack traces/provider payloads to customers.

---

# 35. Generated TypeScript clients use AshTypescript

When TypeScript/React frontends consume Phoenix/Ash, prefer generated types/code interfaces via AshTypescript rather than maintaining duplicate DTOs manually.

Only expose the actions the frontend needs.

Frontend generation MUST NOT become a reason to mark every resource/action public.

---

# 36. Do not expose framework internals as the product contract

External/public APIs need a deliberate compatibility policy.

A resource's internal attribute names and every internal action do not automatically constitute a stable public API.

For public integrations, expose explicit AshJsonApi/AshGraphql/controller contracts only when needed and version/bound them appropriately.

The internal domain code interface may evolve faster than a public third-party API.

---

# 37. Resource-size warning signs

Refactor/reconsider a resource when several of these appear:

- dozens of unrelated actions;
- unrelated policy groups;
- attributes representing multiple lifecycle concepts;
- many actions that only proxy another resource;
- custom changes with unrelated responsibilities;
- every new feature adds another boolean flag;
- tests require huge setup unrelated to the action under test.

Do not split a cohesive resource solely to satisfy a line-count rule. Split when the domain concepts/lifecycles are genuinely distinct.

---

# 38. Domain-size warning signs

Consider splitting a domain when:

- its public code interface has unrelated audiences/use cases;
- policies and resources form independent capability clusters;
- deployment/team boundaries genuinely differ;
- changes routinely require understanding unrelated resource groups.

Do not split domains merely to mirror folders or database schemas.

---

# 39. How to add a new feature

Use this sequence by default:

1. Identify the owning domain.
2. Identify whether an existing resource owns the behavior.
3. Name the use case as an action.
4. Define explicit arguments/accepted fields.
5. Add constraints/validations.
6. Add authorization policy.
7. Add changes/preparations/calculations as needed.
8. Add database constraint/index if the invariant/query requires it.
9. Expose the action through the domain code interface.
10. Add tests through that interface.
11. Add Oban/Reactor only if durable async/multi-step behavior is required.
12. Add web/API UI code last.

This sequence keeps domain logic from leaking upward into Phoenix UI modules.

---

# 40. Pull request checklist for Ash code

- [ ] Resource belongs to the correct domain.
- [ ] New operation has a domain-specific action name.
- [ ] Write action has explicit accepted fields/arguments.
- [ ] Domain code interface exposes the intended caller contract.
- [ ] LiveView/controller does not manually assemble Ash queries unnecessarily.
- [ ] Actor/scope/tenant context is propagated correctly.
- [ ] Authorization is policy-based and tested.
- [ ] Sensitive fields have field policies/encryption where required.
- [ ] Validation is not duplicated unnecessarily.
- [ ] Race-sensitive invariant has database enforcement.
- [ ] State change is modeled as a transition/action rather than generic status editing.
- [ ] Irreversible side effects occur at a safe transaction boundary.
- [ ] Durable/retryable external work uses Oban.
- [ ] Multi-resource workflow uses a clear orchestration mechanism.
- [ ] Ash extension was considered before custom framework code.
- [ ] Raw Ecto/SQL escape hatch has a documented reason and tests.
- [ ] Tests call the domain interface and include tenant/policy coverage where applicable.
- [ ] `Spark.Formatter` produces canonical DSL ordering.

---

# Sources and rationale

This standard is based primarily on current upstream Ash guidance:

- Ash documentation: https://hexdocs.pm/ash/
- Ash framework repository: https://github.com/ash-project/ash
- Ash usage rules — code structure: https://github.com/ash-project/ash/blob/main/usage-rules/code_structure.md
- Ash usage rules — code interfaces: https://github.com/ash-project/ash/blob/main/usage-rules/code_interfaces.md
- Ash usage rules — actions: https://github.com/ash-project/ash/blob/main/usage-rules/actions.md
- Ash usage rules — authorization: https://github.com/ash-project/ash/blob/main/usage-rules/authorization.md
- Ash usage rules — testing: https://github.com/ash-project/ash/blob/main/usage-rules/testing.md
- Ash development utilities / Spark formatter: https://hexdocs.pm/ash/development-utilities.html
- UsageRules: https://github.com/ash-project/usage_rules

When Ash changes its recommended patterns, update this standard rather than preserving a house convention that fights the framework.
