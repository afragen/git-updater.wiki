## WP-CLI Support

WP-CLI support is currently under development and testing.

GitHub Updater creates subcommands under the `wp plugin` and `wp theme` commands. The information on the subcommands can be found from the following commands.

```
wp help plugin github-updater-init
wp help plugin github-updater-install
wp help theme github-updater-init
wp help theme github-updater-install
```

The syntax for the subcommands is as follows.

```
wp plugin github-updater-init
wp plugin github-updater-install <uri> [--field=<access_token>] [--bitbucket_private=<private>]
wp theme github-updater-init
wp theme github-updater-install <uri> [--field=<access_token>] [--bitbucket_private=<private>]
```

After using `wp plugin github-updater-init` all the `wp plugin` subcommands will be available such as `wp plugin update`, etc.

When using the `github-updater-install` subcommand the following optional parameters are needed to install private repositories.

## Installing Private Bitbucket Repositories

For private Bitbucket repositories set `--bitbucket_private=true`.

## Installing Private GitHub or GitLab Repositories

For private GitHub or GitLab repositories you can set an access token by using `--field=my_super_secret_token`.

## Error Messages

Error messages are not displayed. If the installation fails, the only way to know is that the plugin or theme is not installed. It is likely that there is a syntax error probably with a private repository. 

