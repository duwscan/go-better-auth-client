<!-- Start SDK Example Usage [usage] -->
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