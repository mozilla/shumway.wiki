## Configuring the browsers

First step is configuring the supported browsers. Create the "test/resources/browser_manifest/browser_manifest.json" file. The samples of the file can be found in the "test/resources/browser_manifest" folder.

## Running amv1/avm2 tests

The following command runs tests for the AVM1 and AVM2:

```
make test
```

## Running the reference tests

The tests that are known to pass are listed in the "test/test_manifest.json" file. The following command runs these tests:

```
make reftest
```

## Make new reference images

To create new references images run the `make makeref` command.


See also [[Running swfdec tests]]