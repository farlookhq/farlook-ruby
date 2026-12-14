# Farlook::MapRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **url** | **String** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |  |
| **formats** | **Array&lt;String&gt;** | Representations returned under content. HTML is sanitized main-content HTML, not the original page. | [optional] |

## Example

```ruby
require 'farlook-sdk'

instance = Farlook::MapRequest.new(
  url: null,
  formats: null
)
```

