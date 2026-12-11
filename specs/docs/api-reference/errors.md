---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://www.unkey.com/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://www.unkey.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

> ## Agent Instructions
> Unkey is two separate products. Compute builds, deploys, and runs apps behind a gateway. API Management issues API keys, enforces rate limits, manages identities and permissions, and reports usage. Say which product a page belongs to; a reader can use either without the other.
> Every Unkey API endpoint is an HTTP POST to https://api.unkey.com/v2/{service}.{procedure} with a root key in the Authorization: Bearer header. Root keys are workspace scoped.
> Error codes have the form err:{system}:{category}:{specific} and each has a page at /errors/{system}/{category}/{specific}.
> The word environment means production or preview in Compute. Rate limiting has four meanings on this site; the glossary lists them.

# API error envelope

> Read the error object a failed request returns and find the page for its code.

When a request fails, the response has an `error` object instead of `data`. Every Unkey error has the same shape (Problem Details for HTTP APIs, RFC 7807), so one handler covers them all. The `type` field links to the page for that error.

```json theme={"system"}
{
  "meta": { "requestId": "req_2c9a0jf23l4k567" },
  "error": {
    "title": "Insufficient Permissions",
    "detail": "Missing one of these permissions: unkey:v1:{ws}:projects/{proj}/keyspaces/{ks}#delete. Add the missing permission to this root key, or use a root key that has it.",
    "status": 403,
    "type": "https://unkey.com/docs/errors/unkey/authorization/insufficient_permissions"
  }
}
```

## Fields

**title** `string` *required*

A short summary, for example `Not Found` or `Insufficient Permissions`. It doesn't change for a given problem, but match on `type` in code.

**detail** `string` *required*

A plain explanation of what went wrong, written to help a developer fix it. It can name the field, resource, or permission involved. In a 403, resource IDs appear as their prefix in braces, such as `{ks}`, so substitute the ID from your own request. Don't parse it, because the wording can change.

**status** `integer` *required*

The HTTP status code, repeated in the body.

**type** `string` *required*

A URL that identifies the error and links to its page. The last three path segments are the error code, `err:{system}:{category}:{specific}`. Match on this field to handle a specific error. Error pages on this site shorten it to the path, but the API always sends the full URL.

**errors** `array`

Sent with 400, 408, 413, and 499 responses. When the request fails validation, it has one entry per problem, so you can fix them all at once. Otherwise it's an empty array.

**properties**

**location** `string` *required*

A JSON path to the part of the request with the problem, such as `body.permissions[0].name` or `body.limit`.

**message** `string` *required*

Which validation rule failed.

**fix** `string`

A suggestion for satisfying the rule. Not every validation error carries one.

## Status codes

What each status means on this API, and the codes you'll see most often with it:

| Status | Meaning | Typical codes |
| - | - | - |
| 400 | The request is malformed or fails validation. `errors` lists the problems. | `err:unkey:application:invalid_input`, `err:unkey:authentication:missing`, `err:unkey:authentication:malformed`, and, under `err:user:bad_request:`, `request_body_unreadable`, `permissions_query_syntax_error`, `invalid_analytics_query`, `invalid_analytics_table`, `invalid_analytics_function`, `invalid_analytics_query_type`, `query_range_exceeds_retention`, `per_key_breakout_too_large` |
| 401 | The bearer token does not identify a key or a portal session. | `err:unkey:authentication:key_not_found`, `err:unkey:authentication:portal_session_not_found` |
| 403 | The key is known but may not do this. | `err:unkey:authorization:insufficient_permissions`, `err:unkey:authorization:key_disabled`, `err:unkey:authorization:workspace_disabled`, `err:unkey:authorization:forbidden`, `err:unkey:limits:custom_domain_limit_exceeded`, `err:unkey:limits:portal_domain_limit_exceeded` |
| 404 | The named resource does not exist in your workspace, or you may not see it. | `err:unkey:data:*_not_found` for each resource type |
| 408 | The request took too long to read. | `err:user:bad_request:request_timeout` |
| 409 | The resource already exists, or changed while the request ran. Retry `portal_changed`. Retrying an `*_already_exists` error fails the same way. | `err:unkey:data:*_already_exists` for identities, roles, permissions, projects (Groups of apps, usually one per codebase or product.), apps, domains, portals, and ratelimit namespaces; `err:unkey:data:portal_changed` |
| 410 | The resource existed and has been removed. | `err:unkey:data:ratelimit_namespace_gone` |
| 412 | A precondition on the resource is not met. | `err:unkey:application:protected_resource`, `err:unkey:application:precondition_failed`, `err:unkey:data:analytics_not_configured`, and `err:unkey:application:deployment_*` codes when a deployment is in the wrong state |
| 413 | The body exceeds the size limit. | `err:user:bad_request:request_body_too_large` |
| 422 | The request was valid but could not be executed as asked. | Under `err:user:unprocessable_entity:`, `query_execution_timeout`, `query_memory_limit_exceeded`, `query_rows_limit_exceeded` |
| 429 | A rate limit or quota is exceeded. See [Rate limits](#rate-limits). | `err:user:too_many_requests:workspace_rate_limited`, `err:user:too_many_requests:query_quota_exceeded` |
| 499 | You closed the connection before the response was written. | `err:user:bad_request:client_closed_request` |
| 500 | Something failed on our side. Quote `meta.requestId` to support. | `err:unkey:application:unexpected_error`, `err:unkey:application:service_unavailable`, `err:unkey:application:assertion_failed` |
| 503 | A backend is temporarily unavailable. Retry with backoff. | `err:unkey:data:analytics_connection_failed`, `err:unkey:application:service_unavailable` |

An invalid key isn't an HTTP error. When you verify a key that isn't valid, `keys.verifyKey` returns HTTP 200 with `data.valid: false` and a `data.code`, because your request worked. The HTTP errors above are for problems with your request or your root key. See [Verifying keys](https://www.unkey.com/docs/api-management/keys/verifying-keys.md).

## Rate limits

A 429 with `err:user:too_many_requests:workspace_rate_limited` means your workspace is sending too many requests to the Unkey API. The limit is per minute and counts every call made with your root keys. The dashboard has its own budget, so it keeps working while your API calls are limited.

Nothing ran, so it's safe to retry. When your workspace has an API rate limit, responses carry `RateLimit-Limit`, `RateLimit-Remaining`, and `RateLimit-Reset` (seconds until the window resets). A 429 also carries `Retry-After`: wait that many seconds, then retry. If it's missing, retry with exponential backoff.

One cause is a free-tier workspace that stayed over its monthly quota, which is limited to 5 requests per minute until it upgrades. See [Limits](https://www.unkey.com/docs/platform/billing/limits.md). If it keeps happening, contact [support@unkey.com](mailto:support@unkey.com).

A 429 with `err:user:too_many_requests:query_quota_exceeded` is the analytics query quota, covered on [Analytics restrictions and quotas](https://www.unkey.com/docs/api-management/analytics/restrictions-and-quotas.md).

## Handling errors

1. Check `status`. A 429 means slow down and retry with backoff. Other 4xx responses mean fix the request. A 500 or 503 means retry with backoff.
2. Branch on `type`, not `status`, to tell causes apart. For example, a 409 with `portal_changed` succeeds on retry, but a 409 with `portal_already_exists` never will. Show `detail` to developers, never to end users.
3. For a 400, show each entry in `errors` with its `location` and `message`.
4. Always log `meta.requestId` with the error, so support can find the exact request.

Every code has its own page with a "How to fix" section, under Errors in the Platform navigation.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
