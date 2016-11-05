## Developer Hooks

There are 2 added filter hooks specifically for developers wanting to distribute private themes/plugins to clients without the client having to interact with the Settings page.

The first allows the developer to set the GitHub Access Token for a specific plugin or theme. The anonymous function must return key/value pairs where the key is the plugin/theme repo slug and the value is the token. You could also set the GitHub Access Token in a similar fashion where the key is `'github_access_token'`.

~~~php
add_filter( 'github_updater_token_distribution',
	function () {
		return array( 'my-private-theme' => 'kjasdp984298asdvhaljsg984aljhgosrpfiu' );
	} );
~~~

The second hook will simply make the Settings page unavailable.

~~~php
add_filter( 'github_updater_hide_settings', '__return_true' );
~~~

There is a hook to bypass the `wp_remote_get` calls for repo meta, readme.txt, and changelogs. These data provide for a richer experience in _View details_. If you are running GitHub Updater at scale you will certain get more performance by omitting these API calls. Add the following hook to enable.

~~~php
add_filter( 'github_updater_run_at_scale', '__return_true' );
~~~

There is a hook to enter into the _Refresh Transients_ path. It would be used in the following manner.

~~~php
add_action( 'ghu_refresh_transients', 'my_function_when_transients_are_deleted' );
~~~
