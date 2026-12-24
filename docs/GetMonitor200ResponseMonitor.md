# Farlook::GetMonitor200ResponseMonitor

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **url** | **String** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |  |
| **interval_seconds** | **Integer** |  | [default to 3600] |
| **max_pages** | **Integer** | Include the starting URL. Set above 1 to discover same-origin links. | [default to 1] |
| **channels** | **Array&lt;String&gt;** |  |  |
| **status** | **String** |  |  |
| **checked_at** | **String** |  |  |
| **next_check_at** | **String** |  |  |
| **failures** | **Integer** |  |  |
| **last_change** | **Object** |  |  |
| **pages** | [**Array&lt;GetMonitor200ResponseMonitorPagesInner&gt;**](GetMonitor200ResponseMonitorPagesInner.md) | Included for site monitors. | [optional] |

## Example

```ruby
require 'farlook-sdk'

instance = Farlook::GetMonitor200ResponseMonitor.new(
  id: null,
  url: null,
  interval_seconds: null,
  max_pages: null,
  channels: null,
  status: null,
  checked_at: null,
  next_check_at: null,
  failures: null,
  last_change: null,
  pages: null
)
```
