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
  json: null
)
```

