_(On this page we keep track of test results and comment on classes of failures)_

# Latest score

| Date             | ecma3       | as3         |
| :--------------- | :---------- | :---------- |
|  **2013-03-06**  |  709/42772  |   1212/7097 |

**NOTE:** data represents failures/passes

# Causes of failures

### ecma3

* Prototype confusion. Boolean.prototype === Object.prototype
* Unsealed objects.
* Unicode support.
* Differing error messages.

### as3

* Namespace URI mangling: expected: www.ecma-international.org got: www$ecma$international$org

# Detailed test results

Here is the Google spreadsheet where we track test results: [Spreadsheet of test results](https://docs.google.com/spreadsheet/ccc?key=0AuuVIliM4oQ6dFRHSDBZVXRtSHlEWXl1TmdlN05hMHc&usp=sharing)