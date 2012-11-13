# Setting up a development environment

(If you have typical build environment for the Firefox set, you are fine.)

If running the first time, setup the playerglobal swf library:

```
$ make build-playerglobal
```

# Building the XPI

```
$ make build-extension
```

The `extension/firefox/build/shumway.xpi` shall be created.

# Installing the XPI

Open (or drag'n'drop) and install the shumway.xpi file in the Firefox Desktop or Firefox for Android.

# Test the Extension

Open the browser on the page with flash movies. You shall see shumway extension interface (if the flash add-on is installed, there will be a "shumway" fallback button as shown on [[figure|https://github.com/mozilla/shumway/diff_blob/52c753f010f075b1c70ec5ee51c4c22fb4aeeab6/web/shumway_ext_sample.png?raw=true]]). 


