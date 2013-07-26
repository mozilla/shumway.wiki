The inspector is published as part of the live demos at http://mozilla.github.io/shumway/examples/inspector/inspector.html (or, its mirror, http://www.areweflashyet.com/shumway/examples/inspector/inspector.html)

It is possible to use the inspector from the remote web sites.  There are several ways to do so.

## Save SWF Locally

1. Download the SWF file;
2. Open the inspector;
3. Click "Browse..." button;
4. Select and open the saved SWF file.

## Setting CORS HTTP Headers on the Remote Web Site

The inspector allows to specify the SWF file using "rfile" query parameter. The specified file is requested using XMLHttpRequest and subject to CORS restrictions. Read more at [[http://enable-cors.org/index.html]]. It is possible to enable access located at the remote site (site that contains the SWF file) from the mozilla.github.io or www.areweflashyet.com domains.

Example: if the .htaccess file is placed at the www.areweflashyet.com:

```
Header set Access-Control-Allow-Origin "http://mozilla.github.io"
Header set Access-Control-Allow-Headers "If-Modified-Since"
```

It will be possible to play file at www.areweflashyet.com using mozilla.github.io's inspector: [[http://mozilla.github.io/shumway/examples/inspector/inspector.html?rfile=http%3A//www.areweflashyet.com/shumway/examples/pac/pac3.swf]] (Please notice the ':' character is replaced by '%3A' code)

