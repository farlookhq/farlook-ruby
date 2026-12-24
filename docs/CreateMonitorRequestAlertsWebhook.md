# Farlook::CreateMonitorRequestAlertsWebhook

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **url** | **String** | Public HTTPS endpoint. |  |
| **secret** | **String** | Random signing secret, 32-128 bytes. |  |

## Example

```ruby
require 'farlook-sdk'

instance = Farlook::CreateMonitorRequestAlertsWebhook.new(
  url: null,
  secret: null
)
```
