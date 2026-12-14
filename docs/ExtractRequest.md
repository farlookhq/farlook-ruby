# Farlook::ExtractRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **url** | **String** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |  |
| **formats** | **Array&lt;String&gt;** | Representations returned under content. HTML is sanitized main-content HTML, not the original page. | [optional] |
| **include_raw_html** | **Boolean** | Also return the fetched, untrusted original HTML under raw_html. Never render it directly. | [optional][default to false] |
| **schema** | **Object** | Optional bounded JSON Schema (object, arrays and primitive types; no external references). | [optional] |

## Example

```ruby
require 'farlook-sdk'

instance = Farlook::ExtractRequest.new(
  url: null,
  formats: null,
  include_raw_html: null,
  schema: null
)
```

