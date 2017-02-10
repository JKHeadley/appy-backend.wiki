Three optional authentication strategies come included with appy, each implementing the [hapi-auth-jwt2](https://www.npmjs.com/package/hapi-auth-jwt2) plugin via Javascript Web Tokens (JWTs). JWTs have gained popularity in recent years due to their stateless nature and ability to carry encrypted authentication and authorization credentials, as well as a built-in expiration date.  Below we will cover the reasoning behind each authentication strategy in appy and discuss their pros and cons.

# Standard Token

The simplest strategy uses a single JWT that stores a ``user`` object and a ``scope`` object containing the user's authorization credentials.  This token generally has a long life span/expiration period, however once the token expires the user is forced to re-authenticate (by logging in).

## Pros
- Simple, easy to implement for both server and client
- Efficient (very little processing and no db communication)

## Cons
- Least secure option as the token has a long lifetime, and cannot be invalidated if it is compromised.
- Creates unpleasant user experience by forcing them to login periodically.

# Session

In this strategy, a unique session db document is created upon user login that contains the user id, a unique key, and the user's hashed password, and a token containing the session credentials is sent as a response.  Whenever a user authenticates using the token, the server uses the session credentials to validate that the session exists before authenticating the user.  This token also has a long life span, however whenever the user logs out, the session is deleted, which invalidates the token immediately.  Also, since the session uses the users hashed password as a part of authenticating the session, the token will also be invalidated when the user changes their password.  Finally, every time the user successfully authenticates, a fresh token is generated and sent back in the response header.  The client can then use this new token to prevent the user from having to login unless they are inactive for the entire lifetime of the token.

## Pros
- Most secure option, as tokens can be immediately invalidated by logging out, changing the user's password, or just deleting the session.
- Generating fresh tokens means the user is never forced to re-login unless they are inactive for a long time.

## Cons
- Least efficient option as multiple database queries are made for every request that needs authentication, along with extra cpu usage for generating a fresh token on every request.
- Much more complex on the server side, and slightly more complex for the client if they wish to use the fresh tokens in the response header.

# Refresh Token 