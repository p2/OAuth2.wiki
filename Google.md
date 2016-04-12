When [creating a Google client](https://console.developers.google.com/apis/credentials), you can either choose to create a client ID for _iOS_ or for _Other_.

Select **iOS** to receive a client-id with the form `9876-zyxwvu.apps.googleusercontent.com`, then use an `OAuth2CodeGrant` with no client-secret and a redirect-uri in the form of `com.googleusercontent.apps.9876-zyxwvu:/oauth`.
The Google API console will show the client id and redirect uri.
Don't forget to register it as an URL scheme in your app's `Info.plist`!

```swift
var oauth2 = OAuth2CodeGrant(settings: [
    "client_id": "9876-zyxwvu.apps.googleusercontent.com",
    "authorize_uri": "https://accounts.google.com/o/oauth2/auth",
    "token_uri": "https://www.googleapis.com/oauth2/v3/token",
    "scope": "profile",     // depends on the API you use
    "redirect_uris": ["com.googleusercontent.apps.9876-zyxwvu:/oauth"],
])
```

If you need/want to use an **Other** client you can still authorize against Google with a `OAuth2CodeGrant`.
The embedded web view will intercept the `http://localhost` as well as the `urn:ietf:wg:oauth:2.0:oob` (with or without `:auto`) callbacks, however this won't work with the browser nor with iOS' Safari view controller.
So you'll need to configure like this:

```swift
oauth2.authConfig.authorizeEmbedded = true
oauth2.authConfig.ui.useSafariView = false
```
