Site-Specific Peculiarities
---------------------------

Most frequently you'll need to set `oauth2.authConfig.secretInBody = true` (or use `secret_in_body` in your settings dict) because the server expects the client secret in the request body, not the Authorization header.
This goes for _Github_, _Instagram_, _Pinterest_, _Medium_, _Strava_ and others.

Also check out these:

- [Azure](https://github.com/p2/OAuth2/wiki/Azure) (additional `resource` parameter)
- [BitBucket](https://github.com/p2/OAuth2/wiki/BitBucket) (avoid session cookie)
- [Dropbox](https://github.com/p2/OAuth2/wiki/Dropbox) (400 if no `Authorization` header)
- [Facebook](https://github.com/p2/OAuth2/wiki/Facebook) (URL-query-style response, not JSON)
- [GitHub](https://github.com/p2/OAuth2/wiki/GitHub) (client-id/secret in body)
- [Google](https://github.com/p2/OAuth2/wiki/Google) 
- [Facebook, Instagram, Bitly, Pinterest, Twitch, ...](https://github.com/p2/OAuth2/wiki/Facebook,-Instagram,-Bitly,-Pinterest-and-others) (no token type received)
- [LinkedIn](https://github.com/p2/OAuth2/wiki/LinkedIn) (additional header)
- [Reddit](https://github.com/p2/OAuth2/wiki/Reddit) (refresh token parameter)
- [Uber](https://github.com/p2/OAuth2/wiki/Uber) (avoid cached responses)