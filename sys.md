# std:sys

Documentation for the standard library system functions

## breakpoint

- @name: sys:breakpoint
- @args:
  - (optional) name: the breakpoint's name
- @returns: nil
- @details: Pauses the execution, displays the scopes, and waits for user input to continue program

### Example:

```lisp
(define foo (list 4 5 6))
(sys:breakpoint "test")
```

---