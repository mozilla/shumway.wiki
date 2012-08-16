## Goals / Progress

* AVM1 - Build an interpreter for Action Script 1 & 2 (AVM1) (interpreter is ready, no class libraries)
* AVM2 - Build an interpreter and compiler for Action Script 3 (AVM2) (in progress, Shu & Michael)
* SWF Renderer - Build a SWF file parser & renderer (in progress, Tobias)

## Getting the source

The source code for the shumway and its submodules can be cloned the following way:

```
git clone https://github.com/mozilla/shumway.git
cd shumway
git submodule init
git submodule update
```

## Running the examples

Use the web server (e.g. simple web server run in the command line `python -m SimpleHTTPServer`) and run one of the following web pages:
* http://localhost:8000/examples/inspector/inspector.html
* http://localhost:8000/examples/racing/index.html
 
See also:
* [[Building Firefox Extension]]