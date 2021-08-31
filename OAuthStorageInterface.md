The `OAuthStorageInterface` (abstract [`OAuthStorageAbstract`](https://github.com/chillerlan/php-oauth-core/blob/main/src/Storage/OAuthStorageAbstract.php)) serves for storing access tokens and auth states (CSRF) on a per-user basis.
The included implementations are intended for throwaway use during authentication or script runtime, please refer to these for implementation details:

- [`MemoryStorage`](https://github.com/chillerlan/php-oauth-core/tree/main/src/Storage/MemoryStorage.php): non-persistent, to store an existing token during script runtime and then discard it.
- [`SessionStorage`](https://github.com/chillerlan/php-oauth-core/tree/main/src/Storage/SessionStorage.php): (half-)persistent, stores a token for as long a user's session is alive, e.g. while authenticating.

An example implementation for a persistent database storage with token encryption can be found over here: [`DBStorage`](https://github.com/chillerlan/php-oauth/blob/master/src/Storage/DBStorage.php).

method | return
------ | ------
`storeAccessToken(string $service, AccessToken $token)` | bool
`getAccessToken(string $service)` | `AccessToken`
`hasAccessToken(string $service)` | bool
`clearAccessToken(string$service)` | bool
`clearAllAccessTokens()` | bool
`storeCSRFState(string $service, string $state)` | bool
`getCSRFState(string $service)` | string
`hasCSRFState(string $service)` | bool
`clearCSRFState(string $service)` | bool
`clearAllCSRFStates()` | bool
`toStorage(AccessToken $token)` | mixed
`fromStorage($data)` | `AccessToken`

