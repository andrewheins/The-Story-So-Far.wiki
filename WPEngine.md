# WP-Login Scripts

One of the ways that WP Engine determines what's a valid login attempt — and what's a script based brute force attack — is by requiring a query argument (of wpe-login) on all login attempts. The value must match the name of the install in order to be considered valid.

The install name is defined with PWP_NAME in wp-config.php on all WP Engine installs.

An example of a valid URL to submit your login query to is:

http://domain.com/wp-login.php?wpe-login=PWP_NAME

If you'd like to detect if you're on a WP Engine install, it's best if you check for the existence of the wpe_site function.

```
<?php
if( function_exists( 'wpe_site' ) ) {
	// This site is hosted on WP Engine.
}
```

# Long Running Process Daemon

There's a daemon on WPEngine that silently eats long running processes. There's a flag that you can ask them to turn off to prevent this, but it's there by default. You get no errors when this occurs.

# Push Deployment
For some reason, feature branches (branches with / in the name) don't actually get deployed when you deploy them. This can be confusing. For this reason, we us a `staging` and a `production` branch to indicate what's on each server and to ensure proper deployment.

# Cache Control
You have no control over Cache-Control headers on WPEngine. If you want them to no-cache something, you have to make a formal request to support and they can do it at a specific url or subdirectory. Unfortunately, by default, they only pass along a custom X-Cache: nocachepath header, so you have to ALSO make a very specific request to have the Cache-Control set properly, if you're relying on that.

Query Strings requests are cached uniquely on WP Engine. So if you add a query string, ?foo=bar will get cached, ?foo=sing will be cached differently.