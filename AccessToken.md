The [`AccessToken`](https://github.com/chillerlan/php-oauth-core/tree/main/src/Core/AccessToken.php) is a container to keep any token related data in one place. It extends the
[`SettingsContainerInterface`](https://github.com/chillerlan/php-settings-container/blob/main/src/SettingsContainerInterface.php)
and therefore offers all of its methods.

method | return | description
------ | ------ | -----------
`__construct(iterable  $properties = null)` | - |
`setExpiry(int $expires = null)` | `AccessToken` (self) |
`isExpired()` | bool |

Public properties:

property | type | default | description
-------- | ---- | ------- | -----------
`$accessTokenSecret` | string | `null` |  OAuth1 only
`$accessToken` | string | `null` |
`$refreshToken` | string | `null` |
`$extraParams` | array | `[]` |
`$expires` | int | `AccessToken::EOL_UNKNOWN` |
`$provider` | string | `null` |

Public constants:

constant | description
-------- | -----------
`EOL_UNKNOWN` | Denotes an unknown end of life time.
`EOL_NEVER_EXPIRES` | Denotes a token which never expires
`EXPIRY_MAX` | Defines a maximum expiry period (1 year)

Inherited from `SettingsContainerInterface`:

method | return | description
------ | ------ | -----------
`__get(string $property)` | mixed | calls `$this->{'get_'.$property}($value)` if such a method exists
`__set(string $property, $value)` | void | calls `$this->{'set_'.$property}($value)` if such a method exists
`__isset(string $property)` | bool |
`__unset(string $property)` | void |
`__toString()` | string | a JSON string
`toArray()` | array |
`fromIterable(iterable $properties)` | `SettingsContainerInterface` (self) |
`toJSON(int $jsonOptions = null)` | string | accepts [JSON options constants](http://php.net/manual/json.constants.php)
`fromJSON(string $json)` | `SettingsContainerInterface` (self) |
