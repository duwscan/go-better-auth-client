# PostAPISendVerificationEmailResponseBody

Bad Request


## Fields

| Field                                                   | Type                                                    | Required                                                | Description                                             | Example                                                 |
| ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- |
| `Message`                                               | **string*                                               | :heavy_minus_sign:                                      | Error message                                           | Verification email isn't enabled                        |
| `RawResponse`                                           | [*http.Response](https://pkg.go.dev/net/http#Response)  | :heavy_minus_sign:                                      | Raw HTTP response; suitable for custom response parsing |                                                         |