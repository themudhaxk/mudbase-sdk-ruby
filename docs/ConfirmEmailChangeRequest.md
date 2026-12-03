# Mudbase::ConfirmEmailChangeRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **code** | **String** | The 6-digit numeric confirmation code sent to the new address. |  |

## Example

```ruby
require 'mudbase'

instance = Mudbase::ConfirmEmailChangeRequest.new(
  code: 481923
)
```

