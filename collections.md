# std:collections

Documentation for the standard collections

## list

- @name: list
- @args:
  - *elements:  the elements to add
- @returns: list
- @details: creates a list with the specified elements
- @panics:
  - Elements aren't of the same type

### Example:

```lisp
(define foo (list 4 5 6))
(print foo) ; [4, 5, 6]
```

---

## object

- @name: object
- @args: 
  - *keys: the keys of the object
  - *values: the corresponding values
- @returns: object
- @details: creates an object with the specified keys and values
- @panics:
  - Number of argumets is odd
  - Keys aren't of type `string`

## Example:

```lisp
(define foo (object "a" 5 "b" false)) # key: "a", value: 5 | key: "b", value: false
(print foo) ; {
            ;     a => 5,
            ;     b => false;
            ; }
```

---

## push

- @name: push
- @args: 
  - collection: the collection to edit
  - if `collection` is an object:
    - key: the key to add
    - value: the corresponding value
  - else
    - elem: the element to push
- @returns: list | object | string
- @details: pushes an element to the collection
- @panics:
  - collection is not of type `string`, `list` or `object`.

## Example:

```lisp
(var a (list 4 5))
(set a (push a 6))
(print a) ; [4, 5, 6]
```

---

## index

- @name: @
- @args: 
  - collection: the collection to index
  - index: the index to search at
- @returns: any
- @details: returns the element at position `index` in `collection`.
- @panics:
  - collection is not of type `string`, `list` or `object`.
  - index is out of bounds (or does not exists for `object`).

## Example:

```lisp
(define foo (object "a" 4 "b" false))
(print (@ foo "b")) # false
```


---

## pop

- @name: pop
- @args: 
  - collection: the collection to pop
- @returns: list | string
- @details: returns the popped collection.
- @panics:
  - collection is not of type `string` or `list` .

## Example:

```lisp
(var a (list 3 4))
(set a (pop a))
(print a) ; [3]
```


---

## length

- @name: length
- @args: 
  - collection: the collection to get length of
- @returns: int
- @details: returns the collection's length.
- @panics:
  - collection is not of type `string` or `list`.

## Example:

```lisp
(define foo (list 4 5 6))
(print (length foo)) ; 3
```

---

## foreach

- @name: foreach
- @args: 
  - coll: the colection to iterate over
  - func: the function to apply to every element
- @returns: nil
- @details: Iterates over the elements of a collection and applies a function to each.
- @panics:
  - Number of args is incorrect (1 arg for string | list and 2 args for object)

## Example:

```lisp
(var acc (list))
(define obj (object "a" 0 "b" 1 "c" 2))
(foreach obj (lambda (_ v) {
    (set acc (push acc v)) ; push the value onto acc
}))
(print acc) ; [0, 1, 2]
```

---

## slice

- @name: slice
- @args: 
  - coll: the colection to slice
  - start: the starting index
  - end: the ending index
- @returns: string | list
- @details: Gets a slice from a collection
- @panics:
  - The starting or ending index is out of bounds

## Example:

```lisp
(var res (list -1 0 1 2 3))
(set res (slice res 1 4))
(print res) ; [0, 1, 2]
```