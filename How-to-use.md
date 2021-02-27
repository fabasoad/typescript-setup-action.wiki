## TL;DR

```bash
make
```

## Prerequisites

- [Make](https://www.gnu.org/software/make/manual/make.html) ([Windows](http://gnuwin32.sourceforge.net/packages/make.htm), [MacOS](https://formulae.brew.sh/formula/make), [Linux](https://askubuntu.com/a/272020))
- [git secrets](https://github.com/awslabs/git-secrets)

## Setup project

### Setup integrations

- [Snyk](https://snyk.io)
- [CodeClimate](https://codeclimate.com)
- [LGTM](https://lgtm.com/)

### Setup secrets

Go to your repository in GitHub and click on "Settings" tab. Then choose "Secrets" on a left panel and add the following new secrets:

- `CC_TEST_REPORTER_ID` - CodeClimate Reported ID. `[1]`
- `SNYK_API_TOKEN` - Snyk API Token. `[2]`

### Setup repository

- Create new repository and use this repository as a template.
- Clone newly created repository to your machine.
- Run `make` command and follow the instructions.
- Enjoy!

## Details

### Parameters that you need to input

- `Package manager` - you can choose either [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/). Default is `yarn`.
- `Project title` is an actual GitHub Action name. This is what you will see in Marketplace as a title.
- `Repository owner` is an owner of this repository. Basically it's <https://github.com/{THIS}/some-project> part.
- `Project owner's display name` is the owner's name that is used in public files, like `LICENSE`, `package.json`, `action.yml`, etc.
- `Project name` is a name of this repository. Basically it's <https://github.com/owner/{THIS}> part.
- `CodeClimate maintainability badge` is a badge of CodeClimate maintainability result. `[3]`
- `CodeClimate test coverage badge` is a badge of CodeClimate test coverage result. `[3]`
- `Tool name` is a name of a tool that you're going to _setup_ using this GitHub action. For example, if you configure this project to setup [Wren CLI](https://wren.io/cli) then you should enter `wren`.
- `File extension` is a extension of a bundle that you want to install. For example, if you are going to install bundle from Wren CLI [Releases page](https://github.com/wren-lang/wren-cli) then it's bundle is located in each release in _Assets_ section, so basically as you see extension of the bundle is `zip`, so you should enter `zip` or leave empty because `zip` is a default value.
- `URL` (or first part of download URL to be more precise). Let's take our example with _Wren CLI_. As you can see in _Assets_ section linux _zip_ bundle URL is _`https://github.com/wren-lang/wren-cli/releases/download/0.3.0/wren_cli-linux-0.3.0.zip`_, so you should enter `https://github.com/wren-lang/wren-cli/releases/download` here.
- `Latest available version` is a latest version that will be as a default version in case user of your GitHub Action will not define `version` input. In case of _Wren CLI_ latest version can be found [here](https://github.com/wren-lang/wren-cli/releases).

> `[1]` Go to [CodeClimate](https://codeclimate.com/) and Login to "Quality" section. Then choose your project from the list and go to "Repo Settings" tab. On the left panel you can find "Test Coverage" tab. Find "TEST REPORTED ID" section and click on "Copy" button.
>
> `[2]` Go to [Snyk](https://snyk.io/) and Login. Hover cursor on your name in the top right corner and choose "General Settings". In "General" tab find "API Token" section and "click to show" the token. Copy it.
>
> `[3]` Go to [CodeClimate](https://codeclimate.com/) and Login to "Quality" section. Then choose your project from the list and go to "Repo Settings" tab. On the left panel you can find "Badges" tab. Choose "Markdown" and click on "Copy" button, then paste it on the screen where you running setup.
