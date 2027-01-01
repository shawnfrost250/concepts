## Where I Noticed the Gap
* I was trying to intercept GitHub's callback function for a test ([CLICK ME](https://github.com/shawnfrost25/prolepsis/blob/main/internal/handler/github/callback_test.go)) when I realized that I had no idea how to intercept a function. While investigating, I learned that the key to intercepting certain functions is understanding the interfaces behind them and, more importantly, what those interfaces expect in order to be satisfied.

## The Problem
* I always thought of interfaces as some kind of closures, or perhaps a globally declared set of functions. However, that interpretation didn't make much sense, especially since ordinary functions can already be declared globally. I also assumed that interfaces were primarily something used internally by libraries, so I never really bothered to learn them.
* That's where I noticed the gap: **I was overlooking one of the fundamental concepts that makes function interception and dependency substitution possible in Go.**

## Underlying Concept / How It Works
* I was treating interfaces as some sort of *Function 2.0*, when their actual purpose is entirely different. An interface defines a **contract**: a set of method signatures that a type must implement to satisfy that interface. In other words, an interface specifies what a type must be able to do, rather than how it should do it. This is what makes interception possible.
* Instead of depending on one specific implementation, a function can depend on an interface. As long as our replacement implementation satisfies the interface's requirements, we can substitute it for the original implementation. The correct mental model isn't:
* "Interfaces are just globally declared closures."
It's:
* "An interface defines a contract. Any type that satisfies that contract can be used wherever that interface is expected."
* "An interface has two values: a static value and a dynamic value".

## Workflow / Lifecycle (Diagram)

//

## Example Code and Explanation
Here, we'll look at how Go's `net/http` package allows us to intercept outgoing HTTP requests through `http.RoundTripper`.
```go
// The interface responsible for handling outgoing HTTP requests.
type RoundTripper interface {
    RoundTrip(*Request) (*Response, error)
}
```
* Let's break down what this means.
* * This interface defines a single method: `RoundTrip`.
* * It expects:
    * A pointer to an `http.Request` as its input.
    * A pointer to an `http.Response` as its output.
    * An `error` to indicate whether something went wrong.
* But how does this interface actually help us intercept requests? - **It's the contract that makes interception possible in the first place.** The `http.Client` doesn't need to know the exact implementation responsible for sending the request. It only needs something that satisfies the `RoundTripper` interface. That means we can provide our own implementation of `RoundTripper`, receive the outgoing request, inspect or modify it, and return a response without necessarily making a real network request. In other words, we can replace the original HTTP transport with our own implementation, as long as it satisfies the interface. That's the underlying mechanism that allows us to intercept HTTP requests in tests.

## What I Still Don't Understand

//

## Practical Example
### EASY
* **Exercise:**
```go
type Product struct {
    Price int
}

func (p Product) GetPrice() int {
    return p.Price
}

type Priced interface {
    GetPrice() int
}

func main() {
    product := Product{Price: 100}

    var a Priced = product
    var b Priced = &product

    product.Price = 200

    var c Priced = product

    product.Price += 50

    fmt.Println(product.Price)
    fmt.Println(a.GetPrice())
    fmt.Println(b.GetPrice())
    fmt.Println(c.GetPrice())

    fmt.Printf("%T\n", a)
    fmt.Printf("%T\n", b)
    fmt.Printf("%T\n", c)
}
```
* **Step-by-step explanation:**
```go
// Types
* Product:
    1. GetPrice() int

* Priced:
    1. GetPrice() int

// Values
product {
    StaticType: Product
    Price: 100 -> 200 -> 250
}

a {
    StaticType: Priced
    DynamicType: Product
    DynamicValue: Product{Price: 100}
}

b {
    StaticType: Priced
    DynamicType: *Product
    DynamicValue: -> product
}

c {
    StaticType: Priced
    DynamicType: Product
    DynamicValue: Product{Price: 200}
}
```
* **Output:**
```go
250
100
250
200

Product
&Product
Product
```

