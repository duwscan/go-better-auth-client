# PostAPIChangePasswordRequestBody


## Fields

| Field                            | Type                             | Required                         | Description                      |
| -------------------------------- | -------------------------------- | -------------------------------- | -------------------------------- |
| `NewPassword`                    | *string*                         | :heavy_check_mark:               | The new password to set          |
| `CurrentPassword`                | *string*                         | :heavy_check_mark:               | The current password is required |
| `RevokeOtherSessions`            | **bool*                          | :heavy_minus_sign:               | Must be a boolean value          |