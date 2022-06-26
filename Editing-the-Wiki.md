## Adding Images to the Wiki

This is a very complicated process. The standard format is

```Markdown
[[path/to/image.ext|ALT TEXT]]
```

However, this only applies to external images. For images stored in the Wiki repo, use

```Markdown
[[/images/path/to/image.ext|ALT TEXT]]
```

Make sure it is a relative path, and you may need the leading slash.

This method of attaching images provides no way to adjust the size. If you need to do this, just use a straightforward HTML `img` tag with `height` and `width` attributes (inline CSS doesn't work). In this case, it only appears to work if you do not have a leading slash.

A good guide to the ins and outs of how images appear can be found [here](https://gist.github.com/TT--/14260aef6c0e31fca5b37e7cb3c53020). Some of what is involved will be explained by the section below.

## Editing the Wiki Locally

The GitHub Wiki is a separate repository, which must be cloned separately from the code repository. To clone the Wiki, use the following command:

```linux
git clone https://github.com/scottkleinman/lexos.wiki.git
```

Note that I was unable to do this from within the GitHub Desktop app; it only worked from the command line.

Once you have cloned the Wiki repo, you can add images to the `images` folder, commit, and then push your commit.

As the Wiki grows, we may want to create subfolders, but for now it is easiest to keep everything in a flat folder.
