# misc

Documentation for miscellanous functions in the standard library.

## typeof

- @name: typeof
- @args:
  - value: the value to get the type of
- @return: string
- @details: Returns the stringified type of the given value

### Example:

```lisp
(define a (lambda (x y) {(+ x y)}))
(print (typeof a)) # function
```

---

## import

- @name: import
- @args:
  - *files: the files to import
- @return: nil
- @details: Imports the given files.
- @panics:
  - Specified path does not exist.
  - Specified file contains errors.

### Example:

```lisp
(import "hash/sha256.orn")
(print (sha256:digest "foo")) # 2c26b46b68ffc68ff99b453c1d30413413422d706483bfa0f98a5e886266e7ae
```

---

## assert

- @name: assert
- @args:
  - var: the variable to assert
- @return: nil
- @details: If `var` is false, the program panics.
- @panics:
  - `var` is false
  - `var` is not of type `bool`

### Example:

```lisp
(assert (= (+ 4 5) 9)) # does nothing, because this is true
(assert (= (+ 4 5) 9.)) # panics, orion does not cast values