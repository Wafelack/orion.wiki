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
(print (fs:exists? ".")) ; true
```

---

## readDir

- @name: fs:readDir
- @args:
  - path: the directory to read
- @returns: list
- @details: Reads a directory recursively.

### Example

```lisp
(print (@ (fs:readDir ".") 0)) ; .git
```

---

## readFile

- @name: fs:readFile
- @args:
  - file: the file to read
- @returns: string
- @details: Reads a file into a string.
- @panics:
  - Insufficient permissions to read the file.

### Example

```lisp
(print (fs:readFile "src/main.rs")) ; fn main() {\n\tprintln!("Hello, World !");\n}
```

---

## writeFile

- @name: fs:writeFile
- @args:
  - file: the file to write
  - mode: the mode to use (**a**ppend or **w**rite)
  - toWrite: the string to write
- @returns: bool
- @details: Writes a string into a file.
- @panics:
  - Insufficient permissions to write in the file.

### Example

```lisp
(print (fs:writeFile "not_existent.txt" "a" "bar")) ; false
```