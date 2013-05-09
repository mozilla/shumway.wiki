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

The `build/firefox/shumway.xpi` shall be created.

# Installing the XPI

Open (or drag'n'drop) and install the shumway.xpi file in the Firefox Desktop or Firefox for Android.

# <a id="test"></a>Test the Extension

Open the browser on the page with flash movies. You shall see the Shumway extension interface (if the Flash plugin is installed, there will be a "Shumway" fallback button as shown on [[figure|https://github.com/mozilla/shumway/diff_blob/52c753f010f075b1c70ec5ee51c4c22fb4aeeab6/web/shumway_ext_sample.png?raw=true]]). 

For Firefox 21 and up, the extension is shown only when the click-to-play is enabled (and native Flash plug-in is installed). There is a way to bypass this check and always show the Shumway extension instead of the plug-in: open "about:config" and add a new boolean preference "shumway.ignoreCTP" with value "true" (restart of the extension or Firefox is required). If click-to-play is enabled, for Firefox 23, set "Shockwave Flash" to "Ask to Activate" on about:addons plugins tab.

See also [[Debugging and Configuring Shumway]].


