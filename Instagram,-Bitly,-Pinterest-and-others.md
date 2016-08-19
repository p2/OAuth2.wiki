Some sites don't return the required `token_type` parameter in their token response.
[LinkedIn](https://github.com/p2/OAuth2/wiki/LinkedIn) does the same.
You can tell if you're getting the error _“No token type received, will not use the token”_.
There is a subclass for code grant flows that ignores the missing token type that you can use: [`OAuth2CodeGrantNoTokenType`](Sources/Base/OAuth2CodeGrantNoTokenType.swift).

For **Instagram** and **Pinterest** you also need to set `oauth2.authConfig.secretInBody = true` (or use `secret_in_body` in your settings dict) because it expects the client secret in the request body, not the _Authorization_ header.
