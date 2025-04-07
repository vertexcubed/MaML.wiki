## Toplevel

MaML files consist of a series of toplevel declarations, as if you were entering them in the command-line. These can be module definitions, type definitions, let statements, infix statements, etc.

### Example

```ocaml
type 'a my_type = A of 'a * 'a | B of bool

let func x = x + 5

let _ = print (func 2)
```

## Whitespace

ML languages are whitespace agnostic. This means you can split expressions into multiple lines in any way you see fit.

```ocaml
let x = 2 + 3 * 4 + 5
let y =
  2 +
    3 * 4
  + 5
(* These two expressions are syntactically identical*)
```
## Expressions

Like other ML languages, MaML is an expression based language, meaning everything returns a value. An expression can be a primitive such as `int`, `bool`, and `string`, an if statement, a let declaration, and many, many more.

## Builtin types

The builtin primitive types in MaML are `int`, `float`, `char`, `string`, `bool`, and `unit`. All `int`s are 64-bit, and functionally equivalent to `long`s in Java. Unit literals are represented by the literal `()`.

### Operators

MaML does *not* have operator overloading, meaning the `+` operator only works on integers. To do arithmetic on floats, use `+.`, `-.`, `*.`, and `/.` instead.

## Let expressions

There are two main types of let statements: toplevel lets, and local lets. Toplevel lets have the syntax `let <iden> = <expr>` while local lets have the syntax `let <iden> = <expr> in <expr>`.

### Example

```ocaml
let main =
  let x = 2 in
  let y = 3 in
  print (x + y) (* prints 5 *)
```

## Functions

Functions can be declared as either anonymous functions using the `fun` keyword, or in let statements. Functions are *first class citizens*, meaning they can be passed as arguments into other functions or stored in variables. To apply values to functions, simply write the arguments right after the function name.

### Example

```ocaml
let add_two x y = x + y
let anon = fun x -> x * 7

let _ = add_two 5 7
let _ = anon 12
```

### Function currying

In ML-like languages, functions are *curried*. This means that the function `fun x y z -> ...` is equivalent to `fun x -> fun y -> fun z -> ...`. This allows for functions to be partially applied, among other features.

### Eager evaluation

In MaML, expressions are evaluated as soon as they're defined and declared. This means function arguments are evaluated before the function itself is called.

## Conditionals

If statements follow the syntax `if <expr> then <expr> else <expr>`. The first conditional must be a boolean, and each branch must have the same type.

### Example

```ocaml
let main x = if x < 0 then 2 + 3 else 4 + 5
```

## Recursion

Recursion is a core part of ML languages, and thus is also present in MaML. For a function to be recursive, it must be declared as such with the `rec` keyword.

### Example

```ocaml

let rec factorial n =
  if n <= 1 then 1
  else n * factorial (n - 1)

let _ = factorial 5 (* evaluates to 120 *)
```

## Tuples

MaML supports N-Tuples. Their types are denoted using `*` to separate each type in the tuple.

### Example
let x = ("a", true, 5) (* type string * bool * int *)

## Algebraic Data Types (ADTs)

Algebraic data types can be declared using the `type` keyword. Like in other ML languages, they can carry data, and behave similar to enumerated types / enums in other languages in the sense that you declare all "variants" of the type.

```ocaml
type my_type = A | B of int | C of int -> bool
```

### Polymorphic types

ADTs can be made polymorphic, meaning they can carry generic types.

```ocaml
type 'a option = Some of 'a | None

let a = Some 5 (* has type int option *)
let b = None (* has type 'a option *)
```

## Pattern matching

In order to destruct ADTs, you have to use pattern matching, using the `match <expr> with ... end` syntax.

```ocaml

let get_or_default x d =
  match x with
  | Some s -> s
  | None -> d
  end (* Different from OCaml syntax, rememeber to use end to delimit match statements! *)

let _ = get_or_default (Some 5) 1 (* 5 *)
let _ = get_or_default None "meow" (* "meow" *)

```

Read the page on patterns for more information.

## Custom infix functions

Like in Standard ML, you can define custom infix functions with the `infix` keyword, followed by its precedence level, and the function. Infix functions *must* take two inputs.

To define a function's associativity, use `infix` for left associative, `infixr` for right associative, and `nonfix` for non-associative. You *cannot* have two functions of different associativities with the same precedence.

```ocaml

let ++ = x + y + y

infix 5 ++

let _ = 1 ++ 3 (* evaluates to 7 *)
```

The default precedence levels are shown here. Higher precedences are binded *tighter*, meaning they go first in order of operations (e.g. 1 + 2 * 3 = 1 + (2 * 3) )
|  Precedence   |        Names         | Associativity |
| ------------- | -------------------- | ------------- |
| 0             | \|\|                 | Right         |
| 1             | &&                   | Right         |
| 2             | =, !=, <=, >=, <, >  | Left          |
| 3             | +, -                 | Left          |
| 4             | *, /, %              | Left          |