# Maintainable Elixir

**Project coding standard for production Elixir/Phoenix systems**

Status: normative  
Audience: humans and code-generating agents  
Last reviewed: 2026-08-24

This document defines the default way we write Elixir. Its goal is not to maximize cleverness or minimize line count. Its goal is to make code predictable to read, safe to change, easy to test, and uniform across contributors.

The keywords **MUST**, **SHOULD**, and **MAY** are intentional.

---

## 1. Core principle: boring code wins

Prefer code whose behavior is obvious from the module, function name, arguments, and return value.

In order of preference:

1. Elixir standard library.
2. Existing project abstraction.
3. Mature dependency already approved by the project.
4. A small explicit function/module.
5. A macro or framework-like abstraction only when repetition and semantics justify it.

Do not create abstraction merely to avoid a few repeated lines. Optimize for the next reader.

---

## 2. Formatting is not a design discussion

`mix format` is the canonical formatter. Contributors MUST NOT hand-format code in a way that fights the formatter.

CI MUST run:

```bash
mix format --check-formatted
```

The formatter configuration is part of the codebase and MUST be committed.

For Phoenix + Ash projects, use the relevant formatter plugins so `.heex` and Ash DSL blocks are canonicalized automatically. See `elixir_code_uniformity.md`.

---

## 3. Static quality gates

Every production Phoenix project SHOULD have a single local command that runs the same essential checks as CI.

Minimum checks:

```bash
mix format --check-formatted
mix compile --warnings-as-errors
mix credo --strict
mix test
```

Phoenix applications SHOULD additionally run Sobelow in CI. Dialyzer SHOULD be introduced once the project's baseline is clean enough that new warnings are actionable.

Warnings MUST NOT be normalized as harmless background noise.

---

## 4. Organize modules by domain, not technical grab-bags

Prefer:

```text
MyApp.Accounts.User
MyApp.Accounts.Invitation
MyApp.Billing.Subscription
MyApp.Commerce.Order
MyApp.Assets.ImageProcessor
```

Avoid vague modules such as:

```text
MyApp.Utils
MyApp.Helpers
MyApp.Common
MyApp.Misc
```

A module MUST have one coherent reason to change.

If a `Utils` module begins to emerge, name the actual responsibility and move the functions there.

---

## 5. Public interfaces should be small

Expose the smallest useful API.

Use `defp` unless another module genuinely needs the function.

Public functions SHOULD communicate domain intent:

```elixir
reserve_inventory(order)
activate_subscription(subscription)
classify_asset(asset)
```

Avoid APIs that expose implementation choreography:

```elixir
set_order_status(order, :reserved)
run_step_3(order)
update_flag(record, true)
```

Public modules SHOULD have `@moduledoc`. Public functions whose behavior is not self-evident SHOULD have `@doc` and useful examples.

Typespecs SHOULD be used for public boundaries and non-obvious data structures. Do not add meaningless typespecs that merely restate `term()`.

---

## 6. Prefer pattern matching to branching

Use function heads and guards when they describe distinct valid shapes cleanly.

Preferred:

```elixir
def display_name(%User{name: name}) when is_binary(name) and name != "", do: name
def display_name(%User{email: email}), do: email
```

Less preferred:

```elixir
def display_name(user) do
  if user.name && user.name != "" do
    user.name
  else
    user.email
  end
end
```

Do not force pattern matching when it makes control flow less obvious. Readability is the criterion.

Remember that `%{}` matches every map. Use an explicit guard when checking for an empty map.

---

## 7. Keep functions linear

A function SHOULD read top-to-bottom without requiring the reader to simulate several nested branches.

For sequential fallible operations, prefer `with`:

```elixir
with {:ok, account} <- Accounts.fetch(account_id),
     :ok <- Accounts.ensure_active(account),
     {:ok, invoice} <- Billing.create_invoice(account) do
  {:ok, invoice}
end
```

Do not turn `with ... else` into a second deeply nested control-flow language. If different errors need materially different handling, normalize them in small named functions or handle them at the boundary that understands them.

