# Mudbase::RequestEmailChangeRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **current_password** | **String** | The user&#39;s current password. |  |
| **new_email** | **String** | The new email address to change to. |  |

## Example

```ruby
require 'mudbase'

instance = Mudbase::RequestEmailChangeRequest.new(
  current_password: MyCurrentP@ss1,
  new_email: new-address@example.com
)
```

