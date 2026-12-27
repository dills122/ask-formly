# Asking a Formly question

[Back to the project overview](../README.md)

## Why this exists

A useful Formly answer often depends on details that a short search result leaves out. Does hiding a field clear its value? Is a setting a field option, a registered name, or an expression? Does a proposed recipe actually have supporting evidence for the version in use?

ask-formly keeps those distinctions visible. Its knowledge records include claims, conditions, limits, exact source quotations, and evidence links. The agent receives selected facts and provenance, then explains what they support—and where the knowledge base has a gap.

This service answers questions **about the Formly library**. Your coding agent still owns understanding and editing your application. ask-formly does not know your custom `SSNField` or `CitySelector` implementation, and it does not scan your repository.

## What a request looks like

Ask your connected agent:

> In Formly, how can I hide a field without losing its model value? Explain what `resetOnHide: false` changes, including what happens to the form control.

The agent calls the lookup tool:

```text
lookup_formly(request: string, plan, project_id?, worktree_id?, formly_version?, ui_adapter?)
```

Optional [project/worktree settings](project-settings.md) remember the requested version and UI adapter. Unsupported versions return a coverage error recommending web lookup.

In model-free mode, the calling agent supplies focused questions and their conditions as the plan. The MCP validates that structure, retrieves facts, and exposes discovery/fetch tools when more evidence is needed. The agent selects relevant evidence and writes the final explanation. Model-backed mode accepts the original request without a caller-supplied plan and handles planning internally. Neither mode should turn missing evidence into an invented answer. See [both modes and their contracts](../poc/contextual-kb/mcp_runtime/README.md).

Other library questions to explore include:

- How do I define and register a custom Formly field type?
- How do expressions control field properties and visibility?
- How do default values interact with the model?
- How do wrappers relate to custom field types?

These are examples of the intended question domain, not a promise that the current sample contains every step of every recipe.
