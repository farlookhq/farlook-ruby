# Farlook::Extract200ResponseDataInner

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **url** | **String** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |  |
| **title** | **String** |  |  |
| **description** | **String** |  |  |
| **links** | [**Extract200ResponseDataInnerLinks**](Extract200ResponseDataInnerLinks.md) |  |  |
| **content** | [**Search200ResponseContent**](Search200ResponseContent.md) |  |  |
| **raw_html** | **String** |  | [optional] |
| **json** | **Object** |  | [optional] |
| **captured_at** | **String** |  | [optional] |
| **author** | **String** |  | [optional] |
| **published_date** | **String** |  | [optional] |
| **summary** | **Object** | Plain text, a validated structured object or null when structured output is unavailable. | [optional] |
| **summary_source** | **String** |  | [optional] |
| **highlights** | **Array&lt;String&gt;** |  | [optional] |
| **highlights_source** | **String** |  | [optional] |
| **sample** | **Boolean** |  | [optional] |

## Example

```ruby
require 'farlook-sdk'

instance = Farlook::Extract200ResponseDataInner.new(
  url: null,
  title: null,
  description: null,
  links: null,
  content: null,
  raw_html: null,
  json: null,
  captured_at: null,
  author: null,
  published_date: null,
  summary: null,
  summary_source: null,
  highlights: null,
  highlights_source: null,
  sample: null
)
```

