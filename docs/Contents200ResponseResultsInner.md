# Farlook::Contents200ResponseResultsInner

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
| **id** | **String** |  |  |
| **text** | **String** |  | [optional] |
| **captured_at** | **String** |  |  |

## Example

```ruby
require 'farlook-sdk'

instance = Farlook::Contents200ResponseResultsInner.new(
  url: null,
  title: null,
  author: null,
  published_date: null,
  summary: null,
  summary_source: null,
  highlights: null,
  highlights_source: null,
  sample: null,
  id: null,
  text: null,
  captured_at: null
)
```
