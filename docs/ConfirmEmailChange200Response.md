# Mudbase::ConfirmEmailChange200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **message** | **String** |  | [optional] |
| **token** | **String** | Fresh short-lived JWT. Replace your stored token with this. | [optional] |
| **refresh_token** | **String** | Fresh refresh token. Replace your stored refresh token with this. | [optional] |
| **expires_in** | **Integer** | Seconds until the new token expires. | [optional] |

## Example

```ruby
require 'mudbase'

instance = Mudbase::ConfirmEmailChange200Response.new(
  message: Email address updated successfully. Other sessions have been signed out.,
  token: null,
  refresh_token: null,
  expires_in: 1800
)
```

