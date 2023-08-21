# Installing Poetry

The Poetry documentation for installation is a **nightmare**. The easiest method seems to go to [https://install.python-poetry.org/](https://install.python-poetry.org/) and download the installation script. Save it as `install-python-poetry.py` and then run `python install-python-poetry.py`.

Note that if you are updating an older version, you may need to download the deprecated [`get-poetry.py`](https://raw.githubusercontent.com/python-poetry/poetry/901bdf0491005f1b3db41947d0d938da6838ecb9/get-poetry.py) script instead. Run `python get-poetry.py -uninstall`. You will then have to root around your system for all the files it doesn't hit. On Windows, for instance, this is usually `Roaming\APPDATA\pypoetry` and there is normally a `Poetry.exe` somewhere. Delete those files/folders. Then install the new version of Poetry as above.

The instructions below date to the summer of 2022 and may are left here in case they are still useful.  

## Mac

From the command line, run

```
curl -sSL https://raw.githubusercontent.com/python-poetry/poetry/master/get-poetry.py | python -
```

## Windows

Installing on Windows can be complicated. The method that seems to work most commonly is to open the Anaconda prompt and run

```
(Invoke-WebRequest -Uri https://raw.githubusercontent.com/python-poetry/poetry/master/install-poetry.py -UseBasicParsing).Content | python -
```

If this does not work for you, the most recent discussion in the Poetry GitHub repo can be found in [https://github.com/python-poetry/poetry/issues/4845](https://github.com/python-poetry/poetry/issues/4845). I had to play around with ways of installing before I found the right one (and, unfortunately, I don't remember what it was on my machine).

An overview of what Poetry does can be found at [https://www.youtube.com/watch?v=Xf8K3v8_JwQ](https://www.youtube.com/watch?v=Xf8K3v8_JwQ).