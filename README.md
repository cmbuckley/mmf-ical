First request should check for token in redis

if no token, should present link for OAuth client, and store credentials
subsequent requests will use the token

Priming the OAuth token

Can't request Workout resources without being the user, so the app needs to be primed with a valid OAuth request

Visit https://developer.underarmour.com/io-docs and follow the OAuth flow (Authorization Code) and grab the response from Get Access Token
