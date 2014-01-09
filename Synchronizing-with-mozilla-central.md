To synchronize:

1. pull newest versions of:
  - mozilla-central (e.g. `cd $MOZILLA-CENTRAL; hg pull; hg update`);
  - Shumway (e.g. `cd $SHUMWAY; git fetch mozilla; git checkout mozilla/master`)

2. build the Shumway extension for mozilla-central:

  ```
  $ cd $SHUMWAY
  $ make -C extension/mozcentral/ build
  ```

3. Shumway version can be found at `build/mozcentral/browser/extensions/shumway/content/version.txt`

  ```
  cat build/mozcentral/browser/extensions/shumway/content/version.txt
  ```

4. copy the build above extension image to the mozilla-central

  ```
  $ cd $MOZILLA-CENTRAL
  $ cp -R $SHUMWAY/build/mozcentral/* .
  ```

5. check if any files needs to be added (`hg status`) or removed

6. create a bug at bugzilla and provide log information using `utils/get-github-log.py` utility

7. create a patch (e.g. via `hg diff` or `hg qnew`)

8. if patch created and submitted to the mozilla-central, set 'mozilla-central' branch to point to current commit

  ```
  $ cd $SHUMWAY
  $ git checkout -B mozilla-central
  $ git push mozilla mozilla-central
  ```