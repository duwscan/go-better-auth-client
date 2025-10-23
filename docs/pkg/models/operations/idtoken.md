# IDToken


## Fields

| Field                            | Type                             | Required                         | Description                      |
| -------------------------------- | -------------------------------- | -------------------------------- | -------------------------------- |
| `Token`                          | *string*                         | :heavy_check_mark:               | ID token from the provider       |
| `Nonce`                          | **string*                        | :heavy_minus_sign:               | Nonce used to generate the token |
| `AccessToken`                    | **string*                        | :heavy_minus_sign:               | Access token from the provider   |
| `RefreshToken`                   | **string*                        | :heavy_minus_sign:               | Refresh token from the provider  |
| `ExpiresAt`                      | **float64*                       | :heavy_minus_sign:               | Expiry date of the token         |