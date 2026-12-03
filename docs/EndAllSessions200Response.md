# Mudbase::EndAllSessions200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **message** | **String** |  | [optional] |
| **token** | **String** | Fresh short-lived JWT for the calling session. | [optional] |
| **refresh_token** | **String** | Fresh refresh token for the calling session. | [optional] |
| **expires_in** | **Integer** |  | [optional] |

## Example

```ruby
require 'mudbase'

instance = Mudbase::EndAllSessions200Response.new(
  message: All other sessions have been signed out.,
  token: null,
  refresh_token: null,
  expires_in: 1800
)
```

