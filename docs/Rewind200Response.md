# Farlook::Rewind200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **url** | **String** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |  |
| **title** | **String** |  | [optional] |
| **author** | **String** |  | [optional] |
| **published_date** | **String** |  | [optional] |
| **summary** | **Object** | Plain text, a validated structured object or null when structured output is unavailable. | [optional] |
| **summary_source** | **String** |  | [optional] |
| **highlights** | **Array&lt;String&gt;** |  | [optional] |
| **highlights_source** | **String** |  | [optional] |
| **sample** | **Boolean** |  | [optional] |
| **request_id** | **String** |  |  |
| **usage** | [**Search200ResponseUsage**](Search200ResponseUsage.md) |  |  |
| **markdown** | **String** |  | [optional] |
| **html** | **String** |  | [optional] |
| **captured_at** | **String** |  | [optional] |
| **diff** | **String** |  | [optional] |
| **from** | **String** |  | [optional] |
| **to** | **String** |  | [optional] |
| **timeline** | **Array&lt;String&gt;** |  | [optional] |

## Example

```ruby
require 'farlook-sdk'

instance = Farlook::Rewind200Response.new(
  url: null,
  title: null,
  author: null,
  published_date: null,
  summary: null,
  summary_source: null,
  highlights: null,
  highlights_source: null,
  sample: null,
  request_id: null,
  usage: null,
  markdown: null,
  html: null,
  captured_at: null,
  diff: null,
  from: null,
  to: null,
  timeline: null
)
```
