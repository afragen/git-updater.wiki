## Settings

[[https://github.com/afragen/github-updater/blob/develop/wiki-assets/screenshot-5.png|alt=GitHub Updater Settings tab]]

### Refreshing Cache

Use the **Refresh Cache** button in the `GitHub Updater Settings Page` screen and all the transients will be deleted and the API will be queried again. This may cause timeout issues against the API, especially the GitHub API which only allows 60 unauthenticated calls per hour. Please set a Personal GitHub Access Token to avoid these timeouts.

Be careful about refreshing the browser window after this as you may be continually deleting the transients and hitting the API. 

### Settings Tabs for Git Hosts

Settings tabs for all git hosts are created dynamically. By default you will have the general `GitHub Updater` and `GitHub` tabs. This is because the `GitHub Updater` tab is for general settings and since this plugin has the appropriate `GitHub Plugin URI` header the `GitHub` tab displays. 

If you have appropriately configured plugins or themes for Bitbucket or GitLab, then those tabs will also display. You will be able to add/change your credentials here.

Your correctly configured plugins and themes will display in their respective tabs.

### Private Repositories

Only private repositories that require some sort of additional authentication or acknowledgment will show up in the Settings page.

#### GitHub Private Repositories

[[https://github.com/afragen/github-updater/blob/develop/wiki-assets/screenshot-1.png|alt=GitHub Settings tab]]

In order to specify a private repository you will need to obtain a [personal access token](https://github.com/settings/tokens/new). Once you have this, simply add the token in the GitHub Settings tab. If a plugin or theme will not work with your personal access token; add the appropriate access token in the Install tab.

Leave this empty if the plugin or theme is in a public repository. If your personal access token allows `read` access to a private repository, that repository will not display as needing an access token.

#### Bitbucket Private Repositories

[[https://github.com/afragen/github-updater/blob/develop/wiki-assets/screenshot-4.png|alt=Bitbucket Settings tab]]

Add your personal Bitbucket username and password in the Bitbucket Settings tab or in the Install tab. In order to authenticate with the Bitbucket API you will need to have at least `read` privileges for the Bitbucket private repository.

In order to specify a private repository you will need to check the box next to the repository name in the Settings tab.

Leave this unchecked if the plugin or theme is in a public repository.

Do not include your username or password in the plugin or theme URI.

### WordPress and PHP Requirements

There are two **optional** headers for setting minimum requirements for both WordPress and PHP.

Use `Requires WP:` to set the minimum required version of WordPress needed for your plugin or theme. eg. `Requires WP: 4.4`

Use `Requires PHP:` to set the minimum required version of PHP needed for your plugin or theme. eg. `Requires PHP: 5.3`

At the moment the default values are **WordPress 4.4** and **PHP 5.3**

### Release Assets

An **optional header** is available for use if your plugin or theme requires updating via a release asset.

Use `Release Asset:`. eg., `Release Asset: true`.

Your release asset filename is generated automatically and **must** have the following format or there will be an update error.

Example, `$repo-$tag.zip` where `$repo` is the repository slug and `$tag` is the newest release tag, example `test-plugin-0.7.3.zip`.

There is support for [GitLab Build Artifacts](https://gitlab.com/help/user/project/builds/artifacts.md) which may be used as a release asset. You must also add the header, `GitLab CI Job:`, with the build job name.

Branch switching will not be available for repositories using release assets to update.

**You must tag your releases to use this feature.**

**Important Note**  
GitHub serves release assets from Amazon Web Services. Unfortunately, AWS sets a link expiration time of only 5 minutes. This means that if your update fails, select _Refresh Cache_ in the Settings and then update. This value is not able to be modified as other security checks will fail.

### Extended Naming

There's a hidden preference to use extended naming for plugin directories. Extended Naming follows the convention `<git>-<owner>-<repo>`. The normal method is to name the plugin directory `<repo>`. Unfortunately there may be a _potential_ conflict with a WP.org plugin. This preference mitigates that potential conflict. If you switch between normal and extended naming you might have to reactivate your plugins.

To set Extended Naming add `define( 'GITHUB_UPDATER_EXTENDED_NAMING', true );` in your `wp-config.php` or your theme's `functions.php`.