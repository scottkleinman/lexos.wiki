The Lexos API repo has a folder `[test/test_data](https://github.com/scottkleinman/lexos/tree/main/tests/test_data)` containing data files used for testing.

## Test Data File Structure

Within the `test_data` folder, data files are separated by format, with subfolders for `txt`, `docx`, and `pdf` files (and others will be added as needed).

Since many NLP processes can be time-consuming on long documents, we should eventually add `sm`, `md`, and `lg` subfolders containing data files of different sizes. Smaller or larger test files will be more or less appropriate for different kinds of tests.

## Getting Data Remotely

Since the Lexos API can load data from URLs, the easiest way to test this functionality is by loading files from the `test_data` folder in the GitHub repo. Although it is possible to obtain the URLs for test data on GitHub manually, there is a small module to help retrieve them in bulk. The usage is as follows:

```python
from tests.remote_data import RemoteData

data = RemoteData(source="tests/test_data/txt") # "tests/test_data/txt" is actually the default
print(data.files)
print(data.folders)
```

You can also supply a list of paths such as `source=["tests/test_data/txt", "tests/test_data/pdf"]`.

Once you have a list of files or folders, you can simply load the files using

```python
loader = Loader()
loader.load(data.files)
```