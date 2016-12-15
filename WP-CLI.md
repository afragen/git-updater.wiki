## WP-CLI Support

_WP-CLI support is currently under development and testing._

GitHub Updater creates subcommands under the `wp plugin` and `wp theme` commands. The information on the subcommands can be found from the following commands.

```
wp help plugin install-git
wp help theme install-git
```

The syntax for the subcommands is as follows.

```
wp plugin install-git <uri> [--branch=<branch_name] [--token=<access_token>] [--bitbucket-private] [--github] [--bitbucket] [--gitlab]
wp theme install-git <uri> [--branch=<branch_name] [--token=<access_token>] [--bitbucket-private] [--github] [--bitbucket] [--gitlab]
```

When using the `install-git ` subcommand the following optional parameters are needed to install different branches, private repositories, or from self-hosted git installations.

### Installing Branches
To install a specific brach, set the option `--branch=develop` or whatever the branch name is. The default is `master`.

### Installing Private GitHub or GitLab Repositories
For private GitHub or GitLab repositories you can set an access token by using `--token=my_super_secret_token`.

### Installing Private Bitbucket Repositories
For private Bitbucket repositories set `--bitbucket-private`.

## Installing from Self-Hosted Git Installations
For self-hosted git installations such as self-hosted GitHub or self-hosted GitLab, you must set the appropriate parameter. These parameters are optional for repositories on GitHub.com, Bitbucket.org, or GitLab.com .

```
--github
--bitbucket
--gitlab
```

## GitHub Updater Commands

The following command is available to interact with the GitHub Updater plugin.

```
wp github-updater
```

Additional information can be obtained by using the standard `wp help github-updater` command.

The following subcommands are available.

```
wp github-updater cache <delete>
wp github-updater reset_api_key
```

### `wp github-updater cache <delete>`

Using this command will delete the GitHub Updater cache. Transients will have to be reset at next load. Currently the only subcommand you can pass to `wp github-updater cache` is `wp github-updater cache delete`.

### `wp github-updater reset_api_key`

Using this command will reset the GitHub Updater REST API key that is used for the RESTful endpoint. After reset, the new RESTful endpoint will be displayed.
