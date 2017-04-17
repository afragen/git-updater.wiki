## Language Packs

A separate git hosted repository may be used for updating Language Packs. This repository must be a **public** repository. What's the point of putting translation files in a private repository.

Simply add the header `GitHub Languages`, `Bitbucket Languages`, or `GitLab Languages` to the headers of the plugin or theme. The URI for this header are in the same format as for the plugins or themes.

Example, `GitHub Languages: https://github.com/afragen/github-updater-translations`

In order to create your Language Pack repository. You will need to install and use the [Language Pack Maker](https://github.com/afragen/github-updater-language-pack-maker). You will need to follow those directions to create a properly formatted language pack repository. All translation files must be in branch `master`.

See [GitHub Updater Translations](https://github.com/afragen/github-updater-translations) as an example. I have set `.gitignore` to hide the `vendor` directory.

Many thanks to [Ulrich Pogson](https://github.com/grappler).
