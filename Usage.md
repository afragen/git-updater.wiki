## Usage

### Naming Conventions

Folder/Directory slugs and plugin/theme slugs **must** be identical. Otherwise, updating, branch switching, etc. may not function correctly. GitHub Updater will make every effort to correct improper naming that may result from uploading zip files for installation, though this will only happen during an update. The only exception to this is using the [[Extended Naming option|Settings]] and this only works with plugins.

By convention, the main plugin file or theme `style.css` file may not be in a subfolder. It must be in the root of the directory.

#### Example for naming conventions

As an example, if the repository for plugin you want to install and update with the GitHub Updater is located at `https://github.com/user/good-plugin`, its directory and file structure should look something like this:

    ├── good-plugin.php
    ├── readme.txt
    ├── README.md
    ├── CHANGES.md
    ├── includes
    |    ├── ...
    |    └── queries.php
    ├── ...
    └── ...


### Plugins 

There must be a `GitHub Plugin URI`, `Bitbucket Plugin URI`, or `GitLab Plugin URI` declaration in the plugin's header.

~~~php
/**
 * Plugin Name:       GitHub Updater
 * Plugin URI:        https://github.com/afragen/github-updater
 * Description:       A plugin to automatically update GitHub, Bitbucket or GitLab hosted plugins and themes. It also allows for remote installation of plugins or themes into WordPress.
 * Version:           1.0.0
 * Author:            Andy Fragen
 * License:           GNU General Public License v2
 * License URI:       http://www.gnu.org/licenses/gpl-2.0.html
 * Domain Path:       /languages
 * Text Domain:       github-updater
 * GitHub Plugin URI: https://github.com/afragen/github-updater
 * GitHub Branch:     master
 * GitHub Languages:  https://github.com/afragen/github-updater-translations
 */
~~~

### Themes

There must be a `GitHub Theme URI`, `Bitbucket Theme URI`, or `GitLab Theme URI` declaration in the `style.css` file. When initially adding a theme, the directory **must** be identical to the repo name.

~~~php
/**
 * Theme Name:       Test
 * Theme URI:        http://thefragens.net/
 * Version:          0.1.0
 * Description:      Child theme of TwentyTwelve.
 * Author:           Andy Fragen
 * Template:         twentytwelve
 * Template Version: 1.0.0
 * GitHub Theme URI: https://github.com/afragen/test-child
 * GitHub Branch:    master
 */
~~~

### Bitbucket Support

Instead of the `GitHub Plugin URI` header you will need to use the `Bitbucket Plugin URI` header.

Instead of the `GitHub Theme URI` header you will need to use the `Bitbucket Theme URI` header.

The `Bitbucket Branch` header is supported for both plugins and themes.

### GitLab Support

Instead of the `GitHub Plugin URI` header you will need to use the `GitLab Plugin URI` header.

Instead of the `GitHub Theme URI` header you will need to use the `GitLab Theme URI` header.

The `GitLab Branch` header is supported for both plugins and themes.

You must set a GitLab private token or a GitLab personal access token. 

* Go to your GitLab Settings page under the Account tab. From here you can retrieve or reset your GitLab private token.
* Go to your GitLab Profile Settings page under the Access Tokens tab. From here you can create a personal access token.

### Optional Headers

`GitHub Branch`, `Bitbucket Branch`, and `GitLab Branch` are available but not required.

### Enterprise and Self-Hosted Support

#### GitHub Enterprise Support

Use the full URI in your `GitHub Plugin URI` header or `GitHub Theme URI` header for a self-hosted installation. 
The settings should be similar to `GitHub Plugin URI: https://github.yourhost.com/me/my-plugin-repo`.

GitHub Enterprise **requires** authentication with either a personal access token or a repository-dependent access token.

#### GitLab CE/Enterprise Support

Use the full URI in your `GitLab Plugin URI` or `GitLab Theme URI` header for a self-hosted installation.
The settings should be similar to `GitLab Plugin URI: https://gitlab.yourhost.com/me/my-plugin-repo`.

#### Bitbucket Enterprise Support (not quite working)

Use the full URI in your `Bitbucket Plugin URI` or `Bitbucket Theme URI` for a self-hosted installation. The settings should be similar to `Bitbucket Plugin URI: https://bitbucket.yourhost.com/me/my-plugin-repo`.

You will need your Bitbucket Enterprise installation to have the [stash-archive](https://bitbucket.org/atlassian/stash-archive) plugin installed.

Bitbucket Enterprise repos are all private.
