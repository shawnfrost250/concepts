## Why this topic
* Well, maps are extremely important, but honestly, they don't have so many problems as slices used to have, so you're pretty much safe from heavy abstraction and logical thinking. Yet we need them for interviews.

## Under the hood
* Well, maps don't differ much from slices in such aspect - they still point to something underneath - but it's not called "Backing Array" - it's called "Underlying Map". Let me show an example how it works (mock):
```go
a := map[string]int{
    "Plushies": 20,
    "Toys": 10,
}

b := a

b["Plushies"] -= 5

fmt.Println(a["Plushies"]) // 15
fmt.Println(b["Plushies"]) // 15

// Under the hood:
UM1 {
    "Plushies": 20,
    "Toys": 10,
}

a -> UM1
b -> UM1
```

## Learning basic interactions
* Unlike slices, maps work slightly differently - when we "clone" them or also their way of assigning values. Example:
```go
a := map[string]int{
    "Plushies": 20,
    "Toys": 10,
}

b := maps.Clone(a)

b["Plushies"] -= 5

fmt.Println(a["Plushies"]) // 20
fmt.Println(b["Plushies"]) // 15

// Under the hood:
UM1 {
    "Plushies": 20,
    "Toys": 10,
}
UM2 {
    "Plushies": 20 -> 15,
    "Toys": 10,
}

a -> UM1
b -> UM2
```
* Also, since we can assign values, just like pointers, we can also assign maps to each other - meaning that even if they point to different underlying maps, they will still point to the same values. Example:
```go
x := 20
y := 10

a := map[string]*int{
    "Plushies": &x,
    "Toys":     &y,
}

b := maps.Clone(a)

*b["Plushies"] -= 5

fmt.Println(*a["Plushies"]) // 15
fmt.Println(*b["Plushies"]) // 15

// Under the hood:
x = 20 -> 15
y = 10

UM1 {
    "Plushies" -> x,
    "Toys": -> y,
}

UM2 {
    "Plushies" -> x,
    "Toys": -> y,
}

a -> UM1
b -> UM2
```

## Practical Exercise
### Easy
* **Exercise:**
```go
func main() {
    a := map[string]int{
        "Alice": 10,
        "Bob":   20,
    }

    b := a

    b["Alice"] += 5
    a["Charlie"]++
    b["David"] = 0

    delete(a, "Bob")
    delete(b, "Eve")

    x, ok1 := a["Bob"]
    y, ok2 := b["David"]

    fmt.Println(a)
    fmt.Println(b)

    fmt.Println(x, ok1)
    fmt.Println(y, ok2)

    fmt.Println(len(a), len(b))
}
```
* **Step-by-step Explanation:**
```go
UM1 {
    "Alice": 10 -> 15
    "Bob": 20 -> Deleted
    "Charlie": 1
    "David": 0
}

a -> UM1
b -> UM1
```
* **Output:**
```go
"Alice": 15
"Charlie": 1
"David": 0

"Alice": 15
"Charlie": 1
"David": 0

0 false
0 true

3 3
```

### MEDIUM
* **Exercise:**
```go
type Product struct {
    Name  string
    Stock int
}

func purchase(inventory map[string]Product, id string) {
    product, ok := inventory[id]
    if !ok {
        return
    }

    product.Stock--
    inventory[id] = product
}

func main() {
    a := map[string]Product{
        "A": {"Shiori", 10},
        "B": {"Hinako", 20},
    }

    b := a
    c := maps.Clone(a)

    purchase(b, "A")
    purchase(c, "B")
    purchase(a, "C")

    item := b["B"]
    // item -> just a struct, not a map - so no UM (meaning it remains as it)
    item.Stock -= 5

    c["A"] = item

    b = maps.Clone(c)

    delete(a, "B")

    purchase(b, "A")
    purchase(c, "A")

    fmt.Println(a)
    fmt.Println(b)
    fmt.Println(c)

    fmt.Println(item)
    fmt.Println(len(a), len(b), len(c))

    fmt.Println(b["A"] == c["A"])
}
```
* **Step-by-step explanation:**
```go
UM1 {
    "A": {
        "Shiori": 10 -> 9,
    }
    "B": {
        "Hinako": 20 
    } -> Deleted
}

UM2 {
    "A": {
        "Hinako": 15 -> 14
    }
    "B": {
        "Hinako": 20 -> 19
    }
}

UM3 {
    "A": {
        "Hinako": 15 -> 14
    }
    "B": {
        "Hinako": 20 -> 19
    }
}

a -> UM1
b -> UM1 -> UM3
c -> UM2
```
* **Output:**
```go
"A": {Shiori 9}
"A": {Hinako 14} "B": {Hinako 19}
"A": {Hinako 14} "B": {Hinako 19}

{Hinako 15}
1 2 2

true
```

### HARD
* **Exercise:**
```go
func update(m map[string]*int, key string) {
    if p, ok := m[key]; ok && p != nil {
        *p += 10
    }
}

func main() {
    x := 10
    y := 20
    z := 30

    a := map[string]map[string]*int{
        "A": {
            "X": &x,
            "Y": &y,
        },
        "B": {
            "Z": &z,
        },
    }

    b := maps.Clone(a)

    update(b["A"], "X")

    b["A"]["Y"] = &z

    b["B"] = maps.Clone(a["B"])

    update(b["B"], "Z")

    c := maps.Clone(b["A"])

    c["X"] = &y
    *c["Y"] += 5

    delete(a["A"], "X")

    update(c, "X")

    clear(a["B"])

    fmt.Println(x, y, z)

    fmt.Println(*a["A"]["Y"])
    fmt.Println(*b["A"]["Y"])
    fmt.Println(*b["B"]["Z"])

    fmt.Println(*c["X"], *c["Y"])

    fmt.Println(len(a["A"]), len(b["A"]))
    fmt.Println(len(a["B"]), len(b["B"]))

    fmt.Println(a["A"]["X"] == nil)
    fmt.Println(a["B"] == nil)

    fmt.Println(c["Y"] == b["B"]["Z"])
    fmt.Println(c["X"] == b["A"]["Y"])
}
```
* **Step-by-step explanation:**
```go
UM1 {
    "A" → UM2
    "B" → UM3
}

UM2 {
    "X" → x → Deleted
    "Y" → y → z
}

UM3 {
    "Z" → z → Deleted (clear)
}

UM4 {
    "A" → UM2
    "B" → UM3 → UM5
}

UM5 {
    "Z" → z
}

UM6 {
    "X" → x → y
    "Y" → z
}

a → UM1
b → UM4
c → UM6
```