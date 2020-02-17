## Permissions

All API endpoint(except index) require a **staff** user's token on the header.

```text
Authorization: Token {your_token}
```

## Token Endpoint

Client could retrieve the token from POST `/auth` endpoint.

Client should provide body(username and password) for the token.
