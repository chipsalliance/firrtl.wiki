# Transform Writing Manual

# Understanding the Firrtl Datastructure

This page describes the common FirrtlNodes. Its implementation can be found in [firrtl/src/main/scala/firrtl/ir/IR.scala](https://github.com/ucb-bar/firrtl/blob/master/src/main/scala/firrtl/ir/IR.scala). For more detail please refer to [firrtl/src/main/scala/firrtl/ir/IR.scala](https://github.com/ucb-bar/firrtl/blob/master/spec/spec.pdf)

The Firrtl datastructure is an AST (abstract syntax tree) describing a digital circuit, with a corresponding concrete syntax that is human-readable. The following examples show examples of concrete syntax parsed into the Firrtl AST.

Many Firrtl nodes contain an `info: Info` field, which the parser can either insert file information like line number and column number, or insert a `NoInfo` token. For clarity and simplicity, the following examples will all insert a `NoInfo` token.

## Circuit
Circuit is the root node of any Firrtl datastructure. There is only ever one Circuit, and that Circuit contains a list of module definitions and the name of the top-level module.

#### FirrtlNode Declaration
```scala 
Circuit(info: Info, modules: Seq[DefModule], main: String)
```

#### Concrete Syntax
```
circuit Adder:
  ... //List of modules
```
#### In-memory Representation
```scala
Circuit(NoInfo, Seq(...), "Adder")
```

## Module

Modules are the unit of modularity within Firrtl and are never directly nested (declaring an instance of a module has its own concrete syntax and AST representation). Each Module has a name, and a list of ports, and a body containing its implementation.

#### FirrtlNode declaration
```scala
Module(info: Info, name: String, ports: Seq[Port], body: Stmt) extends DefModule
```

#### Concrete Syntax
```
module Adder:
  ... // list of ports
  ... // statements
```
#### In-memory representation
```scala
Module(NoInfo, "Adder", Seq(...), )
```

## Port
A port defines part of a Module's io, and has a name, direction (input or output), and type.

#### FirrtlNode Declaration
```scala
class Port(info: Info, name: String, direction: Direction, tpe: Type)
```
#### Concrete Syntax
```
input x: UInt
```

#### In-memory representation
```scala
Port(NoInfo, "x", INPUT, UIntType(UnknownWidth))
```

## Statement
A statement is used to describe the components within a module and how they interact. Below are some commonly used statements:

### Block of Statements
A group of statements. Commonly used as the body field in a Module declaration.

### Wire Declaration
A wire declaration, containing a name and type.
#### FirrtlNode declaration
```scala
DefWire(info: Info, name: String, tpe: Type)
```
#### Concrete syntax
```
wire w: UInt
```
#### In-memory Representation
```scala
DefWire(NoInfo, "w", UIntType(UnknownWidth))
```

### Register Declaration
A register declaration, containing a name, type, clock signal, reset signal, and reset value.
#### FirrtlNode decalration
```scala
DefRegister(info: Info, name: String, tpe: Type, clock: Expression, reset: Expression, init: Expression)
```
### DefRegister
### DefMemory
### DefNode
### Connect
### IsInvalid
### EmptyStmt

After parsing, we return a in-memory datastructure consisting of the following Scala case classes (defined in [firrtl/src/main/scala/firrtl/ir/IR.scala](https://github.com/ucb-bar/firrtl/blob/master/src/main/scala/firrtl/ir/IR.scala):
`Circuit(info: Info, modules: Seq[DefModule], main: String)`
`Module(info: Info, name: String, ports: Seq[Port], body: Stmt)`
`Port(info: Info, name: String, direction: Direction, tpe: Type)`
`Block(stmts: Seq[Stmt])`
`Connect(info: Info, name: String, value: Expression)`
`Ref(name: String, tpe: Type)`

```
Circuit(NoInfo, Seq(Module(NoInfo, Seq(Port(NoInfo, )), "Adder")
```

## Traversing a Circuit

### The map function

### Pre-order traversal

### Post-order traversal

### A simple example

## Basic Compiler Description

## Stages of Compilation

## Common Idioms

Adding a node
Deleting a node
Add a Primop
Swap a statement
Map

## Adding a Custom Transform

## Useful Utilities

##