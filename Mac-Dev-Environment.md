These instructions create a Shumway developer environment on a clean machine running OSX 10.10 Yosemite:

1. Download the Shumway source code into your local directory.

   In the Terminal app, type:
   ```
    git clone --recursive https://github.com/mozilla/shumway.git Shumway
   ```

   If you don't have git installed, OSX (10.9+) will prompt you to install command line developer tools. Click "Install"

2. Install [node.js](http://nodejs.org/)

3. Install grunt-cli

   In the Terminal app, type:
   ```
   sudo npm install -g grunt-cli
   ```

4. Install [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/)

5. Use 'make bootstrap' to install other tools and test your configration.

   Open the Terminal app and type:
   ```
   sudo make bootstrap
   ```