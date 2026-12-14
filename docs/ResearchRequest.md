# Farlook::ResearchRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **query** | **String** | Nonempty search query. |  |
| **mode** | **String** |  | [optional][default to &#39;mini&#39;] |
| **formats** | **Array&lt;String&gt;** | Representations returned under content. HTML is sanitized main-content HTML, not the original page. | [optional] |

## Example

```ruby
require 'farlook-sdk'

instance = Farlook::ResearchRequest.new(
  query: null,
  mode: null,
  formats: null
)
```

