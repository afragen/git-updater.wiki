## WP-CLI Support

GitHub Updater works with the WP-CLI commands for `wp plugin` and `wp theme` for updating, listing, etc.

GitHub Updater creates subcommands under the `wp plugin` and `wp theme` commands. The information on the subcommands can be found from the following commands.

```
wp plugin install-git --help
wp theme install-git --help

wp plugin branch-switch --help
wp theme branch-switch --help
```

The syntax for the subcommands to install repositories via GitHub Updater is as follows.

```
wp plugin install-git <uri> [--branch=<branch_name] [--token=<access_token>] [--github] [--bitbucket] [--gitlab]
wp theme install-git <uri> [--branch=<branch_name] [--token=<access_token>] [--github] [--bitbucket] [--gitlab]
```

When using the `install-git ` subcommand the following optional parameters are needed to install different branches, private repositories, or from self-hosted git installations.

### Installing Branches
To install a specific branch, set the option `--branch=develop` or whatever the branch name is. The default is `master`.

### Installing Private GitHub or GitLab Repositories
For private GitHub or GitLab repositories you can set an access token by using `--token=my_super_secret_token`.

### Installing Private Bitbucket Repositories
For private Bitbucket repositories set `--token=username:password`. These are your Bitbucket username and app password with `read` access. Don't forget to separate the values with a colon.

### Installing from Self-Hosted Git Installations
For self-hosted git installations such as self-hosted GitHub or self-hosted GitLab, you must set the appropriate parameter. These parameters are optional for repositories on GitHub.com, Bitbucket.org, GitLab.com or Gitea.

```
--github
--bitbucket
--gitlab
--gitea
--gist
```

## Branch Switching
To switch an installed repository to a different branch use the following commands. The `<slug>` for a plugin or a theme is similar. It will appear as the repository folder name. Both parameters are required.

The syntax for the subcommands to switch branches of repositories via GitHub Updater is as follows.

```
wp plugin branch-switch <slug> <branch>
wp theme branch-switch <slug> <branch>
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
wp github-updater reset-api-key
```

### `wp github-updater cache <delete>`

Using this command will delete the GitHub Updater cache. Caches will have to be reset at next load. Currently the only subcommand you can pass to `wp github-updater cache` is `wp github-updater cache delete`.

### `wp github-updater reset-api-key`

Using this command will reset the GitHub Updater REST API key that is used for the RESTful endpoint. After reset, the new RESTful endpoint will be displayed.

## Adding Credentials to GitHub Updater
If you want to set up a site completely using WP-CLI, you might need to add credentials. The proper key/value pairings are in [[Developer Hooks]].

Here's the wp-cli code used to install from a Bitbucket private repo:

### Set the Pseudo-Token for the Bitbucket Account
`wp site option update github_updater '{"bitbucket_access_token":"my-username:my-password"}' --format=json`

### Install theme from Bitbucket Private Repo
`wp theme install-git https://bitbucket.org/my-username/my-theme --token=username:password`

## Install & Activate the GitHub Updater plugin
`wp plugin install https://github.com/afragen/github-updater/archive/master.zip --activate`
