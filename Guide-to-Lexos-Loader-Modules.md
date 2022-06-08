This is a running guide describing the features of the various loader modules in the developing Lexos API. It should be useful for testing and for writing tutorials.

## One Text per File

### `basic`

The first loader module, which is (hopefully) deprecated.

Loads plain text files only from paths (local or url) and lists of paths, as well as directories of plain text files.

### `advanced`

This file is (hopefully) deprecated. It is the same as the `basic` module but accepts `.docx` and `.pdf` formats. Urls are processed separately from local files using `requests`.

### `smart`

Supersedes `basic` and `advanced`. Loads plain text, `.docx`, `.pdf` and directories or zip archives containing files in those formats. Local paths and urls are processed together using `smart_open`. The `Loader` class can be instantiated with a path or list of paths.

Notes:

- PDFs can take a long time to process.
- In GitHub repos, files are not stored along the path to the folder in the web navigation. As a result, it is necessary to fetch them using the GitHub API, which requires the user, repository, and branch. If the loader detects a url containing `github.com`, it will try to reconstruct this information from the supplied path when you call `loader=Loader(path_to_repo_dir)`. If it fails, you can supply the information manually by calling

```python
# Return a list of raw download paths
paths = utils.get_github_raw_paths(path_to_repo_dir, user=user, repo=repo, branch=branch)
loader.load(paths)
```

## Datasets (One File with Multiple Texts)

> **Note:*** This module is not quite ready for use. It has been tested with local files, but it has not yet been tested with directories or urls.

It is increasingly common for text analysis and NLP tools to use datasets in which many texts are stored in a single file. The simplest is a line-delineated plain text file, where each text is on a separate line. The `dataset` module's `Loader` class accepts a file of this sort as input. Note that files of this type do not contain metadata with the name of each text. The loader will therefore use the path minus the file extension as the label for all texts.

Other common formats include csv/tsv with one text per row, json, and jsonl (new-line delineated json). These formats contain a single text per line or json object, along with metadata. It is therefore necessary for the user to indicate which column or json field contains the text and which contains the name of the text. These are indicated with the keywords `text_column` and `title_column` (for csv/tsv) and `text_key` and `title_key` (for json and jsonl). If the loader cannot identify a title for the text, it will use the path, minus the extension. Internally, csv and json files are read using `pandas.read_csv` and `pandas.read_json`, so additional keywords accepted by the pandas API may be necessary to read the precise format of the data.

The Lexos loader extracts the text strings, which can be accessed from `Loader.texts`. Other than a name to use as the text's label, the loader does not make use of any other metadata contained within csv or json-style files. However, this information can be accessed by calling `Loader.df`. This is a standard pandas dataframe, which can be manipulated to extract any information required.

## Integration with the `Corpus` Module

Anything that employs metadata or a persistent method of storing and accessing texts should probably be managed with the `Corpus` module. This section is provided for notes about how the `Corpus` module employs the various loader modules.
