### Backend

Two Golang services, interacting with each other over gRPC:

- `core`, a gRPC server that handles the vast majority of application logic (including databases, sending emails, etc.)
- `gateway`, an HTTP RESTful API service that handles simple authentication and exposes `core` functionality. It does this by communicating with `core` over the gRPC interface offered.

This split allows us to focus on building the functional components of Pinpoint without tightly coupling it with what gets exposed to users.

### Frontend

- `frontend`, a ReactJS web application
- `client`, a JavaScript client library for the Pinpoint `gateway`

# Resources

- **Golang**
  - [Pointers](https://www.golang-book.com/books/intro/8)
    - [Go, Stack, and Heap](https://stackoverflow.com/questions/10866195/stack-vs-heap-allocation-of-structs-in-go-and-how-they-relate-to-garbage-collec)
  - [Data in Go](https://golang.org/doc/effective_go.html?#data)
  - [Structs & Interfaces](https://www.golang-book.com/books/intro/9)
  - [Packages](https://www.golang-book.com/books/intro/11)
  - [Concurrency](https://golang.org/doc/effective_go.html?#concurrency)
  - [Examples](https://gobyexample.com/) - lots of great short snippets here
- **DynamoDB**
  - [Guide & Overview](https://github.com/open-guides/og-aws#dynamodb)
  - [Best Practices](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html)
- **gRPC** - gRPC is a RPC framework. RPC stands for "Remote Procedure Call".
  - [Remote Procedure Call](https://web.cs.wpi.edu/~cs4514/b98/week8-rpc/week8-rpc.html)
  - [Intro to gRPC](https://grpc.io/docs/tutorials/basic/go.html)
  - [Service Definitions with Protobuf](https://grpc.io/docs/guides/concepts.html#service-definition)
  - [Protocol Buffers](https://opensource.google.com/projects/protobuf)
- **JavaScript**
  - [Intro to ES6](https://medium.com/sons-of-javascript/javascript-an-introduction-to-es6-1819d0d89a0f)
  - [Destructuring](https://hacks.mozilla.org/2015/05/es6-in-depth-destructuring/)
- **ReactJS** 
  - [Tutorial](https://reactjs.org/tutorial/tutorial.html)
- **SCSS/SASS**
  - [Example Usage](https://github.com/nwplus/nwhacks2019/tree/master/web)
  - [Official Intro](https://sass-lang.com/guide)
  - [Flexbox Cheatsheet](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)