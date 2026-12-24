# Farlook::ExtractRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **url** | **String** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |  |
| **formats** | **Array&lt;String&gt;** | Representations returned under content. HTML is sanitized main-content HTML, not the original page. | [optional] |
| **include_raw_html** | **Boolean** | Also return the fetched, untrusted original HTML under raw_html. Never render it directly. | [optional][default to false] |
| **schema** | **Object** | Optional bounded JSON Schema (object, arrays and primitive types; no external references). | [optional] |
| **snapshot_as_of** | **String** | Latest archived version by YYYY-MM-DD at 00:00 UTC, or an exact UTC cutoff like 2025-01-01T12:00:00.000Z. No live fetch. | [optional] |
| **summary** | **Hash&lt;String, Object&gt;** | Request a summary with true or an object. Optional bounded JSON Schema for structured results. | [optional] |
| **highlights** | **Hash&lt;String, Object&gt;** | Request excerpts with true or an object. Set semantic to use AI. | [optional] |

## Example

```ruby
require 'farlook-sdk'

instance = Farlook::ExtractRequest.new(
  url: null,
  formats: null,
  include_raw_html: null,
  schema: null,
  snapshot_as_of: null,
  summary: null,
  highlights: null
)
```

