# Farlook::ContentsRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **ids** | **Array&lt;String&gt;** |  |  |
| **text** | **Boolean** |  | [optional][default to true] |
| **snapshot_as_of** | **String** | Latest archived version by YYYY-MM-DD at 00:00 UTC, or an exact UTC cutoff like 2025-01-01T12:00:00.000Z. No live fetch. |  |
| **summary** | **Hash&lt;String, Object&gt;** | Request a summary with true or an object. Optional bounded JSON Schema for structured results. | [optional] |
| **highlights** | **Hash&lt;String, Object&gt;** | Request excerpts with true or an object. Set semantic to use AI. | [optional] |

## Example

```ruby
require 'farlook-sdk'

instance = Farlook::ContentsRequest.new(
  ids: null,
  text: null,
  snapshot_as_of: null,
  summary: null,
  highlights: null
)
```
