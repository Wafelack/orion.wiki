# std:fs

Documentation for fs functions

## exists?

- @name: fs:exists?
- @args:
  - file: the fs element to search for
- @returns: bool
- @details: Checks if a filesystem object exists.

### Example

```lisp
(print (fs:exists? ".")) # true
```