## MEDIUM
* **Exercise:**
```go
type Wallet struct {
    Balance int
}

func (w Wallet) Read() int {
    return w.Balance
}

func (w *Wallet) Deposit(amount int) {
    w.Balance += amount
}

type Reader interface {
    Read() int
}

type Writer interface {
    Deposit(int)
}

type Manager interface {
    Reader
    Writer
}

func main() {
    w := Wallet{Balance: 100}

    var a Reader = w
    var b Reader = &w
    var c Manager = &w

    c.Deposit(50)

    var d Reader = c

    w.Deposit(25)

    // False - since "Writer"'s "Deposit" expects "*Wallet" to appear as contract
    x, ok1 := a.(Writer)
    // True - since b has "*Wallet" as value, and "Deposit" expects it with a pointer, it will let "Deposit" in the contract too
    y, ok2 := b.(Writer)

    if ok2 {
        y.Deposit(10)
    }

    fmt.Println(w.Balance)
    fmt.Println(a.Read())
    fmt.Println(b.Read())
    fmt.Println(c.Read())
    fmt.Println(d.Read())

    fmt.Println(ok1, ok2)
    fmt.Println(x == nil)

    fmt.Printf("%T\n", a)
    fmt.Printf("%T\n", d)
}
```
* **Step-by-step explanation:**
```go
// Types
* Wallet:
    1. Read() int

* *Wallet:
    1. Read() int
    2. Deposit(amount int)

* Reader:
    1. Read() int

* Writer:
    1. Deposit(int)

* Manager:
    1. Reader -> Read() int
    2. Writer -> Deposit(int)

// Values
w {
    StaticType: Wallet
    Balance: 100 -> 150 -> 175 -> 185
}

a {
    StaticType: Reader
    DynamicType: Wallet
    DynamicValue: Wallet{Balance: 100}
}

b {
    StaticType: Reader
    DynamicType: *Wallet
    DynamicValue: -> w
}

c {
    StaticType: Manager
    DynamicType: *Wallet
    DynamicValue: -> w
}

d {
    StaticType: Reader
    DynamicType: *Wallet
    DynamicValue: -> w
}

x {
    StaticType: Writer
    DynamicType: nil
    DynamicValue: nil
}

ok1 = false // Wallet doesn't implement Writer

y {
    StaticType: Writer
    DynamicType: *Wallet
    DynamicValue: -> w
}

ok2 = true // *Wallet implements Writer
```
* **Output:**
```go
185
100
185
185
185

false true
true

Wallet
*Wallet
```

### HARD
* **Exercise:**
```go
type CustomError struct {
    Code int
}

func (e *CustomError) Error() string {
    if e == nil {
        return "Unknown error"
    }

    return fmt.Sprintf("Error %d", e.Code)
}

// Returns *CustomeError if is not "fail" - else it return Code 500
func process(fail bool) error {
    var err *CustomError

    if fail {
        err = &CustomError{Code: 500}
    }

    return err
}

func inspect(value any) string {
    switch v := value.(type) {
    case nil:
        return "nil"
    case *CustomError:
        return v.Error()
    case error:
        return "Generic error"
    default:
        return "Unknown type"
    }
}

// Starts at 0
func tracker() func(error) int {
    count := 0

    // Returns a closure that increments the count if the error is not nil
    return func(err error) int {
        if err != nil {
            count++
        }

        return count
    }
}

// Returns 10, but the deferred functions will modify the result before returning it (to 30)
func execute() (result int) {
    defer func() {
        result *= 2
    }()

    defer func() {
        result += 5
    }()

    return 10
}

func main() {
    a := process(false)
    b := process(true)

    var c error

    d := tracker()
    e := d

    fmt.Println(a == nil)
    fmt.Println(b == nil)
    fmt.Println(c == nil)

    fmt.Println(inspect(a))
    fmt.Println(inspect(b))
    fmt.Println(inspect(c))

    fmt.Println(d(a))
    fmt.Println(e(b))
    fmt.Println(d(c))

    x, ok := a.(*CustomError)

    fmt.Println(x == nil, ok)
    fmt.Println(execute())

    fmt.Printf("%T\n", a)
}
```
* **Step-by-step explanation:**
```go
// Types
* *CustomError:
    1. Error() string

* error:
    1. Error() string

* any:
    Empty interface

// Values
a {
    StaticType: error
    DynamicType: *CustomError
    DynamicValue: nil
}

b {
    StaticType: error
    DynamicType: *CustomError
    DynamicValue: -> CustomError{Code: 500}
}

c {
    StaticType: error
    DynamicType: nil
    DynamicValue: nil
}

// Type switches
inspect(a) -> case *CustomError -> "Unknown error"
inspect(b) -> case *CustomError -> "Error 500"
inspect(c) -> case nil -> "nil"

// Closures
Closure1 {
    count: 0 -> 1 -> 2
}

d {
    StaticType: func(error) int
    Value: -> Closure1
}

e {
    StaticType: func(error) int
    Value: -> Closure1
}

d(a) -> 1 // Interface contains a typed nil
e(b) -> 2 // Interface contains a non-nil pointer
d(c) -> 2 // Interface is nil

x {
    StaticType: *CustomError
    Value: nil
}

ok = true // DynamicType of a matches *CustomError

execute() {
    result: 10 -> 15 -> 30

    1. return 10
    2. result += 5
    3. result *= 2
    4. Return control to the caller
}
```
* **Output:**
```go
false
false
true

"Unknown error"
"Error 500"
"nil"

1
2
2

true true
30

*CustomError
```