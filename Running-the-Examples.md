(For simplicity, let's assume the current directory is the Shumway folder)

# Running AS2 Examples

NOTE: use the master branch to run AS2 examples `git checkout master`

Start a web server:
```
$ make server
```

## Running Racing Demo

Open a web browser at `http://localhost:8000/examples/racing/index.html`.

## Running Inspector

The flash inspector is provided as one of the examples. Open a web browser at `http://localhost:8000/examples/inspector/inspector.html` and use the browse button to upload a SWF file. Also, the inspector accepts `rfile` query string parameter to provide SWF file relative path, e.g. `http://localhost:8000/examples/inspector/inspector.html?rfile=/examples/racing/race.swf`

## Firefox Extension

See [[Building Firefox Extension]].



# Running AS3 Examples

NOTE: use the develop branch to run AS3 examples `git checkout develop`

If running the first time, setup the playerglobal swf library:

```
$ make build-playerglobal
```

Start a web server:
```
$ make server
```

## Running Inspector and Examples

As in AS2 case, the flash inspector is provided as one of the examples. Open a web browser at `http://localhost:8000/examples/inspector/inspector.html` and use the browse button to upload a SWF file.

The inspector accepts `rfile` query string parameter to provide SWF file relative path. Few demo SWFs are provided:
* `http://localhost:8000/examples/inspector/inspector.html?rfile=/examples/pac/pac3.swf`
* `http://localhost:8000/examples/inspector/inspector.html?rfile=/examples/racing/race3.swf` (pilot)

## Running Video Player

The pilot for video playback:
* `http://localhost:8000/examples/inspector/inspector.html?rfile=/examples/melon/melon.swf`



