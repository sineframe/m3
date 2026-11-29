---
title: "Matchers"
description: "expect(subject) creates an Expectation whose methods raise AssertionError when captured evidence does not satisfy the predicate. check(subject) records failures through a CheckGroup, allowing several related checks to be reported together when the plugin has a recording binding."
---

# Matchers

`expect(subject)` creates an `Expectation` whose methods raise
`AssertionError` when captured evidence does not satisfy the predicate.
`check(subject)` records failures through a `CheckGroup`, allowing several
related checks to be reported together when the plugin has a recording
binding.

Use matchers for execution and trace evidence: tool names, qualified tool
choices, arguments, results, status, counts, messages, and terminal outcomes.
Pass a `TurnResult` when a check should apply to one turn rather than the whole
session.

```python
expect(result).to_have_tool_call("shipping_quote", arguments={"weight_kg": 2, "zone": "local"},
    status="success",
)
```

Tool-call matchers accept `min_count` and `max_count`, and
`expect(...).to_not_have_tool_call(...)` checks that a call did not occur.
Matchers use wire-observed calls by default. After a failed positive matcher,
later matchers do not run; use grouped `check()` to record both.

To check that one call happens before another, use `to_have_tool_calls_in_order`.
Other calls may sit between the steps. A step is a tool name, or a mapping with
`tool` and optionally `server`, `arguments`, `arguments_partial`, `status` and
`predicate`:

```python
expect(result).to_have_tool_calls_in_order(
    [
        {"tool": "get_order", "arguments": {"order_id": 42}},
        {"tool": "refund_order", "arguments": {"order_id": 42}, "arguments_partial": True},
    ],
    server="orders",
)
```

Each step matches the earliest call after the previous step's match, so this
passes when a lookup precedes some refund. To also rule out a refund before the
lookup, add a count: `to_have_tool_call("refund_order", count=1)`.

Unavailable evidence fails a predicate that requires it; it is not treated as
an empty value. Matcher failures are ordinary assertion failures even when the
plugin also records them as evaluation evidence.
