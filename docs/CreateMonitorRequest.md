# Farlook::CreateMonitorRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **url** | **String** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |  |
| **interval_seconds** | **Integer** |  | [optional][default to 3600] |
| **max_pages** | **Integer** | Include the starting URL. Set above 1 to discover same-origin links. | [optional][default to 1] |
| **alerts** | [**CreateMonitorRequestAlerts**](CreateMonitorRequestAlerts.md) |  | [optional] |

## Example

```ruby
require 'farlook-sdk'

instance = Farlook::CreateMonitorRequest.new(
  url: null,
  interval_seconds: null,
  max_pages: null,
  alerts: null
)
```
