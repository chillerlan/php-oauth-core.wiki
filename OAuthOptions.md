[`OAuthOptions`](https://github.com/chillerlan/php-oauth-core/blob/main/src/OAuthOptions.php) is a [`SettingsContainerInterface`](https://github.com/chillerlan/php-settings-container/blob/main/src/SettingsContainerInterface.php)
that uses the plug-in traits [`OAuthOptionsTrait`](https://github.com/chillerlan/php-oauth-core/blob/main/src/OAuthOptionsTrait.php)
and [`HTTPOptionsTrait`](https://github.com/chillerlan/php-httpinterface/blob/main/src/HTTPOptionsTrait.php) to provide settings for a provider.

property | type | default | description
-------- | ---- | ------- | -----------
`$key` | string | `null` | The application key (or id) given by your provider (see [supported providers](https://github.com/chillerlan/php-oauth-providers#supported-providers))
`$secret` | string | `null` | The application secret given by your provider
`$callbackURL` | string | `null` | The callback URL associated with your application
`$sessionStart` | bool | `true` | Whether or not to start the session when [session storage](https://github.com/chillerlan/php-oauth-core/tree/main/src/Storage/SessionStorage.php) is used
`$sessionTokenVar` | string | 'chillerlan-oauth-token' | The session array key for token storage
`$sessionStateVar` | string | 'chillerlan-oauth-state' | The session array key for <state> storage (OAuth2)
`$tokenAutoRefresh` | bool | `true` | Whether or not to automatically refresh access tokens (OAuth2)

from `HTTPOptionsTrait`:

property | type | default | description
-------- | ---- | ------- | -----------
`$user_agent` | string |  |
`$curl_options` | array | `[]` | https://php.net/manual/function.curl-setopt.php
`$ca_info` | string | `null` | https://curl.haxx.se/docs/caextract.html
`$ssl_verifypeer` | bool | `true` | see `CURLOPT_SSL_VERIFYPEER`
`$curl_multi_options` | array | `[]` |
`$windowSize` | int | 5 |
`$sleep` | int/float | `null` |
`$timeout` | int | 10 |
`$retries` | int | 3 |
`$curl_check_OCSP` | bool | `false` |
