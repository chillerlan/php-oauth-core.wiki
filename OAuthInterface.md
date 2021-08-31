The `OAuthInterface` (abstract [`OAuthProvider`](https://github.com/chillerlan/php-oauth-core/blob/main/src/Core/OAuthProvider.php)) implements the [PSR-18 `ClientInterface`](https://www.php-fig.org/psr/psr-18/) (a PSR-18 compatible http client is still required),
the [PSR-3 `LoggerAwareInterface`](https://www.php-fig.org/psr/psr-3/) as well as the
[`ApiClientInterface`](https://github.com/chillerlan/php-oauth-core/blob/main/src/MagicAPI/ApiClientInterface.php)
and offers basic methods that are common to the OAuth 1/2 interfaces, all supplied in the abstract class [`OAuthProvider`](https://github.com/chillerlan/php-oauth-core/blob/main/src/Core/OAuthProvider.php).
Further, custom [PSR-17 HTTP factories](https://www.php-fig.org/psr/psr-17/) can be supplied.

method | return | info
------ | ------ | ----
`getAuthURL(array $params = null)` | PSR-7 `UriInterface` | Prepares the URL with optional `$params` which redirects to the provider's authorization prompt and returns a PSR-7 `UriInterface` with all necessary parameters set
`getRequestAuthorization(RequestInterface $request, AccessToken $token)` | PSR-7 `RequestInterface` | Authorizes the $request with the credentials from the given `$token` and returns a PSR-7 `RequestInterface` with all necessary headers and/or parameters set (used internally)
`request(string $path, array $params = null, string $method = null, $body = null, array $headers = null)` | PSR-7 `ResponseInterface`  | Prepares an API request to `$path` with the given parameters, gets authorization, fires the request and returns a PSR-7 `ResponseInterface` with the corresponding API response
`setStorage(OAuthStorageInterface $storage)` | `OAuthInterface` (self) | Sets an optional `OAuthStorageInterface`
`setLogger(LoggerInterface $logger)` | void | from PSR-3 `LoggerAwareInterface`
`setRequestFactory(RequestFactoryInterface $requestFactory)` | `OAuthInterface` (self) | Sets an optional PSR-17 `RequestFactoryInterface`
`setStreamFactory(StreamFactoryInterface $streamFactory)` | `OAuthInterface` (self) | Sets an optional PSR-17 `StreamFactoryInterface`
`setUriFactory(UriFactoryInterface $uriFactory)` | `OAuthInterface` (self) | Sets an optional PSR-17 `UriFactoryInterface`

The following (magic) public read-only properties are available:

property | description
-------- | -----------
`$serviceName` | the classname for the current provider
`$userRevokeURL` | an optional link to the provider's user control panel where they can revoke the current token
`$apiURL` | the base URL of the provider's API to access
`$apiDocs` | a link to the provider's API docs
`$applicationURL` | a link to the API/application credential generation page
`$endpoints` | an `EndpointMapInterface` for the current provider

Additionally, the following internal (protected) properties affect a provider's functionality

property | description
-------- | -----------
`$authURL` | URL to the the provider's consent screen
`$accessTokenURL` | the provider's token exchange URL
`$revokeURL` | (optional) an URL to revoke the given access token via the provider's API
`$endpointMap` | (optional) a class FQCN of an `EndpointMapInterface` for the provider's API
`$authHeaders` | (optional) additional headers to use during authentication
`$apiHeaders` | (optional) additional headers to use during API access

