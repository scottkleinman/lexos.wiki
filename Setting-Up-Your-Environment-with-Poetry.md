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

With any luck, `mkdocs` should now work in your environment. Test it by running `poetry run mkdocs serve`. Remember that, since we are running `mkdocs` in our Poetry environment, you always have to precede `mkdocs` commands with `poetry run`. Note also that you will need to `cd` to the `doc_src` folder, the folder containing `mkdocs.yml` to run `mkdocs` commands.

## Add the Other Project Dependencies

You should now be able to go through `pyproject_bk.toml` and add the other project dependencies with `poetry add <PACKAGE>`. Or you can copy them into `pyproject.toml` and run `poetry install`. The former is preferred because it will get you the latest versions. When everything is working, delete `pyproject_bk.toml` so that you don't accidentally push it to GitHub.

## Set Up VS Code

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

## Running Jupyter Notebooks

### Running from an Anaconda Environment

At this stage, Jupyter Notebooks/Lab is not a development dependency. This means that, when you run Jupyter notebooks, you will be running them from your Anaconda base environment (or another environment you set up). This environment will not have the dependencies installed and will give you messages like `module spacy not found`. So you will have to install the dependencies one by one and be responsible for syncing their versions with those in the `poetry.lock` file. This may argue for setting up a dedicated lexos API environment, in case you want to install other packages or package versions for a different project. To do create an Anaconda environment, run the following:

```
conda create --name lexos-api (or whatever you want to name it)
conda activate lexos-api
```

Then install all the dependencies listed in the `pyproject.toml` file using `pip`.

If you use the method above, you will need to begin each notebook with a cell that sets the `sys.path` to the local folder containing Lexos. The easiest way to do this is to run a short script in the first cell of the notebook:

```
%run jupyter_local_setup.py ../../../lexos
```

The script can be found in the [tests/notebooks](https://github.com/scottkleinman/lexos/tree/main/tests/notebooks) folder of the repository. Depending on where you put it, you may need to adjust either the path to the script, or the path to the lexos folder.

### Creating a Poetry Kernel

Does Poetry have a solution for this madness? It has several. The most straightforward ones seem to involve creating a separate kernel for Poetry in Jupyter Lab. The following approach seems to me to be the most seamless and straightforward.

1. _Outside the Poetry environment_ run `pip install poetry-kernel`. Make sure you don't have a Jupyter process running, or you will get a permission error.
2. If your `pyproject.toml` file does not have `ipykernel` as a dependency, run `poetry add --dev ipykernel`.

You're now ready to start Jupyter Lab:

```
poetry run jupyter lab
```

To start a new notebook, click the "Poetry" launcher tile instead of the "Python 3 (ipykernel)" tile.

If you are opening an existing notebook, look for the current kernel in the top right corner. It may read "Python 3 (ipykernel)". Click it and follow the instructions to change the kernel to "Poetry". Alternatively, select "Kernel > Change kernel..." from the menu.

You can now "import lexos" without any further path adjustments.

Note that there is a similar procedure for selecting the kernel in VS Code if you want to run notebooks there. Start by running the following code:

```
poetry env info -p
```

This will give you the path to your virtual environment. In the bottom right corner of VS Code, click on your Python environment, it will probably say something like "Python 3.9.12 ('base': conda)". Click "Enter interpreter path" and type the path to your Poetry environment. Then select that path. Any new or existing notebooks will now run in your Poetry environment.

Another (untested) approach after you have installed `ipykernel` is to run the following:

```
# Create a new kernel with a unique name
poetry run python -m ipykernel install --name=Lexos

# From the project root folder:
poetry run env PYTHONPATH=`pwd` jupyter lab
```

This should give you a "Lexos" kernel when you launch Jupyter Lab.
