> From `v0.10`, Pingy CLI now includes support for custom scaffolds.

## `pingy-scaffold.json`

In a static pingy scaffold only one file is mandatory, `pingy-scaffold.json`.
The file has the following keys:

* `name` (mandatory): A short name
* `description` (mandatory): A longer description
* `web` (boolean): You can omit this key unless you are creating a [Web Scaffold](https://github.com/pingyhq/pingy-cli/wiki/Creating-a-Web-Scaffold)
* `dependencies`
* `devDependencies`
* `pingyJson`
* `files`: `[{input, output, vars, includes}]`

**You will need to [read more about the scaffold options object here](https://github.com/pingyhq/pingy-cli/wiki/Scaffold-Options).**

## Scaffold Command

You can test the scaffold using `pingy scaffold <path to your scaffold folder>`. [Read this wiki doc for more information about passing alias/url/paths to the scaffold command](https://github.com/pingyhq/pingy-cli/wiki/The-Scaffold-Command-(v0.12-)).

## Example:

Take a look at the example repo for `bootstrap-jumbotron`: https://github.com/pingyhq/pingy-scaffold-bootstrap-jumbotron.

You may also scaffold a site from the example repo using `pingy scaffold pingyhq/bootstrap-jumbotron`.

![pingy scaffold pingyhq/bootstrap-jumbotron](https://i.imgur.com/omLMEU1.gif)