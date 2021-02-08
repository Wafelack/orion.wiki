# std:collections

Documentation for the standard collections

## list

- @name: list
- @args:
  - *elements (*any):  the elements to add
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
  - *keys (*string): the keys of the object
  - *values (*any): the corresponding values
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
    - key (string): the key to add
    - value (any): the corresponding value
  - else
    - elem (any): the element to push
- @returns: list | object | string
- @details: pushes an element to the collection
- @panics:
  - collection is not of type `string`, `list` or `object`.
  - (lists only) Value isn't of the same type as the other list values.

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
  - collection (list | object | string): the collection to index
  - index (int): the index to search at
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
  - collection (list | string): the collection to pop
- @returns: list | string
- @details: returns the popped collection.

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
  - collection (list | string): the collection to get length of
- @returns: int
- @details: returns the collection's length.

## Example:

```lisp
(define foo (list 4 5 6))
(print (length foo)) ; 3
```

---

## foreach

- @name: foreach
- @args: 
  - coll (string | list | object): the colection to iterate over
  - func (lambda): the function to apply to every element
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
  - coll (list | string): the colection to slice
  - start (int): the starting index
  - end (int): the ending index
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

---

## some

- @name: some
- @args: 
  - val (any): The value to pack
- @returns: Option<any>
- @details: Returns Some(val)

## Example:

```lisp
(define a (some "bar"))
(print a); Some(bar)
```

---

## none

- @name: none
- @returns: Option<any>
- @details: Returns None

## Example:

```lisp
(define a (none))
(print a); None
```

---

## unwrap

- @name: ?
- @args: 
  - opt (Option<any>): The variable to unwrap
- @returns: any
- @details: Returns the value contained in opt if it is Some
- @panics:
  - opt is None

## Example:

```lisp
(define a (some "foo"))
(print (? a)) ; foo
```

---

## unwrap_or

- @name: ?=>
- @args: 
  - opt (Option<any>): The variable to unwrap
  - val (any): The value to return if opt is None
- @returns: any
- @details: Returns the value contained in opt if it is Some or val if it is None

## Example:

```lisp
(define a (none))
(print (?=> a "foo")) ; foo
```

---