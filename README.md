# better-auth-go

Developer-friendly, idiomatic Go SDK for the *better-auth-go* API.

<div align="left">
    <a href="https://www.scalar.com/?utm_source=better-auth-go&utm_campaign=go"><img src="https://custom-icon-badges.demolab.com/badge/-Built%20By%20scalar+speakeasy-212015?style=for-the-badge&logo=scalar&labelColor=252525" /></a>
    <a href="https://opensource.org/licenses/MIT">
        <img src="https://img.shields.io/badge/License-MIT-blue.svg" style="width: 100px; height: 28px;" />
    </a>
</div>

<br />

## Summary

Better Auth: API Reference for your Better Auth Instance
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [better-auth-go](#better-auth-go)
  * [SDK Installation](#sdk-installation)
  * [SDK Example Usage](#sdk-example-usage)
  * [Authentication](#authentication)
  * [Available Resources and Operations](#available-resources-and-operations)
  * [Retries](#retries)
  * [Error Handling](#error-handling)
  * [Server Selection](#server-selection)
  * [Custom HTTP Client](#custom-http-client)
* [Development](#development)
  * [Maturity](#maturity)
  * [Contributions](#contributions)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

Install the Go module directly from GitHub:
```bash
go get github.com/duwscan/go-better-auth-client@v0.1.0
```

After installation, see [`docs/README.md`](docs/README.md) for a guided walkthrough covering client setup, authentication, retries, and error handling.
<!-- End SDK Installation [installation] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

```go
package main

import (
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"context"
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
<!-- End SDK Example Usage [usage] -->

<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security schemes globally:

| Name           | Type   | Scheme      |
| -------------- | ------ | ----------- |
| `APIKeyCookie` | apiKey | API key     |
| `BearerAuth`   | http   | HTTP Bearer |

You can set the security parameters through the `WithSecurity` option when initializing the SDK client instance. The selected scheme will be used by default to authenticate with the API for all operations that support it. For example:


### Per-Operation Security Schemes

Some operations in this SDK require the security scheme to be specified at the request level. For example:
```go
package main

import (
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"context"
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
<!-- End Authentication [security] -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>


### [Default](docs/sdks/default/README.md)

* [SocialSignIn](docs/sdks/default/README.md#socialsignin) - Sign in with a social provider
* [GetAPIGetSession](docs/sdks/default/README.md#getapigetsession) - Get the current session
* [PostAPISignOut](docs/sdks/default/README.md#postapisignout) - Sign out the current user
* [PostAPISignUpEmail](docs/sdks/default/README.md#postapisignupemail) - Sign up a user using email and password
* [PostAPISignInEmail](docs/sdks/default/README.md#postapisigninemail) - Sign in with email and password
* [PostAPIForgetPassword](docs/sdks/default/README.md#postapiforgetpassword) - Send a password reset email to the user
* [PostAPIResetPassword](docs/sdks/default/README.md#postapiresetpassword) - Reset the password for a user
* [GetAPIVerifyEmail](docs/sdks/default/README.md#getapiverifyemail) - Verify the email of the user
* [PostAPISendVerificationEmail](docs/sdks/default/README.md#postapisendverificationemail) - Send a verification email to the user
* [PostAPIChangeEmail](docs/sdks/default/README.md#postapichangeemail)
* [PostAPIChangePassword](docs/sdks/default/README.md#postapichangepassword) - Change the password of the user
* [PostAPIUpdateUser](docs/sdks/default/README.md#postapiupdateuser) - Update the current user
* [PostAPIDeleteUser](docs/sdks/default/README.md#postapideleteuser) - Delete the user
* [GetAPIResetPasswordToken](docs/sdks/default/README.md#getapiresetpasswordtoken) - Redirects the user to the callback URL with the token
* [PostAPIRequestPasswordReset](docs/sdks/default/README.md#postapirequestpasswordreset) - Send a password reset email to the user
* [GetAPIListSessions](docs/sdks/default/README.md#getapilistsessions) - List all active sessions for the user
* [PostAPIRevokeSession](docs/sdks/default/README.md#postapirevokesession) - Revoke a single session
* [PostAPIRevokeSessions](docs/sdks/default/README.md#postapirevokesessions) - Revoke all sessions for the user
* [PostAPIRevokeOtherSessions](docs/sdks/default/README.md#postapirevokeothersessions) - Revoke all other sessions for the user except the current one
* [PostAPILinkSocial](docs/sdks/default/README.md#postapilinksocial) - Link a social account to the user
* [GetAPIListAccounts](docs/sdks/default/README.md#getapilistaccounts) - List all accounts linked to the user
* [GetAPIDeleteUserCallback](docs/sdks/default/README.md#getapideleteusercallback) - Callback to complete user deletion with verification token
* [PostAPIUnlinkAccount](docs/sdks/default/README.md#postapiunlinkaccount) - Unlink an account
* [PostAPIRefreshToken](docs/sdks/default/README.md#postapirefreshtoken) - Refresh the access token using a refresh token
* [PostAPIGetAccessToken](docs/sdks/default/README.md#postapigetaccesstoken) - Get a valid access token, doing a refresh if needed
* [PostAPIAccountInfo](docs/sdks/default/README.md#postapiaccountinfo) - Get the account info provided by the provider
* [GetAPIOk](docs/sdks/default/README.md#getapiok) - Check if the API is working
* [GetAPIError](docs/sdks/default/README.md#getapierror) - Displays an error page

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries. If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API. However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply provide a `retry.Config` object to the call by using the `WithRetries` option:
```go
package main

import (
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"better-auth-go/pkg/retry"
	"context"
	"log"
	"pkg/models/operations"
)

func main() {
	ctx := context.Background()

	s := betterauthgo.New()

	res, err := s.Default.SocialSignIn(ctx, operations.SocialSignInRequestBody{
		Provider: "<value>",
	}, operations.SocialSignInSecurity{
		BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
	}, operations.WithRetries(
		retry.Config{
			Strategy: "backoff",
			Backoff: &retry.BackoffStrategy{
				InitialInterval: 1,
				MaxInterval:     50,
				Exponent:        1.1,
				MaxElapsedTime:  100,
			},
			RetryConnectionErrors: false,
		}))
	if err != nil {
		log.Fatal(err)
	}
	if res.Object != nil {
		// handle response
	}
}

```

If you'd like to override the default retry strategy for all operations that support retries, you can use the `WithRetryConfig` option at SDK initialization:
```go
package main

import (
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"better-auth-go/pkg/retry"
	"context"
	"log"
)

func main() {
	ctx := context.Background()

	s := betterauthgo.New(
		betterauthgo.WithRetryConfig(
			retry.Config{
				Strategy: "backoff",
				Backoff: &retry.BackoffStrategy{
					InitialInterval: 1,
					MaxInterval:     50,
					Exponent:        1.1,
					MaxElapsedTime:  100,
				},
				RetryConnectionErrors: false,
			}),
	)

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
<!-- End Retries [retries] -->

<!-- Start Error Handling [errors] -->
## Error Handling

Handling errors in this SDK should largely match your expectations. All operations return a response object or an error, they will never return both.

By Default, an API error will return `sdkerrors.SDKError`. When custom error responses are specified for an operation, the SDK may also return their associated error. You can refer to respective *Errors* tables in SDK docs for more details on possible error types for each operation.

For example, the `SocialSignIn` function may return the following errors:

| Error Type                                           | Status Code | Content Type     |
| ---------------------------------------------------- | ----------- | ---------------- |
| sdkerrors.SocialSignInResponseBody                   | 400         | application/json |
| sdkerrors.SocialSignInDefaultResponseBody            | 401         | application/json |
| sdkerrors.SocialSignInDefaultResponseResponseBody    | 403         | application/json |
| sdkerrors.SocialSignInDefaultResponse404ResponseBody | 404         | application/json |
| sdkerrors.SocialSignInDefaultResponse429ResponseBody | 429         | application/json |
| sdkerrors.SocialSignInDefaultResponse500ResponseBody | 500         | application/json |
| sdkerrors.SDKError                                   | 4XX, 5XX    | \*/\*            |

### Example

```go
package main

import (
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"better-auth-go/pkg/models/sdkerrors"
	"context"
	"errors"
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

		var e *sdkerrors.SocialSignInResponseBody
		if errors.As(err, &e) {
			// handle error
			log.Fatal(e.Error())
		}

		var e *sdkerrors.SocialSignInDefaultResponseBody
		if errors.As(err, &e) {
			// handle error
			log.Fatal(e.Error())
		}

		var e *sdkerrors.SocialSignInDefaultResponseResponseBody
		if errors.As(err, &e) {
			// handle error
			log.Fatal(e.Error())
		}

		var e *sdkerrors.SocialSignInDefaultResponse404ResponseBody
		if errors.As(err, &e) {
			// handle error
			log.Fatal(e.Error())
		}

		var e *sdkerrors.SocialSignInDefaultResponse429ResponseBody
		if errors.As(err, &e) {
			// handle error
			log.Fatal(e.Error())
		}

		var e *sdkerrors.SocialSignInDefaultResponse500ResponseBody
		if errors.As(err, &e) {
			// handle error
			log.Fatal(e.Error())
		}

		var e *sdkerrors.SDKError
		if errors.As(err, &e) {
			// handle error
			log.Fatal(e.Error())
		}
	}
}

```
<!-- End Error Handling [errors] -->

<!-- Start Server Selection [server] -->
## Server Selection

### Override Server URL Per-Client

The default server can be overridden globally using the `WithServerURL(serverURL string)` option when initializing the SDK client instance. For example:
```go
package main

import (
	betterauthgo "better-auth-go"
	"better-auth-go/pkg/models/operations"
	"context"
	"log"
)

func main() {
	ctx := context.Background()

	s := betterauthgo.New(
		betterauthgo.WithServerURL("http://localhost:3001"),
	)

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
<!-- End Server Selection [server] -->

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The Go SDK makes API calls that wrap an internal HTTP client. The requirements for the HTTP client are very simple. It must match this interface:

```go
type HTTPClient interface {
	Do(req *http.Request) (*http.Response, error)
}
```

The built-in `net/http` client satisfies this interface and a default client based on the built-in is provided by default. To replace this default with a client of your own, you can implement this interface yourself or provide your own client configured as desired. Here's a simple example, which adds a client with a 30 second timeout.

```go
import (
	"net/http"
	"time"
	"github.com/myorg/your-go-sdk"
)

var (
	httpClient = &http.Client{Timeout: 30 * time.Second}
	sdkClient  = sdk.New(sdk.WithClient(httpClient))
)
```

This can be a convenient way to configure timeouts, cookies, proxies, custom headers, and other low-level configuration.
<!-- End Custom HTTP Client [http-client] -->

## Contributions

While we value open-source contributions to this SDK, this library is generated programmatically. Any manual changes added to internal files will be overwritten on the next generation. 
We look forward to hearing your feedback. Feel free to open a PR or an issue with a proof of concept and we'll do our best to include it in a future release.

### SDK Created by [Scalar](https://www.scalar.com/?utm_source=better-auth-go&utm_campaign=go)
