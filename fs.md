# std:fs

Documentation for fs functions

## exists?

- @name: fs:exists?
- @args:
  - file (string): the fs element to search for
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
  - path (string): the directory to read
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
  - file (string): the file to read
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
  - file (string): the file to write
  - mode (string): the mode to use (**a**ppend or **w**rite)
  - toWrite (string): the string to write
- @returns: bool
- @details: Writes a string into a file.
- @panics:
  - Insufficient permissions to write in the file.

### Example

```lisp
(print (fs:writeFile "not_existent.txt" "a" "bar")) ; false
```

---

## createFile

- @name: fs:createFile
- @args:
  - file (string): the file to create
- @returns: nil
- @details: Creates a file
- @panics:
  - Insufficient permissions to create the file.
  - The file already exists.

### Example

```lisp
(fs:createFile "foo")
```

---

## removeFile

- @name: fs:removeFile
- @args:
  - file (string): the file to create
- @returns: nil
- @details: Removes a file.
- @panics:
  - Insufficient permissions to remove the file.
  - The file doesn't exists.

### Example

```lisp
(fs:removeFile "foo")
```