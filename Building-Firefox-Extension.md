# Setting up a development environment

(If you have typical build environment for the Firefox set, you are fine.)

NOTE: Use the master branch to build the extension: `git checkout master`.

# Building the XPI

```
$ make build-extension
```

The `extension/firefox/shumway.xpi` shall be created.

# Installing the XPI

Open (or drag'n'drop) and install the shumway.xpi file in the Firefox Desktop or Firefox for Android.
