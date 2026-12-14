# Farlook::Extract200ResponseDataInnerLinksInternalInner

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **href** | **String** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |  |
| **text** | **String** | Anchor text, falling back to aria-label then image alt text; at most 1,000 characters. Empty if no label is available. For duplicate URLs the first nonempty label is used. | [optional] |

## Example

```ruby
require 'farlook-sdk'

instance = Farlook::Extract200ResponseDataInnerLinksInternalInner.new(
  href: null,
  text: null
)
```

