# Farlook::RewindRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **url** | **String** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |  |
| **compare_as_of** | **String** | Latest archived version by YYYY-MM-DD at 00:00 UTC, or an exact UTC cutoff like 2025-01-01T12:00:00.000Z. No live fetch. | [optional] |
| **formats** | **Array&lt;String&gt;** |  | [optional] |
| **snapshot_as_of** | **String** | Latest archived version by YYYY-MM-DD at 00:00 UTC, or an exact UTC cutoff like 2025-01-01T12:00:00.000Z. No live fetch. | [optional] |
| **summary** | **Hash&lt;String, Object&gt;** | Request a summary with true or an object. Optional bounded JSON Schema for structured results. | [optional] |
| **highlights** | **Hash&lt;String, Object&gt;** | Request excerpts with true or an object. Set semantic to use AI. | [optional] |

## Example

```ruby
require 'farlook-sdk'

instance = Farlook::RewindRequest.new(
  url: null,
  compare_as_of: null,
  formats: null,
  snapshot_as_of: null,
  summary: null,
  highlights: null
)
```
