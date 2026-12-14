# Farlook::SearchRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **query** | **String** | Nonempty search query. |  |
| **search_depth** | **String** |  | [optional][default to &#39;basic&#39;] |
| **max_results** | **Integer** | Maximum number of results. | [optional][default to 10] |
| **formats** | **Array&lt;String&gt;** | Representations returned under content. HTML is sanitized main-content HTML, not the original page. | [optional] |

## Example

```ruby
require 'farlook-sdk'

instance = Farlook::SearchRequest.new(
  query: null,
  search_depth: null,
  max_results: null,
  formats: null
)
```

