# PostAPIChangePasswordUser


## Fields

| Field                                     | Type                                      | Required                                  | Description                               |
| ----------------------------------------- | ----------------------------------------- | ----------------------------------------- | ----------------------------------------- |
| `ID`                                      | *string*                                  | :heavy_check_mark:                        | The unique identifier of the user         |
| `Email`                                   | *string*                                  | :heavy_check_mark:                        | The email address of the user             |
| `Name`                                    | *string*                                  | :heavy_check_mark:                        | The name of the user                      |
| `Image`                                   | **string*                                 | :heavy_minus_sign:                        | The profile image URL of the user         |
| `EmailVerified`                           | *bool*                                    | :heavy_check_mark:                        | Whether the email has been verified       |
| `CreatedAt`                               | [time.Time](https://pkg.go.dev/time#Time) | :heavy_check_mark:                        | When the user was created                 |
| `UpdatedAt`                               | [time.Time](https://pkg.go.dev/time#Time) | :heavy_check_mark:                        | When the user was last updated            |