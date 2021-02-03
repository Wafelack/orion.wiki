# std:math

Documentation for the standard math fonctions

## PI

- @name: math:PI
- @value: 3.1415926535897932384626423832795028841971693993751058209749445923

## odd

- @name: math:odd
- @args:
  - n (int): the number
- @returns: bool
- @details: Checks if a number is odd

### Example:

```lisp
(print (math:odd 4)) ; false
```

---

## cos

- @name: math:cos
- @args:
  - n (float): the number
- @returns: float
- @details: Returns the cosine of a number (radians)

### Example:

```lisp
(print (math:cos 60.)) ; 0.49999967
```

---

## sin

- @name: math:sin
- @args:
  - n (float): the number
- @returns: float
- @details: Returns the sine of a number (radians)

### Example:

```lisp
(print (math:sin 30.)) ; 0.5000002
```

---

## tan

- @name: math:tan
- @args:
  - n (float): the number
- @returns: float
- @details: Returns the tangent of a number (radians)

### Example:

```lisp
(print (math:tan 45.)) ; 1.0000006
```

---

## acos
- @name: math:acos
- @args:
  - n (float): the number
- @returns: float
- @details: Returns the arc cosine of a number (radians)

### Example:

```lisp
(print (math:acos 0.49999967)) ; 59.9999978
```

---

## asin

- @name: math:asin
- @args:
  - n (float): the number
- @returns: float
- @details: Returns the arcsine of a number (radians)

### Example:

```lisp
(print (math:asin 0.5000002)) ; 30.0000021
```

---

## atan

- @name: math:atan
- @args:
  - n (float): the number
- @returns: float
- @details: Returns the arctangent of a number (radians)

### Example:

```lisp
(print (math:atan 1.0000006)) ; 44.99999967
```

---

## max

- @name: math:max
- @args:
  - a (float): the number
  - b (float): the second number
- @returns: float
- @details: Returns the greater number between to numbers

### Example:

```lisp
(print (math:max 2 3)) ; 3
```

---

## min

- @name: math:min
- @args:
  - a (float): the number
  - b (float): the second number
- @returns: float
- @details: Returns the lower number between to numbers

### Example:

```lisp
(print (math:min 2 3)) ; 2
```

---

## range

- @name: math:range
- @args:
  - a (int): the starting number
  - b (int): the end number
- @returns: list
- @details: Returns a list with all the numbers >= a and < b

### Example:

```lisp
(print (math:range 0 3)) ; [0, 1, 2]
```

---

## sqrt

- @name: math:sqrt
- @args:
  - n (float): the number
- @returns: float
- @details: Returns the square root of a number

### Example:

```lisp
(print (math:sqrt 196.)) ; 14
```

---


## pow

- @name: math:pow
- @args:
  - n (float): the number
  - p (int) : the powe
- @returns: float
- @details: Returns n^p

### Example:

```lisp
(print (math:pow 2. 8)) ; 256
```

---

## initRng

- @name: math:initRng
- @args:
  - (optional) seed (int): The seed for the pseudo random number generator
- @returns: nil
- @details: Initializes the pseudo random number generator

### Example:

```lisp
(math:initRng 19022007)
```

---

## rand

- @name: math:rand
- @args:
  - min (int): the minimum number
  - max (int): the maximum number
- @returns: int
- @details: Returns a pseudo random number with min <= n <= max

:warning: This **must not** be used for cryptographic or security usage.

### Example:

```lisp
(math:initRng)
(print (math:rand 0 100))
```

---