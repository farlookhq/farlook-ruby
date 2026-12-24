# Farlook::CreateMonitorRequestAlerts

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **email** | **String** | Verified workspace member address. | [optional] |
| **slack** | **String** | Slack incoming webhook URL. | [optional] |
| **webhook** | [**CreateMonitorRequestAlertsWebhook**](CreateMonitorRequestAlertsWebhook.md) |  | [optional] |

## Example

```ruby
require 'farlook-sdk'

instance = Farlook::CreateMonitorRequestAlerts.new(
  email: null,
  slack: null,
  webhook: null
)
```
