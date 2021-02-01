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

## exit

- @name: sys:exit
- @args:
  - code: the exit code
- @returns: nil
- @details: Exits the program with the given code

### Example:

```lisp
(define foo (list 4 5 6))
(sys:exit 1)
(print "foo") ; not executed
```

---

## exec

- @name: sys:exec
- @args:
  - command: the command to execute
  - args: the arguments to pass to the command
- @returns: object
- @details: Executes a command with the given args

### Example:

```lisp
(define out (sys:exec "echo" (list "Hello")))
(print (@ out "stdout")) ; Hello\r\n\r\n
(print (@ out "status")) ; 0
```

---