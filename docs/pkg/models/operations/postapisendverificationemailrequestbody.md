# PostAPISendVerificationEmailRequestBody


## Fields

| Field                                          | Type                                           | Required                                       | Description                                    | Example                                        |
| ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- |
| `Email`                                        | *string*                                       | :heavy_check_mark:                             | The email to send the verification email to    | user@example.com                               |
| `CallbackURL`                                  | **string*                                      | :heavy_minus_sign:                             | The URL to use for email verification callback | https://example.com/callback                   |