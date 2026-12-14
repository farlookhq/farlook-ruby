# Farlook::CrawlRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **url** | **String** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |  |
| **max_pages** | **Integer** |  | [optional][default to 10] |
| **formats** | **Array&lt;String&gt;** | Representations returned under content. HTML is sanitized main-content HTML, not the original page. | [optional] |
| **include_raw_html** | **Boolean** | Also return the fetched, untrusted original HTML under raw_html. Never render it directly. | [optional][default to false] |

## Example

```ruby
require 'farlook-sdk'

instance = Farlook::CrawlRequest.new(
  url: null,
  max_pages: null,
  formats: null,
  include_raw_html: null
)
```

