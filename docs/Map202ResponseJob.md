# Farlook::Map202ResponseJob

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **type** | **String** |  |  |
| **status** | **String** |  |  |
| **credits_reserved** | **Integer** |  |  |
| **credits_charged** | **Integer** |  |  |
| **created_at** | **Time** |  |  |
| **updated_at** | **Time** |  |  |
| **result** | **Hash&lt;String, Object&gt;** | Present after success. The result shape depends on job type. | [optional] |
| **error** | **String** | Present when the job has an error. | [optional] |

## Example

```ruby
require 'farlook-sdk'

instance = Farlook::Map202ResponseJob.new(
  id: null,
  type: null,
  status: null,
  credits_reserved: null,
  credits_charged: null,
  created_at: null,
  updated_at: null,
  result: null,
  error: null
)
```

