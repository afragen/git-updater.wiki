## Remote Management Services

I have written the [Git Bulk Updater](https://github.com/afragen/git-bulk-updater) plugin to provide a simple, consistent method of remote site management. It will not tell you whether or not the plugin or theme has an update pending. What it will do is provide a simple method of remotely updating/reinstalling your plugins or themes using a similar method to branch switching. If you have any issues with any of the remote management services listed below, I encourage you to try this method.

You must be using GitHub Updater v9.0.0+ on your sites for the Git Remote Updater.

The **Git Bulk Updater** uses JSON files that are automatically created and downloaded to your computer when you click the **Make JSON file** button.

[[https://github.com/afragen/github-updater/blob/develop/wiki-assets/screenshot-14.png|alt=make JSON file]]

Currently, GitHub Updater works with iThemes Sync, InfiniteWP, ManageWP, and MainWP. If you desire support for another remote management service please invite the developer of that service to engage in discussion here. I am more that amenable to supporting any service. I will need some testing and support to add support for additional services.

Please go the Remote Management tab of the Settings page and check which remote management service you wish to use. There may be a small amount of overhead related to using any of these services which may impact performance, but only for **admin** level users in the dashboard. This impact has been lessen with the use of WP-Cron and background updating.

[[https://github.com/afragen/github-updater/blob/develop/wiki-assets/screenshot-3.png|alt=remote management]]

### REST API Endpoints for Remote Management

For a tutorial, see: [Continuous Integration for WordPress](https://medium.com/@limikael/continuous-integration-for-wordpress-d152ec4852e5). This does refer to a previous version.

GitHub Updater also supports other customized continuous integration workflows. It is possible to integrate with other services than those discussed above. For this, the REST API endpoints are available in GitHub Updater to update themes and plugins to the latest version from their repositories.

On the Remote Management tab, you will see a URL that serves as the endpoint for this. This url will look something like this:

    http://localhost/wp-json/github-updater/v1/update/?key=76bb2b7c819c36ee37292b6978a4ad61

The exact URL will of course depend on your system. The value for the `key` attribute is automatically generated on the first activation of the GitHub Updater plugin and is used for authentication. Any person or entity knowing this key will be able to change the versions of your installed plugins, but nothing else.

Now, if we would use `curl` to access the url exactly like it appears on the Remote Management tab, we would see something like this:

    $ curl "http://localhost/wp-json/github-updater/v1/update/?key=76bb2b7c819c36ee37292b6978a4ad61"
    {
        "message": "No plugin or theme specified for update.",
        "success": false
    }

This error message is given because GitHub Updater requires us to specify either a theme or a plugin that we wish to update. This is specified using the `theme` or `plugin` attributes, and the theme or plugin is identified by its slug. Let's try to update a plugin:

    $ curl "http://localhost/wordpress/wp-json/github-updater/v1/update/?key=76bb2b7c819c36ee37292b6978a4ad61&plugin=mickesplugin"
    {
        "messages": [
            "Downloading update from <span class=\"code\">https:\/\/api.github.com\/repos\/limikael\/mickesplugin\/zipball\/master<\/span>&#8230;",
            "Unpacking the update&#8230;",
            "Installing the latest version&#8230;",
            "Removing the old version of the plugin&#8230;",
            "Plugin updated successfully."
        ],
        "success": true
    }

And our plugin is updated! The messages displayed are those that otherwise would be displayed in the non-shiny WordPress admin interface. The full list of attributes accepted by this REST API endpoint is shown here:

* __key__ - The key as displayed on the Remote Management tab. The key passed to the endpoint in the api call must match the key stored on the system.
* __plugin__ - Specify this to update a plugin. This is the plugin's slug.
* __theme__ - Specify this to update a theme. This is the theme's slug.
* __committish__ - Specify a particular tag, branch or commit for the update. If nothing is specified, it defaults to "master".
* __tag__ - An alias for the committish attribute.
* __branch__ - Specify a specific branch for updating.
* __override__ - Switch to use when current branch and request branch differ.

When using the REST API endpoints for updating themes or plugins, you need to specify at least the `key` attribute, as well as one of the attributes `plugin` or `theme`. All other attributes are optional.

The REST API endpoints are useful for automatically updating themes and plugins on events sent as webhooks from GitHub and the other services supported by this plugin. Specifically, GitHub Updater checks the headers to see if the incoming request is from a 
[GitHub Webhook](https://developer.github.com/v3/activity/events/types/#pushevent), a [Bitbucket Webhook](https://confluence.atlassian.com/bitbucket/event-payloads-740262817.html#EventPayloads-Push) or a [GitLab Webhook](https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/web_hooks/web_hooks.md#push-events). If this is the case, and if the branch that was pushed to matches the branch specified in the `branch` attribute, then the update will be made according to the latest commit specified in the event. If you create a webhook that fires when a tag or release is created, GitHub Updater will update from that tagged release. The results of the webhook will write to `debug.log` if you have this enabled.

Thanks to [Mikael Lindqvist](https://github.com/limikael) for the PRs, he really made this happen.

NB: The previous `/wp-admin/admin-ajax.php` RESTful endpoint has been deprecated.
