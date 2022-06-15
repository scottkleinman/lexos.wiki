First [install Poetry](https://github.com/scottkleinman/lexos/wiki/Installing-Poetry) on your system. Then clone the `lexos` repo, if necessary, and  `cd` to the `lexos` folder.

## Update Your Project Configuration

This step is only necessary if you have a copy of the repo with older `mkdocs` installations from before `mkdocs` was added as a Poetry dependency.

- Rename `pyproject.toml` and `poetry.lock` to `pyproject_bk.toml` and `poetry_bk.lock`.
- Run `poetry init`. You can answer all the questions with the defaults since we are going to overwrite the answers next.
- Copy the `[tool.poetry]` section from `pyproject_bk.toml` into `pyproject.toml`.

## Install Mkdocs and the Other Documentation Dependencies

Perform the following installations:

```
poetry add --dev mkdocs
poetry add --dev mkdocs-material
poetry add --dev mkdocs-section-index
poetry add --dev mkdocs-macros-plugin
poetry add --dev mkdocs-autorefs
poetry add --dev mkdocstrings
poetry add --dev mkdocstrings-python
```

With any luck, `mkdocs` should now work in your environment. Test it by running `poetry run mkdocs serve`. Remember that, since we are running `mkdocs` in our Poetry environment, you always have to precede `mkdocs` commands with `poetry run`.

## Adding the Other Project Dependencies

You should now be able to go through `pyproject_bk.toml` and add the other project dependencies with `poetry add <PACKAGE>`. Or you can copy them into `pyproject.toml` and run `poetry install`. When everything is working, delete `pyproject_bk.toml` so that you don't accidentally push it to GitHub.

## Setting Up VS Code

From the View menu, select `Command Palette > Preferences: Open Settings (JSON)`. Add the following:

```
"python.formatting.provider": "black",
"editor.formatOnSave": true,
"isort.args": [
  "--profile",
  "black"
],
"[markdown]": {
    "editor.formatOnSave": false,
},
```

This will (a) set your code formatter to use [Black](https://black.readthedocs.io/en/stable/), (b) set VS Code to apply formatting when a file is saved, (c) set [isort](https://pycqa.github.io/isort/) to be compatible with Black, and (d) prevent Markdown from being incorrectly formatted with Black when a Markdown file is saved.
 