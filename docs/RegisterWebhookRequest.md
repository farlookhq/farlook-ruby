# Farlook::RegisterWebhookRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **url** | **String** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |  |
| **secret** | **String** |  |  |

## Example

```ruby
require 'farlook-sdk'

instance = Farlook::RegisterWebhookRequest.new(
  url: null,
  secret: null
)
```

