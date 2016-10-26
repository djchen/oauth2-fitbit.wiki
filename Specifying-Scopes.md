By default, this library requests all available scopes from the user authorizing the application.
This behavior can be overridden by specifying the scopes your application needs.

For a list of scopes supported by Fitbit, see <https://dev.fitbit.com/docs/oauth2/#scope>.

Instead of calling `$provider->getAuthorizationUrl();`, you will need to pass an array of desired scopes.

For example
```
$provider->getAuthorizationUrl(['scope' => ['activity', 'location']]);
```