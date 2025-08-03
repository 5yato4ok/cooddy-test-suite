# cooddy-test-suite
Test suite with test-cases for CWE checkers from cooddy.

Contains 1929 test-cases, adapted from different sources.

## Test case description
Test-case is a cpp file with expected TP/FP detection

### Example of test-case description

In the simplest description it contains informatin about position of expected error.

```json
{
  "kind": "NULL.DEREF",
  "description": "Dereferencing of \"p\" which can be null",
  "line": 9,
  "pos": 10,
  "positive": true
}

```

In more advanced cases it can contain traces, compile options for compiler. For example:

```json
{
  "kind": "NULL.DEREF",
  "description": "Dereferencing of \"b\" which can be null",
  "line": 5,
  "pos": 10,
  "trace": [
    {
      "file": "test_cxx_trace.cpp",
      "line": 9,
      "col": 16,
      "desc": "Null pointer source"
    },
    {
      "desc": "Assume return here",
      "file": "test_cxx_trace.cpp",
      "line": 9,
      "col": 9
    },
    {
      "file": "test_cxx_trace.cpp",
      "line": 16,
      "col": 14,
      "desc": "Null pointer returned as the result"
    },
    {
      "file": "test_cxx_trace.cpp",
      "line": 17,
      "col": 20,
      "desc": "Null pointer passed as the 2nd argument"
    },
    {
      "file": "test_cxx_trace.cpp",
      "line": 5,
      "col": 10,
      "desc": "Dereferencing of \"b\" which can be null"
    }
  ],
  "positive": true
}
```