Nested `case` inside nested `case` SHOULD trigger refactoring.

---

## 8. Expected failure is data

Operations that can fail as part of normal behavior SHOULD return:

```elixir
{:ok, value}
{:error, reason}
```

Exceptions are for exceptional or invariant-breaking conditions, not ordinary control flow.

Use raising `!` functions when failure means the caller cannot reasonably continue or when setup/test code is asserting an invariant.

Preferred:

```elixir
case Payments.charge(order) do
  {:ok, payment} -> {:ok, payment}
  {:error, :card_declined} -> {:error, :payment_declined}
end
```

Avoid:

```elixir
try do
  Payments.charge!(order)
rescue
  _ -> {:error, :payment_failed}
end
```

Do not rescue broadly merely to hide bugs.

---

## 9. Return shapes must be stable

A function SHOULD have one conceptual return contract.

Avoid options that radically change the type returned:

```elixir
# Avoid
list_orders(format: :map)
list_orders(format: :json)
list_orders(raw: true)
```

Prefer separate named operations or a stable domain value followed by explicit presentation at the boundary.

Boolean predicates end in `?`:

```elixir
active?(subscription)
expired?(token)
```

Names beginning with `is_` are reserved for guard-compatible functions/macros.

---

## 10. Data structures communicate intent

Use:

- structs when shape is known;
- maps for genuinely dynamic key/value data;
- keyword lists for optional Elixir API options;
- tagged tuples for explicit variants and expected errors.

Do not use maps as anonymous structs when the shape is central to the domain.

Do not call `String.to_atom/1` on user-controlled input. Atoms are not garbage-collected in the general case and uncontrolled atom creation can exhaust the VM atom table.

Prefer list prepending:

```elixir
[item | items]
```

over repeated append:

```elixir
items ++ [item]
```

when constructing lists incrementally.

---

## 11. Money, time, and identifiers are explicit

Never represent money with floating-point numbers.

Use a money/decimal type appropriate to the domain and always retain the currency.

Persist timestamps in UTC unless a provider contract requires another representation. Store the user's/tenant's timezone separately.

Opaque external IDs SHOULD remain opaque strings. Do not infer semantics from a Stripe ID, provider ID, domain token, etc. unless the provider contract explicitly guarantees it.

---

## 12. Processes model runtime properties, not code organization

This rule is fundamental.

Do not create a GenServer merely because a feature needs a module.

A process is justified by a runtime property such as:

- concurrency;
- isolation;
- ownership of mutable in-memory state;
- lifecycle/supervision;
- back-pressure;
- communication with a stateful external resource.

Pure domain logic SHOULD remain ordinary functions or Ash actions.

Durable business truth MUST NOT live only inside a GenServer. Persist durable truth in the system of record (normally PostgreSQL).

---

## 13. Hide process mechanics behind a domain API

Callers SHOULD NOT scatter `GenServer.call/3`, `GenServer.cast/2`, `send/2`, or raw registry lookups throughout the application.

Preferred:

```elixir
InventoryCache.fetch(product_id)
```

with process interaction contained inside `InventoryCache`.

Avoid:

```elixir
GenServer.call({:via, Registry, {MyRegistry, product_id}}, :fetch)
```

from arbitrary business modules.

This lets implementation evolve without rewriting callers.

---

## 14. Supervise long-lived work

Long-running processes MUST be supervised.

Do not use untracked `spawn/1` for production background work.

Use the appropriate primitive:

- supervised GenServer for stateful runtime services;
- `Task.Supervisor` for supervised short-lived tasks;
- Oban for durable/retryable background jobs;
- `Task.async_stream/3` for bounded parallel transformations.

Concurrency MUST be bounded. Never create unbounded tasks based directly on customer-controlled input.

---

## 15. Avoid hidden global state

The process dictionary SHOULD NOT be used for ordinary application state.

Application environment is configuration, not a mutable runtime database.

Do not mutate `Application.put_env/3` as business logic.

