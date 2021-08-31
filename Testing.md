If you just wrote your own provider implementation, you also might want to test it.
This library brings several abstract tests that you can use.
In order to use them, you need to add the PSR-4 namespaces to your project's `composer.json` like so:
```json
{
	...

	"autoload": {
		"psr-4": {
			"my\\project\\source\\": "src/"
		}
	},
	"autoload-dev": {
		"psr-4": {
			"my\\project\\test\\": "tests/",

			...

			"chillerlan\\OAuthTest\\": "vendor/chillerlan/php-oauth-core/tests"
		}
	}
}
```

The [basic unit test](https://github.com/chillerlan/php-oauth-core/tree/main/tests/Providers) looks as follows:
```php
namespace my\project\test;

use my\project\source\MyProvider;
use chillerlan\OAuthTest\Providers\OAuth2ProviderTestAbstract;

/**
 * @property \my\project\source\MyProvider $provider
 */
class MyProviderTest extends OAuth2ProviderTestAbstract{

	protected $FQN = MyProvider::class;

}
```
That is all! You'll likely only need to add/extend methods in case you need to cover edge cases or additional features of your provider implementation.

In case you want to run tests against a live API (you will need to obtain an access token and put the `AccessToken` JSON into the config dir), you can use the [abstract API tests](https://github.com/chillerlan/php-oauth-providers/tree/main/tests) from within a clone of the [`php-oauth-providers`](https://github.com/chillerlan/php-oauth-providers) library.
The live API tests are disabled on CI and you need to enable them explicit by changing the value of [`TEST_IS_CI`](https://github.com/chillerlan/php-oauth-providers/blob/062dd541fe47551898a0fd654bd4e4ba5eda249d/phpunit.xml.dist#L28) to `false` in your project's phpunit.xml.
```php
namespace my\project\test;

use my\project\source\MyProvider;
use chillerlan\OAuthTest\Providers\OAuth2APITestAbstract;

/**
 * @property \my\project\source\MyProvider $provider
 */
class MyProviderAPITest extends OAuth2APITestAbstract{

	protected $FQN = MyProvider::class;
	protected $CFG = __DIR__.'/../config';
	protected $ENV = 'MYPROVIDER'; // the prefix for the provider's name in .env

	// your live API tests here
	public function testIdentity(){
		$r = $this->provider->identity();
		$this->assertSame($this->testuser, $this->responseJson($r)->id);
	}

}
```
