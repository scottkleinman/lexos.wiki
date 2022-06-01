# Installing Poetry

## Mac

From the command line, run

```
curl -sSL https://raw.githubusercontent.com/python-poetry/poetry/master/get-poetry.py | python -
```

## Windows

Installing on Windows can be complicated. The method that seems to work most commonly is to open the Windows Powershell prompt and run

```
(Invoke-WebRequest -Uri https://raw.githubusercontent.com/python-poetry/poetry/master/install-poetry.py -UseBasicParsing).Content | python -
```

If this does not work for you, the most recent discussion in the Poetry GitHub repo can be found in [https://github.com/python-poetry/poetry/issues/4845](https://github.com/python-poetry/poetry/issues/4845). I had to play around with ways of installing before I found the right one (and, unfortunately, I don't remember what it was on my machine).

An overview of what Poetry does can be found at [https://www.youtube.com/watch?v=Xf8K3v8_JwQ](https://www.youtube.com/watch?v=Xf8K3v8_JwQ).