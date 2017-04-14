## Versions

GitHub Updater reads the `Version` headers from both the local file and the remote file. For an update to show as available the remote version number **must** be greater than the local version number. It is **required** to have a `Version` header in your main plugin file or your theme's `style.css` file. It is better to use [Semantic Versioning](http://semver.org).

By default, GitHub Updater will pull from the `HEAD` of the `master` branch. It will use these file versions for comparison purposes. However, you can also tell GitHub Updater to use tags or alternate branches instead of the default.

## Tagging

GitHub Updater recognizes tagged releases. If tags are present, GitHub Updater compares the most recent tag against the current local `Version` header. If the local `Version` is lower, Github Updater will update to the most recent tagged release. It is important that the `Version` header in your main plugin file or your theme's `style.css` file match the tag name in a tagged release. Otherwise a circle of updating may ensue.

When testing I find it simpler to decrease the version number in the local file rather than continually push updates with version number increments or new tags.

## Branch Support

By default, GitHub Updater uses the `master` branch and tagged releases take priority over `HEAD`. However, you can change this behavior to test other branches in one of two ways.

### Method 1 (recommended): Branch Switching via WordPress Admin

In the GitHub Updater Settings there is a setting to enable branch switching for plugins and themes. When checked there will be a new ability from the Plugins and Themes pages to switch between branches.

Switching to the current branch will reinstall the current branch.

### Method 2: Branch Header

If the branch header, i.e. `GitHub Branch` or `Bitbucket Branch`, is specified, then GitHub Updater will use the specified branch for updates and version checks. GitHub Updater ignores tags unless the source branch is `master`. For example, `GitHub Branch: develop` will always use the `HEAD` of `develop`. Tags will be ignored even if they are present because the branch is not `master`.

The default state is either `GitHub Branch: master` or nothing at all. They are equivalent.

GitHub Updater gets it current branch information from the branch header. If there is no branch header, GitHub Updater will always report back the current branch as master.
