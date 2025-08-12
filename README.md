# Simple Framework

A very simple Go framework to save your time when building web applications.

## Overview

Simple Framework (SF) is a lightweight wrapper around [Gin](https://github.com/gin-gonic/gin) and [XORM](https://xorm.io/xorm) that simplifies web application development in Go.

## Features

- **Simplified HTTP Server**: Easy setup with middleware support
- **Automatic Request Binding**: Binds URL parameters and request body to structs
- **Automatic Response Handling**: Converts return values to JSON responses
- **Generic CRUD Operations**: Ready-to-use database operations with minimal setup
- **Pre/Post Hooks**: Customize CRUD operations with hooks
- **Type Safety**: Leverages Go generics for type-safe operations

## Requirements

- Go 1.20 or higher (for generics support)

## Installation

```bash
go get github.com/SuperGod/sf
```

## Usage

### Basic Server

```go
package main

import (
    "github.com/SuperGod/sf"
    "github.com/gin-gonic/gin"
)

func main() {
    // Create a new server with optional middleware
    server := sf.NewServer(gin.Logger(), gin.Recovery())
    
    // Register a GET endpoint
    server.GET("/hello", func(c *gin.Context) (string, error) {
        return "Hello, World!", nil
    })
    
    // Start the server
    server.Run(":8080")
}
```

### CRUD Operations

The framework provides generic CRUD operations through the `Crud` type. Here's an example:

```go
package main

import (
    "github.com/SuperGod/sf"
    "github.com/gin-gonic/gin"
    "xorm.io/xorm"
    _ "modernc.org/sqlite"
)

// Define your model
type User struct {
    ID   int    `json:"id" xorm:"pk autoincr"`
    Name string `json:"name"`
    Age  int    `json:"age"`
}

func main() {
    // Create a new server
    server := sf.NewServer(gin.Logger(), gin.Recovery())
    
    // Setup database
    db, _ := xorm.NewEngine("sqlite", "test.db")
    
    // Setup CRUD operations for User model
    crud, _ := sf.HandleCrud[User](server, "/users", db)
    
    // Optional: Add custom pre/post hooks
    crud.SetCreateFn(
        func(ctx *gin.Context, user User) (User, error) {
            // Pre-create hook
            return user, nil
        },
        func(ctx *gin.Context, user User) (User, error) {
            // Post-create hook
            return user, nil
        },
    )
    
    // Start the server
    server.Run(":8080")
}
```

For more details, see the [`crud.go`](./crud.go) file and [`server.go`](./server.go) file.

### Automatic Request Binding

The framework provides automatic request binding through the `AutoBind` function:

```go
func MyHandler(c *gin.Context, req MyRequest) (MyResponse, error) {
    // req is automatically populated from:
    // - URL query parameters
    // - URL path parameters
    // - Request body (JSON, XML, form data)
    
    // Process the request...
    response := MyResponse{
        // ...
    }
    
    return response, nil
}
```

For more details, see the [`bind.go`](./bind.go) file.

## License

This project is open source. Please contact the author for license information.
