The `OAuth2Interface` (abstract [`OAuth2Provider`](https://github.com/chillerlan/php-oauth-core/blob/main/src/Core/OAuth2Provider.php)) extends the `OAuthInterface` and adds the following methods and properties.

method | return | info
------ | ------ | ----
`getAccessToken(string $code, string $state = null)` | `AccessToken` | Obtains an OAuth2 access token with the given `$code` and returns an `AccessToken` object. Verifies the `$state` if the provider implements the `CSRFToken` interface. 
`getAuthURL(array $params = null, $scopes = null)` | PSR-7 `UriInterface`| Prepares the URL with optional `$params` and `$scopes` which redirects to the provider's authorization prompt and returns a PSR-7 `UriInterface` with all necessary parameters set.

Protected properties:

property | description
-------- | -----------
`$authMethod` | the authentication method, `OAuth2Interface::AUTH_METHOD_HEADER` (default) or `OAuth2Interface::AUTH_METHOD_QUERY`
`$authMethodHeader` | the name of the `Authorization` header in case `OAuth2Interface::AUTH_METHOD_HEADER` is used, defaults to `Bearer`
`$authMethodQuery` | the name of the querystring in case `OAuth2Interface::AUTH_METHOD_QUERY` is used, defaults to `access_token`
`$defaultScopes` | (optional) a set of scopes to use if none were provided through `getAuthURL()`
`$scopesDelimiter` | (optional) a delimiter string for the OAuth2 scopes, defaults to `' '` (space)
`$refreshTokenURL` | (optional) a refresh token exchange URL, in case it differs from `$accessTokenURL`
`$clientCredentialsTokenURL` | (optional) a client credentials token exchange URL, in case it differs from `$accessTokenURL`

The following interfaces can alter the behaviour of the `OAuth2Provider`:

#### `ClientCredentials`
The `ClientCredentials` interface indicates that the provider supports the [client credentials grant type](https://tools.ietf.org/html/rfc6749#section-4.4).

method | return
------ | ------
`getClientCredentialsToken(array $scopes = null)` | `AccessToken`

#### `CSRFToken`
The `CSRFToken` interface enables usage of the `<state>` parameter to mitigate [cross-site request forgery](https://tools.ietf.org/html/rfc6749#section-10.12) and automatically enforces it during authorization requests.

method | return
------ | ------
`checkState(string $state = null)` | `OAuth2Interface` (self)
`setState(array $params)` | array

#### `TokenRefresh`
The `TokenRefresh` interface indicates if a provider supports usage of [refresh tokens](https://tools.ietf.org/html/rfc6749#section-10.4).
The option setting `$tokenAutoRefresh` enables automatic refresh of expired tokens when using the `OAuthInterface::request()` or the PSR-18 `OAuthInterface::sendRequest()` methods to call the provider's API.

method | return
------ | ------
`refreshAccessToken(AccessToken $token = null)` | `AccessToken`
