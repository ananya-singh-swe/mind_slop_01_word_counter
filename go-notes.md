# Learning GO through BrainSlop

## Resources:
[The Go Programming Language Specification](https://go.dev/ref/spec)
[Go by Example](https://gobyexample.com/)

## Running the program
- **go run main.go** : compiles and executes the program directly.
- **go build main.go** : compiles the program into an executable called main.
- **./main** : executes the compiled binary.

## Initializing File
```go
package main

import "fmt"

func main () {
	fmt.Println("hello world")
}
```
### Understanding the basic structure
- **package main** : declares an executable Go package.
- **import "fmt"** : imports the standard library package for formatted input and output.
- **func main()** : entry point where program execution begins.
- **fmt.Println()** : prints values followed by a newline.
