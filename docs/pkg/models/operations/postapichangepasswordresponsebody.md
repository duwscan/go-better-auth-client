# PostAPIChangePasswordResponseBody

Password successfully changed


## Fields

| Field                                                                                               | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `Token`                                                                                             | **string*                                                                                           | :heavy_minus_sign:                                                                                  | New session token if other sessions were revoked                                                    |
| `User`                                                                                              | [operations.PostAPIChangePasswordUser](../../../pkg/models/operations/postapichangepassworduser.md) | :heavy_check_mark:                                                                                  | N/A                                                                                                 |