When state must be shared at runtime, choose an explicit owner and interface.

---

## 16. Adapters own external side effects

External providers SHOULD be accessed behind a project-owned boundary.

Example:

```elixir
defmodule MyApp.Payments do
  @callback create_checkout(Order.t()) :: {:ok, Checkout.t()} | {:error, term()}
end
```

Provider implementations live below that interface:

```text
MyApp.Payments.Stripe
MyApp.Storage.S3
MyApp.Email.Postmark
MyApp.AI.OpenAI
```

Business code SHOULD NOT pass provider SDK structs deep into the domain.

Normalize provider-specific errors at the adapter boundary.

This keeps tests small and providers replaceable.

---

## 17. Prefer mature libraries to infrastructure invention

Before implementing a protocol, client, queue, parser, cryptographic operation, or storage abstraction from scratch, check:

1. Elixir/OTP standard library;
2. Phoenix/Ash ecosystem;
3. mature Hex package;
4. provider-supported HTTP API through `Req`;
5. only then custom implementation.

Security-sensitive primitives such as cryptography, password hashing, OAuth, payment handling, certificate handling, and parsers for hostile input MUST NOT be hand-rolled without an exceptional documented reason.

---

## 18. Keep macros rare

Macros are compile-time APIs and increase cognitive load.

Use a macro only when normal functions cannot express the desired semantics cleanly and the abstraction has enough repetition/value to justify a new mini-language.

A macro MUST have:

- documentation;
- tests for expansion-visible behavior;
- a clear reason ordinary functions are insufficient.

Do not create macros merely to remove boilerplate in one or two modules.

---

## 19. Configuration belongs at the boundary

Runtime secrets and deployment-specific values MUST come from runtime configuration / a secret manager.

Do not embed credentials in source or compile them into releases unnecessarily.

Configuration access SHOULD be centralized near the component that owns it rather than repeatedly calling `Application.fetch_env!` throughout business logic.

Fail early during boot for mandatory configuration.

---

## 20. Logs are structured operational data

Use Logger metadata for context such as:

```text
request_id
tenant_id
actor_id
job_id
deployment_id
provider
```

Never log passwords, access tokens, API secrets, OAuth refresh tokens, card data, or unfiltered authorization headers.

Use Telemetry/OpenTelemetry for measurements instead of parsing log strings later.

Avoid unbounded/high-cardinality metric labels.

---

## 21. Tests exercise public behavior

Tests SHOULD use the same public/domain API production callers use.

Prefer:

```elixir
assert {:ok, order} = Commerce.place_order(...)
```

over constructing internal implementation objects that production code never sees.

Testing rules:

- use `async: true` when the test has no shared/global-state conflict;
- avoid `Process.sleep/1` synchronization;
- use monitors, messages, eventually helpers, or explicit synchronization;
- generate unique identity values in parallel tests;
- keep clocks/randomness injectable when deterministic behavior matters;
- use Mox or equivalent boundary mocks, not mocks of internal implementation details;
- use doctests for stable, useful examples, not as a replacement for behavioral tests.

---

## 22. Test behavior, not implementation choreography

A refactor that preserves externally observable behavior SHOULD NOT require rewriting most tests.

Bad test coupling includes asserting:

- exact private call order;
- private helper invocation;
- incidental internal struct shape;
- exact SQL unless SQL itself is the contract.

Strong tests assert:

- returned domain result;
- persisted state;
- emitted event/notification when contractual;
- authorization boundary;
- provider call at an adapter boundary.

---

## 23. Database correctness beats process-local assumptions

When correctness must survive multiple BEAM nodes, use database constraints/transactions or a distributed primitive designed for the requirement.

A lock in one process is not a cluster-wide data constraint.

Financial, inventory, booking, idempotency, and uniqueness invariants SHOULD have database-level enforcement whenever possible.

---

## 24. Comments explain why

Do not narrate obvious code.

Avoid:

```elixir
# Increment count
count = count + 1
```

Good comments explain constraints that are not inferable from the code:

