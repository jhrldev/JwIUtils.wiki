# TypeInfo

Utility class which holds information about reified generic types.

Examples: 

`TypeInfo.builderOf(List.class).of(String.class).build() = List<String>`
`TypeInfo.builderOf(Map.class).of(String.class).of(Integer.class).build() = Map<String, Integer>`

You can also use `AbstractTypeInfo` to provide generic types: `new AbstractTypeInfo<Map<String, Integer>>() {}`

TypeInfo was not designed to support variance and type variable such as `TypeInfo<? extends String>` and `TypeInfo<T>` because `TypeInfo` was designed to carry only reified types, if you provide `AbstractTypeInfo<? extends String>`, TypeInfo will convert to `AbstractTypeInfo<String>` and if you provide `AbstractTypeInfo<? super String>` TypeInfo will convert to `AbstractTypeInfo<Object>` (yes, it breaks the semantic).

I also plan to write a class which support this.

# Invokable and Links

## Invokable

An element which can be invoked, such as fields, constructors, methods as well as lambdas (but we only provide factory methods for `Supplier` and `Function`, as `Invokable` is a `FunctionalInterface` you can use it as lambda).

## Link

Link is client of a `Invokable` (where, in this context, is the server), `Link` allows `instance bindind` to `Invokable` through wrappers, as well `Link naming`.

**Bind limitation**: Binding a `Link` to an instance always change the bind instance, currently is not possible to bind a link to more than one instance.

## Examples:

```java
Person person = new Person("Bob");
Invokable<String> invokable = Invokables.fromMethod(Person.class.getDeclaredMethod("getName"));

// This link can be used later to invoke the element
Link<String> link = Links.ofInvokable(invokable).bind(person);

// Example:
String name = link.invoke();

assertEquals("Bob", name);
```

## Naming links

```java
Links.named(link, "getName", TypeInfo.of(String.class));
``` 

Yes, you need to provide a name.

# Reflection

Utility class which provides a set of reflection utilities, such as `changeFinalField` and `value` (which searches for `valueOf(..)` and `parse*(..)` methods).