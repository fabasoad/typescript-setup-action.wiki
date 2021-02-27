## TL;DR

* [GitHub action file](#github-action-file)
* [Source code](#source-code)
* [npm](#npm)
* [Tests](#tests)
* [Integrations](#integrations)
* [CI](#ci)
* [GitHub files](#github-files)
* [git](#git)
* [IDE settings](#ide-settings)
* [Badges in README](#badges-in-readme)

## GitHub action file

- Configured action file without any input or output. Feel free to add those if needed. More information [here](https://docs.github.com/en/actions/creating-actions/metadata-syntax-for-github-actions).
- The following default values:
  - Branding icon is `terminal`.
  - Branding color is `gray-dark` (you can check these values [here](https://haya14busa.github.io/github-action-brandings/)).
  - Runs on `node12`.
  - `name`, `author` and `description` are based on your input during `make` run.

## Source code

- `index.ts` file with basic code. All what you need to do is to start adding your code under the `// Your main code here` comment.
- Logging mechanism that you can use in your code. It is using [winston](https://www.npmjs.com/package/winston) library. Code example:

```typescript
import { Logger } from 'winston'
import LoggerFactory from './LoggerFactory'

const log: Logger = LoggerFactory.create('index.ts')
log.info('Hello world!')
```

Output:

```bash
2021-02-07 02:48:03 [index.ts] info: Hello world!
```

## npm

The following npm targets that you can use:

| `npm` target    | Description                                                      |
|-----------------|------------------------------------------------------------------|
| `build`         | Build your source code into bundle that is used by GitHub Action |
| `lint:md`       | Run markdown lint checking                                       |
| `lint:es`       | Run `eslint` checking                                            |
| `lint`          | Run both `lint:md` and `lint:es` targets                         |
| `postinstall`   | Install `git` hooks using `husky`                                |
| `prepare`       | Run `snyk-protect` target                                        |
| `security:auth` | Run authentication to `snyk` (token should be provided) `[1]`    |
| `security:test` | Run security tests using `snyk`                                  |
| `snyk-protect`  | Reads `.snyk` policy file to determine what patches to apply     |
| `test`          | Run unit tests using `jest`                                      |

## Tests

- Configured `jest` library with coverage threshold (`80%` by default).
- Coverage tests folder structure with basic test as a start.

## Integrations

- [CodeClimate](https://codeclimate.com/) shows tests coverage and maintainability for your project.
- [Snyk](https://snyk.io/) for security testing.
- [LGTM](https://lgtm.com/) for tracking code quality.

## CI

- `Security tests` using [Snyk](https://snyk.io) and [CodeQL](https://github.com/github/codeql-action).
- `Check updates` pipeline twice a month checks `npm` updates and creates PR automatically in case of any new versions are exist.
- `Create release` pipeline that will create a new release when you merge your MR into `main` branch.
- `Unit tests` pipeline that will run `lint` and `test` commands on each push to `main`, `feature/*` or `bugfix/*` branches.
- `Lint` pipeline that has 2 jobs - `YAML Lint` and `Markdown Lint`. Both are running on each `push` to any branch.

## GitHub files

- `PR`, `Bug report` and `Feature request` GitHub templates.
- `README`, `LICENSE` and `Contributing` documentation files.

## git

- `git` hooks:
  - checking that you're **not** committing into `main` branch.
  - checking that you're **not** committing any sensitive information.
  - running `lint` and `test` commands on each `git push`.
  - building bundle (`dist/index.js`) file (that is used as a main file for GitHub Action) on each `git commit`. So don't worry if you forget to build a bundle on top of your latest changes - this hook will do that for you.
- `.gitignore` file with basic patterns.

## IDE settings

- VS Code settings file that have some basic settings for easier development.

## Badges in README

- 10 badges that shows latest release, result of passing pipelines and results from [integrations](#integrations).

> `[1]` You can run either `npm run security:auth` and then provide token in interactive mode or `npm run security:auth -- ${TOKEN}` in case you want to run it in non-interactive mode.