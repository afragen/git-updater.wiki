## Installation

### Composer

Configure your project's `composer.json` to add the following data in the proper places. If your `composer.json` file is missing some of these [properties](https://getcomposer.org/doc/04-schema.md), you can add them. This will add the `master` branch of GitHub Updater to the `wp-content/plugins` directory so that it can be used properly. If your `composer.json` file is at the root of your WordPress installation the below will work. If you are adding this to your plugin or theme you will need to adjust the `installer-paths` to `../../../wp-content/plugins/{$name}/` and/or `../../../wp-content/themes/{$name}/`

```json
{
    "require": {
        "afragen/github-updater": "dev-master"
    },
    "minimum-stability": "dev",
    "repositories": [
        {
            "type": "package",
            "package": {
                "name": "afragen/github-updater",
                "type": "wordpress-plugin",
                "version": "0",
                "require": {
                    "composer/installers": "^1"
                }
            }
        }
    ],
    "extra": {
        "installer-paths": {
            "wp-content/plugins/{$name}/": [
                "type:wordpress-plugin"
            ],
            "wp-content/themes/{$name}/": [
                "type:wordpress-theme"
            ]
        }
    }
}
```

### `wp` command-line utility

[`WP-CLI`](http://wp-cli.org/) is the official command-line interface for WordPress. You can install `github-updater` with it like this:

```
wp plugin install --activate https://github.com/afragen/github-updater/archive/master.zip
```

### Upload

1. Download the [latest archive](https://github.com/afragen/github-updater/releases/latest).
2. Go to the __Plugins -> Add New__ screen and click the __Upload__ tab.
3. Upload the zipped archive directly.
4. Go to the Plugins screen and click __Activate__.

### Manual

1. Download the [latest archive](https://github.com/afragen/github-updater/releases/latest) and unzip.
2. Copy the `github-updater` folder to your `/wp-content/plugins/` directory.
3. Go to the Plugins screen and click __Activate__.

Check out the Codex for more information about [installing plugins manually](https://wordpress.org/support/article/managing-plugins/#manual-upload-via-wordpress-admin).

### Git

Using git, browse to your `/wp-content/plugins/` directory and clone this repository:

`git clone https://github.com/afragen/github-updater.git`

Then go to your Plugins screen and click __Activate__.

### Install GitHub Updater as a Must Use Plugin (optional)

1. Choose a method from above for installation.
1. **DO NOT** activate!
1. Symlink `wp-content/plugins/github-updater/mu/ghu-loader.php` in `wp-content/mu-plugins`.
1. You should use full filepaths when creating your symlink.

#### in Linux
```
cd <WordPress root>
ln -sv wp-content/plugins/github-updater/mu/ghu-loader.php wp-content/mu-plugins
```

#### in Windows (Vista, 7, 8)
```
cd /D <WordPress root>
mklink wp-content\mu-plugins\ghu-loader.php wp-content\plugins\github-updater\mu\ghu-loader.php
```

This way you get automatic updates and cannot deactivate the plugin.