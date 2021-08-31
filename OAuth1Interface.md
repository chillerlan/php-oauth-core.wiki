The `OAuth1Interface` (abstract [`OAuth1Provider`](https://github.com/chillerlan/php-oauth-core/blob/main/src/Core/OAuth1Provider.php)) extends the `OAuthInterface` and adds the following methods and properties.

method | return | info
------ | ------ | ----
`getRequestToken()` | `AccessToken` | Obtains an OAuth1 request token and returns an `AccessToken` object for use in the authentication request.
`getAccessToken(string $token, string $verifier)` | `AccessToken` | Obtains an OAuth1 access token with the given `$token` and `$verifier` and returns an `AccessToken` object.

Protected properties:

property | description
-------- | -----------
`$requestTokenURL` | the OAuth1 request token excange URL
