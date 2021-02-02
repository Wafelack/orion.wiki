# misc

Documentation for miscellanous functions in the standard library.

## typeof

- @name: typeof
- @args:
  - value (any): the value to get the type of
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
  - *files (*string): the files to import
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
  - var (bool): the variable to assert it's true
- @return: nil
- @details: If `var` is false, the program panics.
- @panics:
  - `var` is false
  - `var` is not of type `bool`

### Example:

```lisp
(assert (= (+ 4 5) 9)) # does nothing, because this is true
(assert (= (+ 4 5) 9.)) # panics, orion does not cast values
```

---

## static_cast

- @name: static_cast
- @args:
  - type (string): the type to cast the variable to
  - value (any): the value to cast
- @return: any
- @details: Casts a variable to another type

### Example:

```lisp
(define a 45) ; int
(define b (static_cast "bool" a)) ; bool
```

---