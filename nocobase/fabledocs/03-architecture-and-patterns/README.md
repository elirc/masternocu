# 03 — Architecture & Patterns

Where the layers are and what each may own ([01](01-boundaries-and-layers.md)), the data model and how to change it safely ([02](02-data-model-and-persistence.md)), the validation/authn/authz map ([03](03-validation-auth-and-permissions.md)), side effects and reliability ([04](04-side-effects-async-and-reliability.md)), an 18-card pattern catalog ([05](05-pattern-catalog.md)), and a critique that doubles as system-design interview prep ([06](06-architecture-critique.md)).

The transferable skill: architecture is *deciding who is allowed to know what*. Every file here keeps asking: which layer owns this decision, what invariant crosses the boundary, and who pays when it leaks.
