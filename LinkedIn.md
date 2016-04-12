There are a couple of peculiarities with LinkedIn's OAuth2 implementation.
You can use `OAuth2CodeGrantLinkedIn` which deals with those; it will need to use the custom embedded web view.
To receive _JSON_ you will also need to use their special header `x-li-format` and set it to `json`:

```swift
urlRequest.setValue("json", forHTTPHeaderField: "x-li-format")
```
