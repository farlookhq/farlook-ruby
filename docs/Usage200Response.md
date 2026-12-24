# Farlook::Usage200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **credits** | **Integer** |  |  |
| **currency** | **String** |  |  |
| **usd_balance_cents** | **Integer** |  |  |
| **plan** | **String** |  |  |
| **key_expires_at** | **Time** |  |  |
| **key_credit_limit** | **Integer** | Lifetime credit limit, or null for unlimited keys. |  |
| **key_credits_used** | **Integer** | Includes pending reservations. Null for unlimited keys. |  |

## Example

```ruby
require 'farlook-sdk'

instance = Farlook::Usage200Response.new(
  credits: null,
  currency: null,
  usd_balance_cents: null,
  plan: null,
  key_expires_at: null,
  key_credit_limit: null,
  key_credits_used: null
)
```

