# Getting Started with AVM2

## Installing

* [Shumway](https://github.com/mozilla/shumway.git): Download the latest version of Shumway:

  ````
  cd ~
  git clone https://github.com/mozilla/shumway.git Shumway
  ````

* [SpiderMonkey Shell](https://developer.mozilla.org/en-US/docs/SpiderMonkey/Build_Documentation): Check out the latest version of SpiderMonkey and follow the build instructions. Make sure the compiled `js` shell command is on your path:

  ````
  js -h
  ````

  You should have at least `Version: JavaScript-C 1.8.5+`.

* [Node.js](http://nodejs.org/): Install the latest version of `Node.js` along with the following modules:

  Install the `temp` module using:

  ````
  npm install "temp"
  ````

  We only use Node.js for the testing harness and miscellaneous utilities.

* [Tamarin Shell](https://developer.mozilla.org/En/Tamarin/Tamarin_Build_Documentation): Check out the latest version of Tamarin and follow the build instructions. It's best to build a "debugger" build (not the same thing as "debug") since it will give you more descriptive error messages.

  ````
  hg clone http://hg.mozilla.org/tamarin-redux
  cd tamarin-redux
  mkdir release-debugger
  cd release-debugger
  python ../configure.py --enable-debugger
  make
  ````

  Once you're done, export the following environment variables:

  ````
  export AVM=~/tamarin-redux/release-debugger/shell/avmshell
  export BUILTINABC=~/tamarin-redux/generated/builtin.abc
  ````

  If you're building on OSX specify the `--mac-sdk`:

  ````
  python ../configure.py --mac-sdk=106 --target=x86_64-darwin --enable-debugger
  ````

  Mountain Lion moved the default location of the SDKs to `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs`. You'll need to patch the `../configure.py` script to reflect this for SDK version `108`.

  We do all our testing against Tamarin since that's the de facto specification for ActionScript 3. The `--enable-debugger` flag builds Tamarin with verbose error messages but should not affect performance.

* ActionScript Compiler: Download the ActionScript compiler:

  ````
  cd ~
  curl ftp://ftp.mozilla.org/pub/js/tamarin/builds/asc/latest/asc.jar > ~/Shumway/utils/asc.jar
  export ASC=~/Shumway/utils/asc.jar
  ````
## Running AVM2

