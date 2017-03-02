## Enterprise and Self-Hosted Support

### GitHub Enterprise Support

Use the full URI in your `GitHub Plugin URI` header or `GitHub Theme URI` header for a self-hosted installation. 
The settings should be similar to `GitHub Plugin URI: https://github.yourhost.com/<owner>/<repo>`.

GitHub Enterprise **requires** authentication with either a personal access token or a repository-dependent access token.

### GitLab CE/Enterprise Support

Use the full URI in your `GitLab Plugin URI` or `GitLab Theme URI` header for a self-hosted installation.
The settings should be similar to `GitLab Plugin URI: https://gitlab.yourhost.com/<owner>/<repo>`.

GitLab CE/Enterprise **requires** authentication with either a personal access token or a repository-dependent access token.

### Bitbucket Server Support

Use the full URI in your `Bitbucket Plugin URI` or `Bitbucket Theme URI` for a self-hosted installation. The settings should be similar to `Bitbucket Plugin URI: https://bitbucket.yourhost.com/<owner>/<repo>`. This will **not** be a copy/paste of the link to the repo.

You will need your Bitbucket Server installation to have the [stash-archive](https://bitbucket.org/atlassian/stash-archive) plugin installed.

Bitbucket Server repos are all private and a Bitbucket Server username/password is required.