```elixir
# Stripe may deliver the same event more than once; the unique provider_event_id
# constraint makes this write idempotent across nodes.
```

If a comment is needed to explain *what* a dense expression does, first consider rewriting the expression.

---

## 25. TODOs need ownership

Do not leave indefinite `TODO`/`FIXME` comments without enough information to act on them.

Preferred:

```elixir
# TODO(#482): remove this compatibility branch after all tenants migrate to v3.
```

For important technical debt, create an issue and reference it.

---

## 26. Dependencies are architecture

Every dependency adds maintenance and supply-chain cost.

Before adding one, review:

- license;
- maintenance activity;
- release history;
- security history;
- transitive dependencies;
- whether OTP/stdlib already solves the problem;
- whether it will become a core architectural dependency.

Prefer dependencies that are narrow, well-documented, and replaceable.

Do not use Git branch dependencies in production without an explicit reason.

---

## 27. Upgrade continuously

Elixir, Phoenix, Ash, and OTP evolve actively. Small regular upgrades are preferable to multi-year jumps.

Dependency upgrades SHOULD:

1. read release/changelog notes;
2. update one coherent dependency group at a time;
3. run format/compile/static checks/tests;
4. run migrations against staging data where relevant;
5. exercise production-critical workflows before deployment.

Generated migrations MUST be reviewed like handwritten code.

---

## 28. Escape hatches are explicit

Sometimes a raw SQL query, custom process, custom protocol implementation, or unconventional optimization is correct.

When deviating from this standard, make the reason visible near the boundary or in an ADR.

A good exception states:

- what conventional solution was insufficient;
- the measured/functional requirement;
- the scope of the exception;
- how it is tested.

Do not turn an exceptional solution into the project's default pattern accidentally.

---

## 29. Standard module shape

Ordinary modules SHOULD generally read in this order:

```text
@moduledoc
use/import/require/alias
module attributes
typespecs
public API
callbacks / behaviour implementation
private helpers
```

Do not obsess over this when framework DSLs prescribe another canonical layout. Ash resource/domain layout is defined separately and enforced with `Spark.Formatter`.

---

## 30. Pull request checklist

Before requesting review for Elixir code:

- [ ] `mix format --check-formatted` passes.
- [ ] `mix compile --warnings-as-errors` passes.
- [ ] `mix credo --strict` passes or deviations are justified.
- [ ] relevant tests pass.
- [ ] new public behavior has tests.
- [ ] expected failures use explicit return contracts.
- [ ] no new uncontrolled atom creation.
- [ ] no unsupervised long-running process was introduced.
- [ ] no durable truth exists only in process memory.
- [ ] external I/O sits behind an appropriate boundary.
- [ ] secrets/PII are not logged.
- [ ] concurrency is bounded.
- [ ] database invariants are enforced at the database when applicable.
- [ ] new dependency was reviewed for maintenance/license/security.
- [ ] documentation was updated when the public/domain contract changed.

---

# Sources and rationale

This standard intentionally follows the direction of the official/current ecosystem rather than inventing a separate house language:

- Elixir anti-pattern documentation: https://hexdocs.pm/elixir/main/what-anti-patterns.html
- Elixir process anti-patterns: https://hexdocs.pm/elixir/main/process-anti-patterns.html
- Elixir code anti-patterns: https://hexdocs.pm/elixir/main/code-anti-patterns.html
- Elixir library guidelines: https://hexdocs.pm/elixir/main/library-guidelines.html
- Elixir documentation guide: https://hexdocs.pm/elixir/main/writing-documentation.html
- Elixir ExUnit: https://hexdocs.pm/ex_unit/ExUnit.Case.html
- Credo: https://hexdocs.pm/credo/
- Phoenix: https://hexdocs.pm/phoenix/
- Ash UsageRules Elixir guidance: https://github.com/ash-project/usage_rules/blob/main/usage-rules/elixir.md

When this document disagrees with the formatter or a current framework requirement, the framework/tool requirement wins and this document should be updated.
