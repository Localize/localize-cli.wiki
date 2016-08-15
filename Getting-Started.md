# Table of Contents

* [Installation](#installation)
* [Updating](#updating)
* [Set Up](#set-up)

# Installation

1. If you do not have python, install python.
  - [OS X / MacOS](http://docs.python-guide.org/en/latest/starting/install/osx/)
  - [Linx](http://docs.python-guide.org/en/latest/starting/install/linux/)
  - [Windows](http://docs.python-guide.org/en/latest/starting/install/win/)

1. `pip install localize`

If you run into any errors during install, take a look at our [Common Issues](https://github.com/Localize/localize-cli/wiki/Common-Issues)

# Updating

1. `pip install --upgrade localize`

# Set Up

1. Log into your Localize account and go to the [API Keys](https://localizejs.com/settings/organization/api-keys) section of your Organization Settings.

1. Create a new API key. It can be scoped to a specific project but do not scope it to a specific method.

1. Open terminal and run the following:

  ```sh
  $ localize config
  ```

  It will then ask you for your `project key` which you can find at the bottom of the [API Keys](https://localizejs.com/settings/organization/api-keys) page. 

  It will then ask for your `API token`, which you can find by clicking view next to the API key you made in step 1.

1. Find and open the localize config, should be at the root of your user folder, on OS X/MacOS it is here: `/Users/USER_NAME/.localize/config.yml`.

1. Add your `pull` and `push` files.

  ```
  api:
    project: YOUR_PROJECT_ID
    token: YOUR_PUBLIC_KEY
  pull:
    targets:
    - file: /PATH_TO_FILE/LANGAUGE_CODE.EXTENSION
  push:
    sources:
    - file: /PATH_TO_FILE/FILE_NAME.LANGAUGE_CODE.EXTENSION
  ```

  1. Replace the `- file:` valuw under `push:` with the absolute path to your source file. You can have many source files by adding a new `- file` field.

  1. Replace the `- file:` path under `pull:` with the absolute path to your new translated file. You can have many source files by adding a new `- file` field.

  Note: For the `pull` file, the name can only be an active language code in that project. You do not need to create this file.

1. Run `localize push`

1. Go to the phrases page for the project. Add or order translations for these new phrases.

1. Once everything has been translated run `localize pull`

1. You now have a new translated file with all of the phrases from your source file.

1. Repeat the last 4 steps when any changes happen to your source file.
  
