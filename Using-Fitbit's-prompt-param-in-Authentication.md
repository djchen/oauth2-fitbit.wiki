Fitbit offers a "prompt" param that can be passed as part of the authorization url to specify if you need to force the Fitbit authentication or the OAuth 2.0 authorization page to be displayed.

This parameter is completely optional and is not necessary in most cases.

If you wish to use it, the allowed param values are
* `none` for default behavior.
* `consent` to require consent from the user, even if they have previously authorized your application.
* `login` to require the user to sign in, but request consent according to the default behavior.
* `login consent` to require the user to sign in and authorize your application.

To use this with this library, specify the param value when calling `$provider->getAuthorizationUrl();`

For example
```
$provider->getAuthorizationUrl(['prompt' => 'consent']);
```