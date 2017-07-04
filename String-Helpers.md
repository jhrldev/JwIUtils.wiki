# ToStringHelper

Help with creation of `toString` methods, example:

```java
String s = ToStringHelper
        .defaultHelper("Map")
        .add("amount", 10)
        .add("name", "Cup")
        .toString();
```

# InJoiner

Mixes two `StringJoiner` into one.

A simple example can be found in `AbstractGrabber.java`:

```java
InJoiner inJoiner = new InJoiner(new StringJoiner(", ", "[", "]"),
        () -> new StringJoiner(", ", "-(", ")"));

for (int x = 0; x < this.allElementsSize(); ++x) {
    if (this.getBlacklistedIndexes()[x])
        inJoiner.joinSecond(this.get(x).toString());
    else
        inJoiner.joinFirst(this.get(x).toString());
}

return inJoiner.toString();
```

Which produces for `Grabber[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]` with excluded indexes `0, 1, 2, 3, 4` and `7`: `"[-(1, 2, 3, 4, 5), 6, 7, -(8), 9, 10]`

# JString

Have you ever tried `Groovy GString` or `Kotlin string interpolation`? I tried to implement something like this features in Java, this was just for fun, but I decided to not remove this class.

Example:

```java
List<Person> personList = new ArrayList<>();

personList.add(new Person("JonathanxD", Integer.MAX_VALUE));

Assert.assertEquals("First: JonathanxD", JString.of("First: ${personList.get(0).getName()}", "personList", personList).toString());
```

This was implemented via `SimpleStringExpression`, which parses `method` calls and `field` accesses and values are replaced by `JStringUtil.evaluate`.

Note that this was implemented just for fun, these classes was not written in the best way I can (because at the time I write them it was my best `:P`)