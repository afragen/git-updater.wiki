## Developer Hooks

There are 2 added filter hooks specifically for developers wanting to distribute private themes/plugins to clients without the client having to interact with the Settings page.

The first allows the developer to set any option(s) including access tokens for a specific plugin or theme. The anonymous function must return key/value pairs where the key is the option name or plugin/theme repo slug and the value is the token. You could set the GitHub Access Token in a similar fashion where the key is `'github_access_token'`. The filter hook `'github_updater_token_distribution'` has been deprecated. Please use the following hook.

~~~php
add_filter( 'github_updater_set_options',
	function () {
		return array( 
			'my-private-theme'    => 'kjasdp984298asdvhaljsg984aljhgosrpfiu',
			'github_access_token' => 'iorgoaihrg[89930ews8dchujnasgp',
		);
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