# Default
(*Default*)

## Overview

Default endpoints that are included with Better Auth by default. These endpoints are not part of any plugin.

### Available Operations

* [SocialSignIn](#socialsignin) - Sign in with a social provider
* [GetAPIGetSession](#getapigetsession) - Get the current session
* [PostAPISignOut](#postapisignout) - Sign out the current user
* [PostAPISignUpEmail](#postapisignupemail) - Sign up a user using email and password
* [PostAPISignInEmail](#postapisigninemail) - Sign in with email and password
* [PostAPIForgetPassword](#postapiforgetpassword) - Send a password reset email to the user
* [PostAPIResetPassword](#postapiresetpassword) - Reset the password for a user
* [GetAPIVerifyEmail](#getapiverifyemail) - Verify the email of the user
* [PostAPISendVerificationEmail](#postapisendverificationemail) - Send a verification email to the user
* [PostAPIChangeEmail](#postapichangeemail)
* [PostAPIChangePassword](#postapichangepassword) - Change the password of the user
* [PostAPIUpdateUser](#postapiupdateuser) - Update the current user
* [PostAPIDeleteUser](#postapideleteuser) - Delete the user
* [GetAPIResetPasswordToken](#getapiresetpasswordtoken) - Redirects the user to the callback URL with the token
* [PostAPIRequestPasswordReset](#postapirequestpasswordreset) - Send a password reset email to the user
* [GetAPIListSessions](#getapilistsessions) - List all active sessions for the user
* [PostAPIRevokeSession](#postapirevokesession) - Revoke a single session
* [PostAPIRevokeSessions](#postapirevokesessions) - Revoke all sessions for the user
* [PostAPIRevokeOtherSessions](#postapirevokeothersessions) - Revoke all other sessions for the user except the current one
* [PostAPILinkSocial](#postapilinksocial) - Link a social account to the user
* [GetAPIListAccounts](#getapilistaccounts) - List all accounts linked to the user
* [GetAPIDeleteUserCallback](#getapideleteusercallback) - Callback to complete user deletion with verification token
* [PostAPIUnlinkAccount](#postapiunlinkaccount) - Unlink an account
* [PostAPIRefreshToken](#postapirefreshtoken) - Refresh the access token using a refresh token
* [PostAPIGetAccessToken](#postapigetaccesstoken) - Get a valid access token, doing a refresh if needed
* [PostAPIAccountInfo](#postapiaccountinfo) - Get the account info provided by the provider
* [GetAPIOk](#getapiok) - Check if the API is working
* [GetAPIError](#getapierror) - Displays an error page

## SocialSignIn

Sign in with a social provider

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.SocialSignIn(ctx, operations.SocialSignInRequestBody{
        Provider: "<value>",
    }, operations.SocialSignInSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [operations.SocialSignInRequestBody](../../pkg/models/operations/socialsigninrequestbody.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `security`                                                                                   | [operations.SocialSignInSecurity](../../pkg/models/operations/socialsigninsecurity.md)       | :heavy_check_mark:                                                                           | The security requirements to use for the request.                                            |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.SocialSignInResponse](../../pkg/models/operations/socialsigninresponse.md), error**

### Errors

| Error Type                                           | Status Code                                          | Content Type                                         |
| ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| sdkerrors.SocialSignInResponseBody                   | 400                                                  | application/json                                     |
| sdkerrors.SocialSignInDefaultResponseBody            | 401                                                  | application/json                                     |
| sdkerrors.SocialSignInDefaultResponseResponseBody    | 403                                                  | application/json                                     |
| sdkerrors.SocialSignInDefaultResponse404ResponseBody | 404                                                  | application/json                                     |
| sdkerrors.SocialSignInDefaultResponse429ResponseBody | 429                                                  | application/json                                     |
| sdkerrors.SocialSignInDefaultResponse500ResponseBody | 500                                                  | application/json                                     |
| sdkerrors.SDKError                                   | 4XX, 5XX                                             | \*/\*                                                |

## GetAPIGetSession

Get the current session

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.GetAPIGetSession(ctx, operations.GetAPIGetSessionSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `security`                                                                                     | [operations.GetAPIGetSessionSecurity](../../pkg/models/operations/getapigetsessionsecurity.md) | :heavy_check_mark:                                                                             | The security requirements to use for the request.                                              |
| `opts`                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.GetAPIGetSessionResponse](../../pkg/models/operations/getapigetsessionresponse.md), error**

### Errors

| Error Type                                               | Status Code                                              | Content Type                                             |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| sdkerrors.GetAPIGetSessionResponseBody                   | 400                                                      | application/json                                         |
| sdkerrors.GetAPIGetSessionDefaultResponseBody            | 401                                                      | application/json                                         |
| sdkerrors.GetAPIGetSessionDefaultResponseResponseBody    | 403                                                      | application/json                                         |
| sdkerrors.GetAPIGetSessionDefaultResponse404ResponseBody | 404                                                      | application/json                                         |
| sdkerrors.GetAPIGetSessionDefaultResponse429ResponseBody | 429                                                      | application/json                                         |
| sdkerrors.GetAPIGetSessionDefaultResponse500ResponseBody | 500                                                      | application/json                                         |
| sdkerrors.SDKError                                       | 4XX, 5XX                                                 | \*/\*                                                    |

## PostAPISignOut

Sign out the current user

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.PostAPISignOut(ctx, operations.PostAPISignOutSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    }, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.PostAPISignOutRequestBody](../../pkg/models/operations/postapisignoutrequestbody.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `security`                                                                                       | [operations.PostAPISignOutSecurity](../../pkg/models/operations/postapisignoutsecurity.md)       | :heavy_check_mark:                                                                               | The security requirements to use for the request.                                                |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.PostAPISignOutResponse](../../pkg/models/operations/postapisignoutresponse.md), error**

### Errors

| Error Type                                             | Status Code                                            | Content Type                                           |
| ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ |
| sdkerrors.PostAPISignOutResponseBody                   | 400                                                    | application/json                                       |
| sdkerrors.PostAPISignOutDefaultResponseBody            | 401                                                    | application/json                                       |
| sdkerrors.PostAPISignOutDefaultResponseResponseBody    | 403                                                    | application/json                                       |
| sdkerrors.PostAPISignOutDefaultResponse404ResponseBody | 404                                                    | application/json                                       |
| sdkerrors.PostAPISignOutDefaultResponse429ResponseBody | 429                                                    | application/json                                       |
| sdkerrors.PostAPISignOutDefaultResponse500ResponseBody | 500                                                    | application/json                                       |
| sdkerrors.SDKError                                     | 4XX, 5XX                                               | \*/\*                                                  |

## PostAPISignUpEmail

Sign up a user using email and password

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.PostAPISignUpEmail(ctx, operations.PostAPISignUpEmailSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    }, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.PostAPISignUpEmailRequestBody](../../pkg/models/operations/postapisignupemailrequestbody.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `security`                                                                                               | [operations.PostAPISignUpEmailSecurity](../../pkg/models/operations/postapisignupemailsecurity.md)       | :heavy_check_mark:                                                                                       | The security requirements to use for the request.                                                        |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.PostAPISignUpEmailResponse](../../pkg/models/operations/postapisignupemailresponse.md), error**

### Errors

| Error Type                                                 | Status Code                                                | Content Type                                               |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| sdkerrors.PostAPISignUpEmailResponseBody                   | 400                                                        | application/json                                           |
| sdkerrors.PostAPISignUpEmailDefaultResponseBody            | 401                                                        | application/json                                           |
| sdkerrors.PostAPISignUpEmailDefaultResponseResponseBody    | 403                                                        | application/json                                           |
| sdkerrors.PostAPISignUpEmailDefaultResponse404ResponseBody | 404                                                        | application/json                                           |
| sdkerrors.PostAPISignUpEmailDefaultResponse422ResponseBody | 422                                                        | application/json                                           |
| sdkerrors.PostAPISignUpEmailDefaultResponse429ResponseBody | 429                                                        | application/json                                           |
| sdkerrors.PostAPISignUpEmailDefaultResponse500ResponseBody | 500                                                        | application/json                                           |
| sdkerrors.SDKError                                         | 4XX, 5XX                                                   | \*/\*                                                      |

## PostAPISignInEmail

Sign in with email and password

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.PostAPISignInEmail(ctx, operations.PostAPISignInEmailRequestBody{
        Email: "Fred68@hotmail.com",
        Password: "ILE0tV24s73NrRm",
    }, operations.PostAPISignInEmailSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.PostAPISignInEmailRequestBody](../../pkg/models/operations/postapisigninemailrequestbody.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `security`                                                                                               | [operations.PostAPISignInEmailSecurity](../../pkg/models/operations/postapisigninemailsecurity.md)       | :heavy_check_mark:                                                                                       | The security requirements to use for the request.                                                        |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.PostAPISignInEmailResponse](../../pkg/models/operations/postapisigninemailresponse.md), error**

### Errors

| Error Type                                                 | Status Code                                                | Content Type                                               |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| sdkerrors.PostAPISignInEmailResponseBody                   | 400                                                        | application/json                                           |
| sdkerrors.PostAPISignInEmailDefaultResponseBody            | 401                                                        | application/json                                           |
| sdkerrors.PostAPISignInEmailDefaultResponseResponseBody    | 403                                                        | application/json                                           |
| sdkerrors.PostAPISignInEmailDefaultResponse404ResponseBody | 404                                                        | application/json                                           |
| sdkerrors.PostAPISignInEmailDefaultResponse429ResponseBody | 429                                                        | application/json                                           |
| sdkerrors.PostAPISignInEmailDefaultResponse500ResponseBody | 500                                                        | application/json                                           |
| sdkerrors.SDKError                                         | 4XX, 5XX                                                   | \*/\*                                                      |

## PostAPIForgetPassword

Send a password reset email to the user

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.PostAPIForgetPassword(ctx, operations.PostAPIForgetPasswordRequestBody{
        Email: "Preston55@gmail.com",
    }, operations.PostAPIForgetPasswordSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                      | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                                          | :heavy_check_mark:                                                                                             | The context to use for the request.                                                                            |
| `request`                                                                                                      | [operations.PostAPIForgetPasswordRequestBody](../../pkg/models/operations/postapiforgetpasswordrequestbody.md) | :heavy_check_mark:                                                                                             | The request object to use for the request.                                                                     |
| `security`                                                                                                     | [operations.PostAPIForgetPasswordSecurity](../../pkg/models/operations/postapiforgetpasswordsecurity.md)       | :heavy_check_mark:                                                                                             | The security requirements to use for the request.                                                              |
| `opts`                                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                                   | :heavy_minus_sign:                                                                                             | The options for this request.                                                                                  |

### Response

**[*operations.PostAPIForgetPasswordResponse](../../pkg/models/operations/postapiforgetpasswordresponse.md), error**

### Errors

| Error Type                                                    | Status Code                                                   | Content Type                                                  |
| ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| sdkerrors.PostAPIForgetPasswordResponseBody                   | 400                                                           | application/json                                              |
| sdkerrors.PostAPIForgetPasswordDefaultResponseBody            | 401                                                           | application/json                                              |
| sdkerrors.PostAPIForgetPasswordDefaultResponseResponseBody    | 403                                                           | application/json                                              |
| sdkerrors.PostAPIForgetPasswordDefaultResponse404ResponseBody | 404                                                           | application/json                                              |
| sdkerrors.PostAPIForgetPasswordDefaultResponse429ResponseBody | 429                                                           | application/json                                              |
| sdkerrors.PostAPIForgetPasswordDefaultResponse500ResponseBody | 500                                                           | application/json                                              |
| sdkerrors.SDKError                                            | 4XX, 5XX                                                      | \*/\*                                                         |

## PostAPIResetPassword

Reset the password for a user

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.PostAPIResetPassword(ctx, operations.PostAPIResetPasswordRequestBody{
        NewPassword: "<value>",
    }, operations.PostAPIResetPasswordSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                    | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                                        | :heavy_check_mark:                                                                                           | The context to use for the request.                                                                          |
| `request`                                                                                                    | [operations.PostAPIResetPasswordRequestBody](../../pkg/models/operations/postapiresetpasswordrequestbody.md) | :heavy_check_mark:                                                                                           | The request object to use for the request.                                                                   |
| `security`                                                                                                   | [operations.PostAPIResetPasswordSecurity](../../pkg/models/operations/postapiresetpasswordsecurity.md)       | :heavy_check_mark:                                                                                           | The security requirements to use for the request.                                                            |
| `opts`                                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                                 | :heavy_minus_sign:                                                                                           | The options for this request.                                                                                |

### Response

**[*operations.PostAPIResetPasswordResponse](../../pkg/models/operations/postapiresetpasswordresponse.md), error**

### Errors

| Error Type                                                   | Status Code                                                  | Content Type                                                 |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| sdkerrors.PostAPIResetPasswordResponseBody                   | 400                                                          | application/json                                             |
| sdkerrors.PostAPIResetPasswordDefaultResponseBody            | 401                                                          | application/json                                             |
| sdkerrors.PostAPIResetPasswordDefaultResponseResponseBody    | 403                                                          | application/json                                             |
| sdkerrors.PostAPIResetPasswordDefaultResponse404ResponseBody | 404                                                          | application/json                                             |
| sdkerrors.PostAPIResetPasswordDefaultResponse429ResponseBody | 429                                                          | application/json                                             |
| sdkerrors.PostAPIResetPasswordDefaultResponse500ResponseBody | 500                                                          | application/json                                             |
| sdkerrors.SDKError                                           | 4XX, 5XX                                                     | \*/\*                                                        |

## GetAPIVerifyEmail

Verify the email of the user

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.GetAPIVerifyEmail(ctx, operations.GetAPIVerifyEmailSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    }, "<value>", nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `security`                                                                                       | [operations.GetAPIVerifyEmailSecurity](../../pkg/models/operations/getapiverifyemailsecurity.md) | :heavy_check_mark:                                                                               | The security requirements to use for the request.                                                |
| `token`                                                                                          | *string*                                                                                         | :heavy_check_mark:                                                                               | The token to verify the email                                                                    |
| `callbackURL`                                                                                    | **string*                                                                                        | :heavy_minus_sign:                                                                               | The URL to redirect to after email verification                                                  |
| `opts`                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                     | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.GetAPIVerifyEmailResponse](../../pkg/models/operations/getapiverifyemailresponse.md), error**

### Errors

| Error Type                                                | Status Code                                               | Content Type                                              |
| --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- |
| sdkerrors.GetAPIVerifyEmailResponseBody                   | 400                                                       | application/json                                          |
| sdkerrors.GetAPIVerifyEmailDefaultResponseBody            | 401                                                       | application/json                                          |
| sdkerrors.GetAPIVerifyEmailDefaultResponseResponseBody    | 403                                                       | application/json                                          |
| sdkerrors.GetAPIVerifyEmailDefaultResponse404ResponseBody | 404                                                       | application/json                                          |
| sdkerrors.GetAPIVerifyEmailDefaultResponse429ResponseBody | 429                                                       | application/json                                          |
| sdkerrors.GetAPIVerifyEmailDefaultResponse500ResponseBody | 500                                                       | application/json                                          |
| sdkerrors.SDKError                                        | 4XX, 5XX                                                  | \*/\*                                                     |

## PostAPISendVerificationEmail

Send a verification email to the user

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.PostAPISendVerificationEmail(ctx, operations.PostAPISendVerificationEmailSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    }, &operations.PostAPISendVerificationEmailRequestBody{
        Email: "user@example.com",
        CallbackURL: betterauthgo.String("https://example.com/callback"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                    | Type                                                                                                                         | Required                                                                                                                     | Description                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                                                        | :heavy_check_mark:                                                                                                           | The context to use for the request.                                                                                          |
| `request`                                                                                                                    | [operations.PostAPISendVerificationEmailRequestBody](../../pkg/models/operations/postapisendverificationemailrequestbody.md) | :heavy_check_mark:                                                                                                           | The request object to use for the request.                                                                                   |
| `security`                                                                                                                   | [operations.PostAPISendVerificationEmailSecurity](../../pkg/models/operations/postapisendverificationemailsecurity.md)       | :heavy_check_mark:                                                                                                           | The security requirements to use for the request.                                                                            |
| `opts`                                                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                                                 | :heavy_minus_sign:                                                                                                           | The options for this request.                                                                                                |

### Response

**[*operations.PostAPISendVerificationEmailResponse](../../pkg/models/operations/postapisendverificationemailresponse.md), error**

### Errors

| Error Type                                                           | Status Code                                                          | Content Type                                                         |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| sdkerrors.PostAPISendVerificationEmailResponseBody                   | 400                                                                  | application/json                                                     |
| sdkerrors.PostAPISendVerificationEmailDefaultResponseBody            | 401                                                                  | application/json                                                     |
| sdkerrors.PostAPISendVerificationEmailDefaultResponseResponseBody    | 403                                                                  | application/json                                                     |
| sdkerrors.PostAPISendVerificationEmailDefaultResponse404ResponseBody | 404                                                                  | application/json                                                     |
| sdkerrors.PostAPISendVerificationEmailDefaultResponse429ResponseBody | 429                                                                  | application/json                                                     |
| sdkerrors.PostAPISendVerificationEmailDefaultResponse500ResponseBody | 500                                                                  | application/json                                                     |
| sdkerrors.SDKError                                                   | 4XX, 5XX                                                             | \*/\*                                                                |

## PostAPIChangeEmail

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.PostAPIChangeEmail(ctx, operations.PostAPIChangeEmailRequestBody{
        NewEmail: "<value>",
    }, operations.PostAPIChangeEmailSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.PostAPIChangeEmailRequestBody](../../pkg/models/operations/postapichangeemailrequestbody.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `security`                                                                                               | [operations.PostAPIChangeEmailSecurity](../../pkg/models/operations/postapichangeemailsecurity.md)       | :heavy_check_mark:                                                                                       | The security requirements to use for the request.                                                        |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.PostAPIChangeEmailResponse](../../pkg/models/operations/postapichangeemailresponse.md), error**

### Errors

| Error Type                                                 | Status Code                                                | Content Type                                               |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| sdkerrors.PostAPIChangeEmailResponseBody                   | 400                                                        | application/json                                           |
| sdkerrors.PostAPIChangeEmailDefaultResponseBody            | 401                                                        | application/json                                           |
| sdkerrors.PostAPIChangeEmailDefaultResponseResponseBody    | 403                                                        | application/json                                           |
| sdkerrors.PostAPIChangeEmailDefaultResponse404ResponseBody | 404                                                        | application/json                                           |
| sdkerrors.PostAPIChangeEmailDefaultResponse422ResponseBody | 422                                                        | application/json                                           |
| sdkerrors.PostAPIChangeEmailDefaultResponse429ResponseBody | 429                                                        | application/json                                           |
| sdkerrors.PostAPIChangeEmailDefaultResponse500ResponseBody | 500                                                        | application/json                                           |
| sdkerrors.SDKError                                         | 4XX, 5XX                                                   | \*/\*                                                      |

## PostAPIChangePassword

Change the password of the user

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.PostAPIChangePassword(ctx, operations.PostAPIChangePasswordRequestBody{
        NewPassword: "<value>",
        CurrentPassword: "<value>",
    }, operations.PostAPIChangePasswordSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                      | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                                          | :heavy_check_mark:                                                                                             | The context to use for the request.                                                                            |
| `request`                                                                                                      | [operations.PostAPIChangePasswordRequestBody](../../pkg/models/operations/postapichangepasswordrequestbody.md) | :heavy_check_mark:                                                                                             | The request object to use for the request.                                                                     |
| `security`                                                                                                     | [operations.PostAPIChangePasswordSecurity](../../pkg/models/operations/postapichangepasswordsecurity.md)       | :heavy_check_mark:                                                                                             | The security requirements to use for the request.                                                              |
| `opts`                                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                                   | :heavy_minus_sign:                                                                                             | The options for this request.                                                                                  |

### Response

**[*operations.PostAPIChangePasswordResponse](../../pkg/models/operations/postapichangepasswordresponse.md), error**

### Errors

| Error Type                                                    | Status Code                                                   | Content Type                                                  |
| ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| sdkerrors.PostAPIChangePasswordResponseBody                   | 400                                                           | application/json                                              |
| sdkerrors.PostAPIChangePasswordDefaultResponseBody            | 401                                                           | application/json                                              |
| sdkerrors.PostAPIChangePasswordDefaultResponseResponseBody    | 403                                                           | application/json                                              |
| sdkerrors.PostAPIChangePasswordDefaultResponse404ResponseBody | 404                                                           | application/json                                              |
| sdkerrors.PostAPIChangePasswordDefaultResponse429ResponseBody | 429                                                           | application/json                                              |
| sdkerrors.PostAPIChangePasswordDefaultResponse500ResponseBody | 500                                                           | application/json                                              |
| sdkerrors.SDKError                                            | 4XX, 5XX                                                      | \*/\*                                                         |

## PostAPIUpdateUser

Update the current user

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.PostAPIUpdateUser(ctx, operations.PostAPIUpdateUserSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    }, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.PostAPIUpdateUserRequestBody](../../pkg/models/operations/postapiupdateuserrequestbody.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `security`                                                                                             | [operations.PostAPIUpdateUserSecurity](../../pkg/models/operations/postapiupdateusersecurity.md)       | :heavy_check_mark:                                                                                     | The security requirements to use for the request.                                                      |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.PostAPIUpdateUserResponse](../../pkg/models/operations/postapiupdateuserresponse.md), error**

### Errors

| Error Type                                                | Status Code                                               | Content Type                                              |
| --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- |
| sdkerrors.PostAPIUpdateUserResponseBody                   | 400                                                       | application/json                                          |
| sdkerrors.PostAPIUpdateUserDefaultResponseBody            | 401                                                       | application/json                                          |
| sdkerrors.PostAPIUpdateUserDefaultResponseResponseBody    | 403                                                       | application/json                                          |
| sdkerrors.PostAPIUpdateUserDefaultResponse404ResponseBody | 404                                                       | application/json                                          |
| sdkerrors.PostAPIUpdateUserDefaultResponse429ResponseBody | 429                                                       | application/json                                          |
| sdkerrors.PostAPIUpdateUserDefaultResponse500ResponseBody | 500                                                       | application/json                                          |
| sdkerrors.SDKError                                        | 4XX, 5XX                                                  | \*/\*                                                     |

## PostAPIDeleteUser

Delete the user

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.PostAPIDeleteUser(ctx, operations.PostAPIDeleteUserRequestBody{}, operations.PostAPIDeleteUserSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.PostAPIDeleteUserRequestBody](../../pkg/models/operations/postapideleteuserrequestbody.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `security`                                                                                             | [operations.PostAPIDeleteUserSecurity](../../pkg/models/operations/postapideleteusersecurity.md)       | :heavy_check_mark:                                                                                     | The security requirements to use for the request.                                                      |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.PostAPIDeleteUserResponse](../../pkg/models/operations/postapideleteuserresponse.md), error**

### Errors

| Error Type                                                | Status Code                                               | Content Type                                              |
| --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- |
| sdkerrors.PostAPIDeleteUserResponseBody                   | 400                                                       | application/json                                          |
| sdkerrors.PostAPIDeleteUserDefaultResponseBody            | 401                                                       | application/json                                          |
| sdkerrors.PostAPIDeleteUserDefaultResponseResponseBody    | 403                                                       | application/json                                          |
| sdkerrors.PostAPIDeleteUserDefaultResponse404ResponseBody | 404                                                       | application/json                                          |
| sdkerrors.PostAPIDeleteUserDefaultResponse429ResponseBody | 429                                                       | application/json                                          |
| sdkerrors.PostAPIDeleteUserDefaultResponse500ResponseBody | 500                                                       | application/json                                          |
| sdkerrors.SDKError                                        | 4XX, 5XX                                                  | \*/\*                                                     |

## GetAPIResetPasswordToken

Redirects the user to the callback URL with the token

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.GetAPIResetPasswordToken(ctx, operations.GetAPIResetPasswordTokenSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    }, "<value>", nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                      | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                                          | :heavy_check_mark:                                                                                             | The context to use for the request.                                                                            |
| `security`                                                                                                     | [operations.GetAPIResetPasswordTokenSecurity](../../pkg/models/operations/getapiresetpasswordtokensecurity.md) | :heavy_check_mark:                                                                                             | The security requirements to use for the request.                                                              |
| `token`                                                                                                        | *string*                                                                                                       | :heavy_check_mark:                                                                                             | The path parameter "token"                                                                                     |
| `callbackURL`                                                                                                  | **string*                                                                                                      | :heavy_minus_sign:                                                                                             | N/A                                                                                                            |
| `opts`                                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                                   | :heavy_minus_sign:                                                                                             | The options for this request.                                                                                  |

### Response

**[*operations.GetAPIResetPasswordTokenResponse](../../pkg/models/operations/getapiresetpasswordtokenresponse.md), error**

### Errors

| Error Type                                                       | Status Code                                                      | Content Type                                                     |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| sdkerrors.GetAPIResetPasswordTokenResponseBody                   | 400                                                              | application/json                                                 |
| sdkerrors.GetAPIResetPasswordTokenDefaultResponseBody            | 401                                                              | application/json                                                 |
| sdkerrors.GetAPIResetPasswordTokenDefaultResponseResponseBody    | 403                                                              | application/json                                                 |
| sdkerrors.GetAPIResetPasswordTokenDefaultResponse404ResponseBody | 404                                                              | application/json                                                 |
| sdkerrors.GetAPIResetPasswordTokenDefaultResponse429ResponseBody | 429                                                              | application/json                                                 |
| sdkerrors.GetAPIResetPasswordTokenDefaultResponse500ResponseBody | 500                                                              | application/json                                                 |
| sdkerrors.SDKError                                               | 4XX, 5XX                                                         | \*/\*                                                            |

## PostAPIRequestPasswordReset

Send a password reset email to the user

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.PostAPIRequestPasswordReset(ctx, operations.PostAPIRequestPasswordResetRequestBody{
        Email: "Zander_Hirthe88@gmail.com",
    }, operations.PostAPIRequestPasswordResetSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                  | Type                                                                                                                       | Required                                                                                                                   | Description                                                                                                                |
| -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                                      | :heavy_check_mark:                                                                                                         | The context to use for the request.                                                                                        |
| `request`                                                                                                                  | [operations.PostAPIRequestPasswordResetRequestBody](../../pkg/models/operations/postapirequestpasswordresetrequestbody.md) | :heavy_check_mark:                                                                                                         | The request object to use for the request.                                                                                 |
| `security`                                                                                                                 | [operations.PostAPIRequestPasswordResetSecurity](../../pkg/models/operations/postapirequestpasswordresetsecurity.md)       | :heavy_check_mark:                                                                                                         | The security requirements to use for the request.                                                                          |
| `opts`                                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                                               | :heavy_minus_sign:                                                                                                         | The options for this request.                                                                                              |

### Response

**[*operations.PostAPIRequestPasswordResetResponse](../../pkg/models/operations/postapirequestpasswordresetresponse.md), error**

### Errors

| Error Type                                                          | Status Code                                                         | Content Type                                                        |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| sdkerrors.PostAPIRequestPasswordResetResponseBody                   | 400                                                                 | application/json                                                    |
| sdkerrors.PostAPIRequestPasswordResetDefaultResponseBody            | 401                                                                 | application/json                                                    |
| sdkerrors.PostAPIRequestPasswordResetDefaultResponseResponseBody    | 403                                                                 | application/json                                                    |
| sdkerrors.PostAPIRequestPasswordResetDefaultResponse404ResponseBody | 404                                                                 | application/json                                                    |
| sdkerrors.PostAPIRequestPasswordResetDefaultResponse429ResponseBody | 429                                                                 | application/json                                                    |
| sdkerrors.PostAPIRequestPasswordResetDefaultResponse500ResponseBody | 500                                                                 | application/json                                                    |
| sdkerrors.SDKError                                                  | 4XX, 5XX                                                            | \*/\*                                                               |

## GetAPIListSessions

List all active sessions for the user

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.GetAPIListSessions(ctx, operations.GetAPIListSessionsSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Sessions != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `security`                                                                                         | [operations.GetAPIListSessionsSecurity](../../pkg/models/operations/getapilistsessionssecurity.md) | :heavy_check_mark:                                                                                 | The security requirements to use for the request.                                                  |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.GetAPIListSessionsResponse](../../pkg/models/operations/getapilistsessionsresponse.md), error**

### Errors

| Error Type                                                 | Status Code                                                | Content Type                                               |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| sdkerrors.GetAPIListSessionsResponseBody                   | 400                                                        | application/json                                           |
| sdkerrors.GetAPIListSessionsDefaultResponseBody            | 401                                                        | application/json                                           |
| sdkerrors.GetAPIListSessionsDefaultResponseResponseBody    | 403                                                        | application/json                                           |
| sdkerrors.GetAPIListSessionsDefaultResponse404ResponseBody | 404                                                        | application/json                                           |
| sdkerrors.GetAPIListSessionsDefaultResponse429ResponseBody | 429                                                        | application/json                                           |
| sdkerrors.GetAPIListSessionsDefaultResponse500ResponseBody | 500                                                        | application/json                                           |
| sdkerrors.SDKError                                         | 4XX, 5XX                                                   | \*/\*                                                      |

## PostAPIRevokeSession

Revoke a single session

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.PostAPIRevokeSession(ctx, operations.PostAPIRevokeSessionSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    }, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                    | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                                        | :heavy_check_mark:                                                                                           | The context to use for the request.                                                                          |
| `request`                                                                                                    | [operations.PostAPIRevokeSessionRequestBody](../../pkg/models/operations/postapirevokesessionrequestbody.md) | :heavy_check_mark:                                                                                           | The request object to use for the request.                                                                   |
| `security`                                                                                                   | [operations.PostAPIRevokeSessionSecurity](../../pkg/models/operations/postapirevokesessionsecurity.md)       | :heavy_check_mark:                                                                                           | The security requirements to use for the request.                                                            |
| `opts`                                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                                 | :heavy_minus_sign:                                                                                           | The options for this request.                                                                                |

### Response

**[*operations.PostAPIRevokeSessionResponse](../../pkg/models/operations/postapirevokesessionresponse.md), error**

### Errors

| Error Type                                                   | Status Code                                                  | Content Type                                                 |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| sdkerrors.PostAPIRevokeSessionResponseBody                   | 400                                                          | application/json                                             |
| sdkerrors.PostAPIRevokeSessionDefaultResponseBody            | 401                                                          | application/json                                             |
| sdkerrors.PostAPIRevokeSessionDefaultResponseResponseBody    | 403                                                          | application/json                                             |
| sdkerrors.PostAPIRevokeSessionDefaultResponse404ResponseBody | 404                                                          | application/json                                             |
| sdkerrors.PostAPIRevokeSessionDefaultResponse429ResponseBody | 429                                                          | application/json                                             |
| sdkerrors.PostAPIRevokeSessionDefaultResponse500ResponseBody | 500                                                          | application/json                                             |
| sdkerrors.SDKError                                           | 4XX, 5XX                                                     | \*/\*                                                        |

## PostAPIRevokeSessions

Revoke all sessions for the user

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.PostAPIRevokeSessions(ctx, operations.PostAPIRevokeSessionsSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    }, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                      | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                                          | :heavy_check_mark:                                                                                             | The context to use for the request.                                                                            |
| `request`                                                                                                      | [operations.PostAPIRevokeSessionsRequestBody](../../pkg/models/operations/postapirevokesessionsrequestbody.md) | :heavy_check_mark:                                                                                             | The request object to use for the request.                                                                     |
| `security`                                                                                                     | [operations.PostAPIRevokeSessionsSecurity](../../pkg/models/operations/postapirevokesessionssecurity.md)       | :heavy_check_mark:                                                                                             | The security requirements to use for the request.                                                              |
| `opts`                                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                                   | :heavy_minus_sign:                                                                                             | The options for this request.                                                                                  |

### Response

**[*operations.PostAPIRevokeSessionsResponse](../../pkg/models/operations/postapirevokesessionsresponse.md), error**

### Errors

| Error Type                                                    | Status Code                                                   | Content Type                                                  |
| ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| sdkerrors.PostAPIRevokeSessionsResponseBody                   | 400                                                           | application/json                                              |
| sdkerrors.PostAPIRevokeSessionsDefaultResponseBody            | 401                                                           | application/json                                              |
| sdkerrors.PostAPIRevokeSessionsDefaultResponseResponseBody    | 403                                                           | application/json                                              |
| sdkerrors.PostAPIRevokeSessionsDefaultResponse404ResponseBody | 404                                                           | application/json                                              |
| sdkerrors.PostAPIRevokeSessionsDefaultResponse429ResponseBody | 429                                                           | application/json                                              |
| sdkerrors.PostAPIRevokeSessionsDefaultResponse500ResponseBody | 500                                                           | application/json                                              |
| sdkerrors.SDKError                                            | 4XX, 5XX                                                      | \*/\*                                                         |

## PostAPIRevokeOtherSessions

Revoke all other sessions for the user except the current one

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.PostAPIRevokeOtherSessions(ctx, operations.PostAPIRevokeOtherSessionsSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    }, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                | Type                                                                                                                     | Required                                                                                                                 | Description                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                                    | :heavy_check_mark:                                                                                                       | The context to use for the request.                                                                                      |
| `request`                                                                                                                | [operations.PostAPIRevokeOtherSessionsRequestBody](../../pkg/models/operations/postapirevokeothersessionsrequestbody.md) | :heavy_check_mark:                                                                                                       | The request object to use for the request.                                                                               |
| `security`                                                                                                               | [operations.PostAPIRevokeOtherSessionsSecurity](../../pkg/models/operations/postapirevokeothersessionssecurity.md)       | :heavy_check_mark:                                                                                                       | The security requirements to use for the request.                                                                        |
| `opts`                                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                                             | :heavy_minus_sign:                                                                                                       | The options for this request.                                                                                            |

### Response

**[*operations.PostAPIRevokeOtherSessionsResponse](../../pkg/models/operations/postapirevokeothersessionsresponse.md), error**

### Errors

| Error Type                                                         | Status Code                                                        | Content Type                                                       |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| sdkerrors.PostAPIRevokeOtherSessionsResponseBody                   | 400                                                                | application/json                                                   |
| sdkerrors.PostAPIRevokeOtherSessionsDefaultResponseBody            | 401                                                                | application/json                                                   |
| sdkerrors.PostAPIRevokeOtherSessionsDefaultResponseResponseBody    | 403                                                                | application/json                                                   |
| sdkerrors.PostAPIRevokeOtherSessionsDefaultResponse404ResponseBody | 404                                                                | application/json                                                   |
| sdkerrors.PostAPIRevokeOtherSessionsDefaultResponse429ResponseBody | 429                                                                | application/json                                                   |
| sdkerrors.PostAPIRevokeOtherSessionsDefaultResponse500ResponseBody | 500                                                                | application/json                                                   |
| sdkerrors.SDKError                                                 | 4XX, 5XX                                                           | \*/\*                                                              |

## PostAPILinkSocial

Link a social account to the user

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.PostAPILinkSocial(ctx, operations.PostAPILinkSocialRequestBody{
        Provider: "<value>",
    }, operations.PostAPILinkSocialSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.PostAPILinkSocialRequestBody](../../pkg/models/operations/postapilinksocialrequestbody.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `security`                                                                                             | [operations.PostAPILinkSocialSecurity](../../pkg/models/operations/postapilinksocialsecurity.md)       | :heavy_check_mark:                                                                                     | The security requirements to use for the request.                                                      |
| `opts`                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                           | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.PostAPILinkSocialResponse](../../pkg/models/operations/postapilinksocialresponse.md), error**

### Errors

| Error Type                                                | Status Code                                               | Content Type                                              |
| --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- |
| sdkerrors.PostAPILinkSocialResponseBody                   | 400                                                       | application/json                                          |
| sdkerrors.PostAPILinkSocialDefaultResponseBody            | 401                                                       | application/json                                          |
| sdkerrors.PostAPILinkSocialDefaultResponseResponseBody    | 403                                                       | application/json                                          |
| sdkerrors.PostAPILinkSocialDefaultResponse404ResponseBody | 404                                                       | application/json                                          |
| sdkerrors.PostAPILinkSocialDefaultResponse429ResponseBody | 429                                                       | application/json                                          |
| sdkerrors.PostAPILinkSocialDefaultResponse500ResponseBody | 500                                                       | application/json                                          |
| sdkerrors.SDKError                                        | 4XX, 5XX                                                  | \*/\*                                                     |

## GetAPIListAccounts

List all accounts linked to the user

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.GetAPIListAccounts(ctx, operations.GetAPIListAccountsSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ResponseBodies != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `security`                                                                                         | [operations.GetAPIListAccountsSecurity](../../pkg/models/operations/getapilistaccountssecurity.md) | :heavy_check_mark:                                                                                 | The security requirements to use for the request.                                                  |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.GetAPIListAccountsResponse](../../pkg/models/operations/getapilistaccountsresponse.md), error**

### Errors

| Error Type                                                 | Status Code                                                | Content Type                                               |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| sdkerrors.GetAPIListAccountsResponseBody                   | 400                                                        | application/json                                           |
| sdkerrors.GetAPIListAccountsDefaultResponseBody            | 401                                                        | application/json                                           |
| sdkerrors.GetAPIListAccountsDefaultResponseResponseBody    | 403                                                        | application/json                                           |
| sdkerrors.GetAPIListAccountsDefaultResponse404ResponseBody | 404                                                        | application/json                                           |
| sdkerrors.GetAPIListAccountsDefaultResponse429ResponseBody | 429                                                        | application/json                                           |
| sdkerrors.GetAPIListAccountsDefaultResponse500ResponseBody | 500                                                        | application/json                                           |
| sdkerrors.SDKError                                         | 4XX, 5XX                                                   | \*/\*                                                      |

## GetAPIDeleteUserCallback

Callback to complete user deletion with verification token

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.GetAPIDeleteUserCallback(ctx, operations.GetAPIDeleteUserCallbackSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    }, nil, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                      | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                                          | :heavy_check_mark:                                                                                             | The context to use for the request.                                                                            |
| `security`                                                                                                     | [operations.GetAPIDeleteUserCallbackSecurity](../../pkg/models/operations/getapideleteusercallbacksecurity.md) | :heavy_check_mark:                                                                                             | The security requirements to use for the request.                                                              |
| `token`                                                                                                        | **string*                                                                                                      | :heavy_minus_sign:                                                                                             | N/A                                                                                                            |
| `callbackURL`                                                                                                  | **string*                                                                                                      | :heavy_minus_sign:                                                                                             | N/A                                                                                                            |
| `opts`                                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                                   | :heavy_minus_sign:                                                                                             | The options for this request.                                                                                  |

### Response

**[*operations.GetAPIDeleteUserCallbackResponse](../../pkg/models/operations/getapideleteusercallbackresponse.md), error**

### Errors

| Error Type                                                       | Status Code                                                      | Content Type                                                     |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| sdkerrors.GetAPIDeleteUserCallbackResponseBody                   | 400                                                              | application/json                                                 |
| sdkerrors.GetAPIDeleteUserCallbackDefaultResponseBody            | 401                                                              | application/json                                                 |
| sdkerrors.GetAPIDeleteUserCallbackDefaultResponseResponseBody    | 403                                                              | application/json                                                 |
| sdkerrors.GetAPIDeleteUserCallbackDefaultResponse404ResponseBody | 404                                                              | application/json                                                 |
| sdkerrors.GetAPIDeleteUserCallbackDefaultResponse429ResponseBody | 429                                                              | application/json                                                 |
| sdkerrors.GetAPIDeleteUserCallbackDefaultResponse500ResponseBody | 500                                                              | application/json                                                 |
| sdkerrors.SDKError                                               | 4XX, 5XX                                                         | \*/\*                                                            |

## PostAPIUnlinkAccount

Unlink an account

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.PostAPIUnlinkAccount(ctx, operations.PostAPIUnlinkAccountRequestBody{
        ProviderID: "<id>",
    }, operations.PostAPIUnlinkAccountSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                    | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                                        | :heavy_check_mark:                                                                                           | The context to use for the request.                                                                          |
| `request`                                                                                                    | [operations.PostAPIUnlinkAccountRequestBody](../../pkg/models/operations/postapiunlinkaccountrequestbody.md) | :heavy_check_mark:                                                                                           | The request object to use for the request.                                                                   |
| `security`                                                                                                   | [operations.PostAPIUnlinkAccountSecurity](../../pkg/models/operations/postapiunlinkaccountsecurity.md)       | :heavy_check_mark:                                                                                           | The security requirements to use for the request.                                                            |
| `opts`                                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                                 | :heavy_minus_sign:                                                                                           | The options for this request.                                                                                |

### Response

**[*operations.PostAPIUnlinkAccountResponse](../../pkg/models/operations/postapiunlinkaccountresponse.md), error**

### Errors

| Error Type                                                   | Status Code                                                  | Content Type                                                 |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| sdkerrors.PostAPIUnlinkAccountResponseBody                   | 400                                                          | application/json                                             |
| sdkerrors.PostAPIUnlinkAccountDefaultResponseBody            | 401                                                          | application/json                                             |
| sdkerrors.PostAPIUnlinkAccountDefaultResponseResponseBody    | 403                                                          | application/json                                             |
| sdkerrors.PostAPIUnlinkAccountDefaultResponse404ResponseBody | 404                                                          | application/json                                             |
| sdkerrors.PostAPIUnlinkAccountDefaultResponse429ResponseBody | 429                                                          | application/json                                             |
| sdkerrors.PostAPIUnlinkAccountDefaultResponse500ResponseBody | 500                                                          | application/json                                             |
| sdkerrors.SDKError                                           | 4XX, 5XX                                                     | \*/\*                                                        |

## PostAPIRefreshToken

Refresh the access token using a refresh token

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.PostAPIRefreshToken(ctx, operations.PostAPIRefreshTokenRequestBody{
        ProviderID: "<id>",
    }, operations.PostAPIRefreshTokenSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `request`                                                                                                  | [operations.PostAPIRefreshTokenRequestBody](../../pkg/models/operations/postapirefreshtokenrequestbody.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `security`                                                                                                 | [operations.PostAPIRefreshTokenSecurity](../../pkg/models/operations/postapirefreshtokensecurity.md)       | :heavy_check_mark:                                                                                         | The security requirements to use for the request.                                                          |
| `opts`                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                               | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.PostAPIRefreshTokenResponse](../../pkg/models/operations/postapirefreshtokenresponse.md), error**

### Errors

| Error Type                                                  | Status Code                                                 | Content Type                                                |
| ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| sdkerrors.PostAPIRefreshTokenResponseBody                   | 401                                                         | application/json                                            |
| sdkerrors.PostAPIRefreshTokenDefaultResponseBody            | 403                                                         | application/json                                            |
| sdkerrors.PostAPIRefreshTokenDefaultResponseResponseBody    | 404                                                         | application/json                                            |
| sdkerrors.PostAPIRefreshTokenDefaultResponse429ResponseBody | 429                                                         | application/json                                            |
| sdkerrors.PostAPIRefreshTokenDefaultResponse500ResponseBody | 500                                                         | application/json                                            |
| sdkerrors.SDKError                                          | 4XX, 5XX                                                    | \*/\*                                                       |

## PostAPIGetAccessToken

Get a valid access token, doing a refresh if needed

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.PostAPIGetAccessToken(ctx, operations.PostAPIGetAccessTokenRequestBody{
        ProviderID: "<id>",
    }, operations.PostAPIGetAccessTokenSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                      | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                                          | :heavy_check_mark:                                                                                             | The context to use for the request.                                                                            |
| `request`                                                                                                      | [operations.PostAPIGetAccessTokenRequestBody](../../pkg/models/operations/postapigetaccesstokenrequestbody.md) | :heavy_check_mark:                                                                                             | The request object to use for the request.                                                                     |
| `security`                                                                                                     | [operations.PostAPIGetAccessTokenSecurity](../../pkg/models/operations/postapigetaccesstokensecurity.md)       | :heavy_check_mark:                                                                                             | The security requirements to use for the request.                                                              |
| `opts`                                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                                   | :heavy_minus_sign:                                                                                             | The options for this request.                                                                                  |

### Response

**[*operations.PostAPIGetAccessTokenResponse](../../pkg/models/operations/postapigetaccesstokenresponse.md), error**

### Errors

| Error Type                                                    | Status Code                                                   | Content Type                                                  |
| ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| sdkerrors.PostAPIGetAccessTokenResponseBody                   | 401                                                           | application/json                                              |
| sdkerrors.PostAPIGetAccessTokenDefaultResponseBody            | 403                                                           | application/json                                              |
| sdkerrors.PostAPIGetAccessTokenDefaultResponseResponseBody    | 404                                                           | application/json                                              |
| sdkerrors.PostAPIGetAccessTokenDefaultResponse429ResponseBody | 429                                                           | application/json                                              |
| sdkerrors.PostAPIGetAccessTokenDefaultResponse500ResponseBody | 500                                                           | application/json                                              |
| sdkerrors.SDKError                                            | 4XX, 5XX                                                      | \*/\*                                                         |

## PostAPIAccountInfo

Get the account info provided by the provider

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.PostAPIAccountInfo(ctx, operations.PostAPIAccountInfoRequestBody{
        AccountID: "<id>",
    }, operations.PostAPIAccountInfoSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.PostAPIAccountInfoRequestBody](../../pkg/models/operations/postapiaccountinforequestbody.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `security`                                                                                               | [operations.PostAPIAccountInfoSecurity](../../pkg/models/operations/postapiaccountinfosecurity.md)       | :heavy_check_mark:                                                                                       | The security requirements to use for the request.                                                        |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.PostAPIAccountInfoResponse](../../pkg/models/operations/postapiaccountinforesponse.md), error**

### Errors

| Error Type                                                 | Status Code                                                | Content Type                                               |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| sdkerrors.PostAPIAccountInfoResponseBody                   | 400                                                        | application/json                                           |
| sdkerrors.PostAPIAccountInfoDefaultResponseBody            | 401                                                        | application/json                                           |
| sdkerrors.PostAPIAccountInfoDefaultResponseResponseBody    | 403                                                        | application/json                                           |
| sdkerrors.PostAPIAccountInfoDefaultResponse404ResponseBody | 404                                                        | application/json                                           |
| sdkerrors.PostAPIAccountInfoDefaultResponse429ResponseBody | 429                                                        | application/json                                           |
| sdkerrors.PostAPIAccountInfoDefaultResponse500ResponseBody | 500                                                        | application/json                                           |
| sdkerrors.SDKError                                         | 4XX, 5XX                                                   | \*/\*                                                      |

## GetAPIOk

Check if the API is working

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.GetAPIOk(ctx, operations.GetAPIOkSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                      | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `ctx`                                                                          | [context.Context](https://pkg.go.dev/context#Context)                          | :heavy_check_mark:                                                             | The context to use for the request.                                            |
| `security`                                                                     | [operations.GetAPIOkSecurity](../../pkg/models/operations/getapioksecurity.md) | :heavy_check_mark:                                                             | The security requirements to use for the request.                              |
| `opts`                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                   | :heavy_minus_sign:                                                             | The options for this request.                                                  |

### Response

**[*operations.GetAPIOkResponse](../../pkg/models/operations/getapiokresponse.md), error**

### Errors

| Error Type                                       | Status Code                                      | Content Type                                     |
| ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ |
| sdkerrors.GetAPIOkResponseBody                   | 400                                              | application/json                                 |
| sdkerrors.GetAPIOkDefaultResponseBody            | 401                                              | application/json                                 |
| sdkerrors.GetAPIOkDefaultResponseResponseBody    | 403                                              | application/json                                 |
| sdkerrors.GetAPIOkDefaultResponse404ResponseBody | 404                                              | application/json                                 |
| sdkerrors.GetAPIOkDefaultResponse429ResponseBody | 429                                              | application/json                                 |
| sdkerrors.GetAPIOkDefaultResponse500ResponseBody | 500                                              | application/json                                 |
| sdkerrors.SDKError                               | 4XX, 5XX                                         | \*/\*                                            |

## GetAPIError

Displays an error page

### Example Usage

```go
package main

import(
	"context"
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := betterauthgo.New()

    res, err := s.Default.GetAPIError(ctx, operations.GetAPIErrorSecurity{
        BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Res != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                            | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `ctx`                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                | :heavy_check_mark:                                                                   | The context to use for the request.                                                  |
| `security`                                                                           | [operations.GetAPIErrorSecurity](../../pkg/models/operations/getapierrorsecurity.md) | :heavy_check_mark:                                                                   | The security requirements to use for the request.                                    |
| `opts`                                                                               | [][operations.Option](../../pkg/models/operations/option.md)                         | :heavy_minus_sign:                                                                   | The options for this request.                                                        |

### Response

**[*operations.GetAPIErrorResponse](../../pkg/models/operations/getapierrorresponse.md), error**

### Errors

| Error Type                                          | Status Code                                         | Content Type                                        |
| --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------- |
| sdkerrors.GetAPIErrorResponseBody                   | 400                                                 | application/json                                    |
| sdkerrors.GetAPIErrorDefaultResponseBody            | 401                                                 | application/json                                    |
| sdkerrors.GetAPIErrorDefaultResponseResponseBody    | 403                                                 | application/json                                    |
| sdkerrors.GetAPIErrorDefaultResponse404ResponseBody | 404                                                 | application/json                                    |
| sdkerrors.GetAPIErrorDefaultResponse429ResponseBody | 429                                                 | application/json                                    |
| sdkerrors.GetAPIErrorDefaultResponse500ResponseBody | 500                                                 | application/json                                    |
| sdkerrors.SDKError                                  | 4XX, 5XX                                            | \*/\*                                               |