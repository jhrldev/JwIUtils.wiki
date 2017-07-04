# Default

`Default` class to be used in annotations to denote a `Default` type (or inferred type).

# Either

A class which can holder either a `Value of Type A` or a `Value of Type B`.

# IntNode

Associate a `int` key to a `V` value.

# Lazy

Lazy evaluation through Java 8 Lambdas.

# Named

Associates a `String` name to a `T` value.

# Node

Association of a `K key` to a `V value`

# Nothing

To be used in annotations to denote literally nothing.

# ObjectUtils

One of most old classes, serialize and deserialize objects to bytes and from bytes.

# Pair

Data class that holds a `Pair` of elements, there are 3 (three) types:

## ObjectPair

Hold a pair of object instance.

## SupplierPair

Hold two supplier and return elements supplied by them.

## LazyPair

Same as `SupplierPair`, but for `Lazy` evaluated expressions.

# Tristate

Tri-state enumeration: True, False or Unknown

# Try

Try utility, tries to run a lambda expression and returns an `Either` which holdes either `Throwable exception` if failed or `R result` if runned with success.

# TypedKey

Object used in `TypedMap` default implementations which holds `value type` in same container as `key`.

# Opt

Improved Optional with specialized version. (This does not means that they are optimized).

# Option

Options holder objects.

# Optional

OptionalCall and RequiredCall denotes builder methods which can be optionally called and methods which if is not called before object construction, the `build` method will throw an exception.

Require is a utility which throws an exception if there is no value in `Optional`.
