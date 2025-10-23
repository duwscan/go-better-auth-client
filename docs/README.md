# Go Better Auth Client Docs

Developer guide for using the Go Better Auth client once the package has been fetched with `go get github.com/duwscan/go-better-auth-client@v0.1.0`.

## Overview

The client wraps the Better Auth REST API in idiomatic Go types. It bundles request builders, typed request/response models, and helpers for authentication, retries, and HTTP client configuration. After installing the module you can import it anywhere in your project using the standard Go module path:

```go
import betterauth "github.com/duwscan/go-better-auth-client"
```

The package targets Go 1.22 and newer.

## Installation

Install a specific release:

```bash
go get github.com/duwscan/go-better-auth-client@v0.1.0
```

If you prefer to stay on the latest tag, omit the version suffix:

```bash
go get github.com/duwscan/go-better-auth-client
```

## Quick Start

```go
package main

import (
    "context"
    "log"

    betterauth "github.com/duwscan/go-better-auth-client"
    "github.com/duwscan/go-better-auth-client/pkg/models/operations"
    "github.com/duwscan/go-better-auth-client/pkg/models/shared"
)

func main() {
    ctx := context.Background()

    client := betterauth.New(
        betterauth.WithServerURL("https://your-better-auth-instance.example"),
        betterauth.WithSecurity(shared.Security{
            BearerAuth: "YOUR_ACCESS_TOKEN",
        }),
    )

    res, err := client.Default.SocialSignIn(ctx, operations.SocialSignInRequestBody{
        Provider: "google",
    }, operations.SocialSignInSecurity{
        BearerAuth: "YOUR_ACCESS_TOKEN",
    })
    if err != nil {
        log.Fatalf("social sign-in failed: %v", err)
    }

    if res.Object != nil {
        log.Printf("session token: %s", res.Object.Token)
    }
}
```

### Tips

- Keep long-lived clients: create one `BetterAuth` instance and reuse it for all operations.
- The SDK exposes helper constructors such as `betterauth.WithTimeout`, `betterauth.WithRetryConfig`, and `betterauth.WithClient` for customizing behaviour.
- Most endpoints accept a typed `RequestBody` struct so you get compile-time safety while building payloads.

## Authentication

The SDK supports both bearer tokens and API key cookies. Security can be set once at client construction time or per request.

```go
auth := shared.Security{BearerAuth: "TOKEN"}
client := betterauth.New(betterauth.WithSecurity(auth))

res, err := client.Default.PostAPIChangePassword(ctx, operations.PostAPIChangePasswordRequestBody{
    Password:        "new-password",
    CurrentPassword: betterauth.String("old-password"),
}, operations.PostAPIChangePasswordSecurity{BearerAuth: auth.BearerAuth})
```

If you need to refresh credentials dynamically (for example, using OAuth flow), pass a security callback via `betterauth.WithSecuritySource`.

## Selecting a Server

By default the SDK points to `http://localhost:3001`. Override it when targeting a hosted environment:

```go
client := betterauth.New(betterauth.WithServerURL("https://api.myapp.com"))
```

You can also supply templated URLs with `betterauth.WithTemplatedServerURL` or select an entry from the generated server list using `betterauth.WithServerIndex`.

## Custom HTTP Client

Inject your own `*http.Client` for advanced transport control.

```go
import (
    "net/http"
    "time"

    betterauth "github.com/duwscan/go-better-auth-client"
)

httpClient := &http.Client{Timeout: 30 * time.Second}
client := betterauth.New(betterauth.WithClient(httpClient))
```

This is useful for setting proxies, observability middleware, or custom TLS settings.

## Error Handling

Operations return rich error types under `github.com/duwscan/go-better-auth-client/pkg/models/sdkerrors`. Use `errors.As` to branch on specific API responses.

```go
import (
    "errors"
    "log"

    "github.com/duwscan/go-better-auth-client/pkg/models/operations"
    "github.com/duwscan/go-better-auth-client/pkg/models/sdkerrors"
)

res, err := client.Default.PostAPIRefreshToken(ctx, operations.PostAPIRefreshTokenRequestBody{}, operations.PostAPIRefreshTokenSecurity{BearerAuth: auth.BearerAuth})
if err != nil {
    var apiErr *sdkerrors.PostAPIRefreshTokenResponseBody
    if errors.As(err, &apiErr) {
        log.Printf("api error: %s", apiErr.Message)
    }
    log.Fatal(err)
}
```

The `sdkerrors.SDKError` type captures non-modeled HTTP errors and can be inspected for status codes and raw payloads.

## Retries and Timeouts

Configure global retries via `betterauth.WithRetryConfig(retry.Config{...})` or per-call using request options (see the `operations.Options` helpers). Timeouts can be set globally with `betterauth.WithTimeout` or per call using operation options.

## Next Steps

- Explore the full endpoint coverage in `docs/sdks/default/README.md`.
- Check strongly typed models under `pkg/models/operations` and `pkg/models/shared` for request/response schemas.
- Review `code-samples.yaml` for additional usage snippets.

With these pieces in place you can authenticate users, manage sessions, and integrate Better Auth features directly into your Go services.
