# Farlook::BatchExtractRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **urls** | **Array&lt;String&gt;** |  |  |
| **formats** | **Array&lt;String&gt;** | Representations returned under content. HTML is sanitized main-content HTML, not the original page. | [optional] |
| **include_raw_html** | **Boolean** | Also return the fetched, untrusted original HTML under raw_html. Never render it directly. | [optional][default to false] |

## Example

```ruby
require 'farlook-sdk'

instance = Farlook::BatchExtractRequest.new(
  urls: null,
  formats: null,
  include_raw_html: null
)
```

