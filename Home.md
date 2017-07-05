Site-Specific Peculiarities
---------------------------

Most frequently you'll need to set `oauth2.authConfig.secretInBody = true` (or use `secret_in_body` in your settings dict) because the server expects the client secret in the request body, not the Authorization header.
This goes for _Github_, _Instagram_, _Pinterest_, _Medium_, _Strava_ and others.

Also check out these:

- [Azure](https://github.com/p2/OAuth2/wiki/Azure)
- [BitBucket](https://github.com/p2/OAuth2/wiki/BitBucket)
- [Facebook](https://github.com/p2/OAuth2/wiki/Facebook)
- [GitHub](https://github.com/p2/OAuth2/wiki/GitHub)
- [Google](https://github.com/p2/OAuth2/wiki/Google)
- [Instagram, Bitly, Pinterest, ...](https://github.com/p2/OAuth2/wiki/Instagram,-Bitly,-Pinterest-and-others) (“No token type received”)
- [LinkedIn](https://github.com/p2/OAuth2/wiki/LinkedIn)
- [Reddit](https://github.com/p2/OAuth2/wiki/Reddit)
- [Uber](https://github.com/p2/OAuth2/wiki/Uber)