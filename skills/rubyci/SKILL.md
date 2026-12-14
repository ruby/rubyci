---
name: rubyci
description: Use the RubyCI MCP server to investigate ruby/ruby chkbuild failures, compare affected configurations and narrow down when a regression first appeared.
---

# Investigate RubyCI failures

## Identify the failure

For a status check, call `current_status` with `failures_only` set to true. It shows the latest build per server, branch and build option in the past 14 days. Use `list_servers` to resolve server names and `report_history` to check intervening builds on the same branch, server and option.

For a known test or error, pass a distinctive substring as `q` to `search_failures`. Use `order` set to `asc` for the earliest indexed match. Pass a report's `id` as `report_id` to `get_log_excerpt` and use `grep` for context. A test-all failure is headed `1) Failure:`, `1) Error:` or `1) Timeout:`, and `summary` counts a timeout as an error, so grep for all three. Check `log_url` if the excerpt is missing or truncated. Only failed builds on RubyCI S3 servers have indexed excerpts, which expire after about a year.

## Check scope and origin

Pass the same substring as `query` to `failing_servers`. Compare `matching_line` under `last_seen` across configurations. The default window is 14 days. Narrow the UTC date range with `from` and `to` if `truncated` is true.

Call `find_failure_origin` with `branch` and `query` to locate the earliest matching failure per configuration. Here `last_good` means the preceding build lacked that match and may have failed for another reason. Omit `query` to trace the current streak of failures regardless of cause.

Check `note` before attributing a regression. The scan covers at most 300 recent reports per configuration within `lookback_days` (default 90). If both builds ran the same commit, check for intermittent or environment-specific failures. Cite the configuration, build logs and `compare_url` when available. Inspect the commits in that range before naming a cause.
