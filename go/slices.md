## Why this topic
* It's not forced for you to become the master of slices, but they are necessary to understand, unless you want to pass a slice through a function and return the new one, but realize that the slice you've passed ended up getting changed too. You don't? - nice, then let's start with simple explanations how exactly a list works.

## Under the hood
* First thing that you should know what is that slices are structures, yes, they look like this (mock example):
```go
type Slice struct {
    Address *string
    Length int
    Capacity int
}
```
* Let me explain each, the biggest mental shift is one -> When you create a list, you declare it's length, capacity, and it will also create an address to something known as "Backing Array" (here the values will be stores) - think of the "Backing Array" as the original list - while the `Slice` struct will be the settings for it. Let me show you an example:
```go
package main

import "fmt"

func main() {
	a := []int{1, 2, 3} // Creates a struct as: Slice{ Address: "x100c", Length: 3, Capacity: 3 }
	b := a // Copies the same "Slice" struct you see above - meaning it points to the same Backing Array

	b[0] = 100 // Since 'b' points at the same Backing Array - changing it will change 'a' too

	fmt.Println(a) // output: [100 2 3]
	fmt.Println(b) // output: [100 2 3]
}
```
* Let me explain what length and capacity stand for:
* * **Length** -> How many values can you access to (if you put length to 2 and do `a[3]` - even though it may have capacity of 5 and have `[1, 2, 3, 4, 5]` - it will panic, since the maximum length is 2 - if length is 0 - it would've print `[]`)
* * **Capacity** -> How many values we allow to stay in the backing array before it will create another Backing Array.

## Practical Exercise
### Easy
* **Exercise:**
```go
func main() {
    a := []int{10, 20, 30, 40}
    b := a
    // For a[low:high]:
        // len(c) = high - low
        // cap(c) = cap(a) - low
    c := a[1:3]

    b[0] = 100
    c[1] = 200

    fmt.Println(a)
    fmt.Println(b)
    fmt.Println(c)

    fmt.Println(len(a), cap(a))
    fmt.Println(len(b), cap(b))
    fmt.Println(len(c), cap(c))
}
```
* **Step-by-step explanation:**
```go
// BA = BackingArray
BA1 {
    a = x(10) | 20 | x[30] | 40 / len 4 / cap 4
    b = 100[10] | 20 | x[30] | 40 / len 4 / cap 4
    c = 20 | 200[30] / len 2 / cap 3
}

* BA1:
    1. 10 -> 100
    2. 20
    3. 30 -> 200
    4. 40 
```
* **Output:**
```go
[100 20 200 40]
[100 20 200 40]
[20 200]
4 4
4 4
2 3
```

### MEDIUM
* **Exercise:**
```go
func main() {
    a := []int{10, 20, 30, 40, 50, 60}

    b := a[1:4]
    c := a[2:5:5]
    d := make([]int, 2, 5)

    b = append(b, 100)
    c = append(c, 200)

    n := copy(d, b)

    d = d[:4]
    d[2] = 300

    b[1] = 400
    c[0] = 500

    fmt.Println(a)
    fmt.Println(b)
    fmt.Println(c)
    fmt.Println(d)
    fmt.Println(n)
}
```
* **Step-by-step explanation:**
```go
BA1 {
    a = 10 | 20 | x[30] | 40 | x[50] | 60 / len 6 / cap 6
    b = 20  | 400[30] | 40 | 100[50] / len 3 -> 4 / cap 5
    c = 30 | 40 | x[50] / len 3 / cap 3 / -> BA3
}

BA2 {
    d = 20 | 30 | 300 | 0 / len 2 -> 4 / cap 5
}

BA3 {
    c = 500 | 40 | 100 | 200 / len 4 / cap 6
}

* BA1:
    1. 10
    2. 20
    3. 30 -> 400
    4. 40
    5. 50 -> 100
    6. 60
* BA2:
    1. 20
    2. 30
    3. 300
    4. 0
    5. 0
* BA3:
    1. 30 -> 500
    2. 40
    3. 100
    4. 200
    5. 0
    6. 0
```
* **Output:**
```go
[10 20 400 40 100 60] // a (len = 6) + BA1
[20 400 40 100] // b (len 4) + BA1
[500 40 100 200] // c (len 4) + BA3
[20 30 300 0] // d (len 4) + BA2
2 // n = 2
```

### HARD
* **Exercise:**
```go
func modify(s []int) []int {
    s[0] += 10
    s = append(s, 100)

    // b -> 12 3 4 100
    // b[1:] -> 3 4 100
    // b[:3] -> 12 3 4
    // after copy -> 12 12 3 4

    // c -> 22 3 4 100
    // c[1:] -> 3 4 100
    // c[:3] -> 22 3 4
    // after copy -> 22 22 3 4
    copy(s[1:], s[:len(s)-1]) // First arg (dst) -> write starting at 1: | Second arg (src) -> read these values :(last-1); overlap is safe in Go

    return s
}

func main() {
    a := []int{1, 2, 3, 4, 5, 6, 7, 8}

    b := a[1:4]
    c := a[2:5:5]

    d := modify(b)
    e := modify(c)

    d[1] = 200
    e[2] = 300

    b = append(b, 400)

    fmt.Println(a)
    fmt.Println(b)
    fmt.Println(c)
    fmt.Println(d)
    fmt.Println(e)

    fmt.Println(len(b), len(d))
    fmt.Println(&b[0] == &d[0])
    fmt.Println(&c[0] == &e[0])
}
```
- **Step-by-step explanation:**
```go
BA1 {
    a = 1 | x[2] | x[3] | x[4] | x[5] | 6 | 7 | 8 / len 8 / cap 8
    b = 12[2] | x[3] | x[4] | 400[5] / len 3 -> 4 / cap 7
    c = x[3] | x[4] | x[5] / len 3 / cap 3
    d = x[2] | 200[3] | 3[4] | x[5] / len 4 / cap 7
}

BA2 {
    e = 22[1] | 22[2] | 300[3] | 4[4] / len 4 / cap 6
}

* BA1:
  1. 1
  2. 2 -> 12
  3. 3 -> 12 -> 22 -> 200
  4. 4 -> 3
  5. 5 -> 100 -> 4 -> 400
  6. 6
  7. 7
  8. 8
* BA2:
  1. 22
  2. 3 -> 22
  3. 4 -> 3 -> 300
  4. 100 -> 4
  5. 0
  6. 0
```
- **Output:**
```go
[1 12 200 3 400 6 7 8]
[12 200 3 400]
[200 3 400]
[12 200 3 400]
[22 22 300 4]
4 4
true
false
```

### HARD (2x)
* My tolerance for slices is dirt low - I hate them, complex and annoying - so no MIKO difficulty - only HARD (twice)
* **Exercise:**
```go
func transform(s []int) []int {
    s[0] += 10

    s = append(s, 100)

    // b -> 12 3 4 100
    // b[:2] -> 12 3
    // b[1:3] -> 3 4
    // after copy: 3 4 4 100

    // c -> 14 4 100 100
    // c[:2] -> 14 4
    // c[1:3] -> 4 100
    // after copy: 4 100 100 100
    copy(s[:2], s[1:3])

    return s
}

func main() {
    a := []int{1, 2, 3, 4, 5, 6, 7}

    b := a[1:4:5]
    c := a[2:5:5]

    d := transform(b)
    e := transform(c)

    f := d[1:3]

    f = append(f, 200)

    e[0] = 300
    b[1] = 400

    copy(a[1:3], e[1:3])

    fmt.Println(a)
    fmt.Println(b)
    fmt.Println(c)
    fmt.Println(d)
    fmt.Println(e)
    fmt.Println(f)

    fmt.Println(len(b), cap(b))
    fmt.Println(len(d), cap(d))
    fmt.Println(len(f), cap(f))

    fmt.Println(&b[0] == &d[0])
    fmt.Println(&c[0] == &e[0])
    fmt.Println(&f[0] == &b[1])
}
```
* **Step-by-step explanation:**
```go
BA1 {
    a = 1 | 100[2] | 100[3] | x[4] | x[5] | 6 | 7 / len 7 / cap 7
    b = x[2] | x[3] | x[4] / len 3  / cap 4
    c = x[3] | x[4] | x[5] / len 3 / cap 3
    d = x[2] | x[3] | x[4] | x[5] / len 4 / cap 4
    f = x[3] | 4[4] | 200[5] / len 2 -> 3 / cap 3 
}

BA2 {
    e = 300 | 100 | 100 | 100 / len 4 / cap 6
}

* BA1:
    1. 1
    2. 2 -> 12 -> 3 -> 100
    3. 3 -> 4 -> 14 -> 400 -> 100
    4. 4 -> 4
    5. 5 -> 100 -> 200
    6. 6
    7. 7
* BA2:
    1. 4 -> 300
    2. 100
    3. 100
    4. 100
    5. 0
    6. 0
```
* **Output:**
```go
[1 100 100 4 200 6 7]
[100 100 4]
[100 4 200]
[100 100 4 200]
[300 100 100 100]
[100 4 200]

3 4
4 4
3 3

true
false
true
```