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

The following keys are available for the `'github_updater_set_options'` hook.

~~~php
array(
	'bitbucket_username'        => 'my_bitbucket_username',
	'bitbucket_password'        => 'my_bitbucket_read_only_password',
        'bitbucket_server_username' => 'my_bitbucket_server_username',
        'bitbucket_server_password' => 'my_bitbucket_server_password',
	'branch_switch'             => '1',
	'github_access_token'       => 'my_github_access_token',
	'github_enterprise_token'   => 'my_github_enterprise_access_token',
	'gitlab_access_token'       => 'my_gitlab_access_token',
	'gitlab_enterprise_token'   => 'my_gitlab_enterprise_access_token',

	'my-repo-slug'              => 'my-repo-slug_access_token', //for private GitHub or any GitLab repositories
	'my-other-repo-slug'        => '1', //for private Bitbucket repositories 
);
~~~

The second hook will simply make the Settings page unavailable.

~~~php
add_filter( 'github_updater_hide_settings', '__return_true' );
~~~

There is a hook to bypass the WP-Cron API calls and return to the traditional method of sequentially polling APIs during the page load. This filter will automatically be set to `true` if `defined( 'DISABLE_WP_CRON', true )` is set. It is also useful to help debug API calls. Add the following hook to enable.

~~~php
add_filter( 'github_updater_disable_wpcron', '__return_true' );
~~~

There is a hook to bypass the `wp_remote_get` calls for repo meta, readme.txt, and changelogs. These data provide for a richer experience in _View details_. If you are running GitHub Updater at scale you will certain get more performance by omitting these API calls. Add the following hook to enable. This is likely less relevant with the transition to using WP-Cron for API calls.

~~~php
add_filter( 'github_updater_run_at_scale', '__return_true' );
~~~

There is a hook to enter into the _Refresh Cache_ path. It would be used in the following manner.

~~~php
add_action( 'ghu_refresh_transients', 'my_function_when_transients_are_deleted' );
~~~
