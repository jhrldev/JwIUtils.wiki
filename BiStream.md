# **Attention**

Before we talk about `BiStream` I would like to say: this is not truly stream, unless you use `wrapper` version, but even if you use `wrapper` version, some operations will not be delegated to `Stream`.

# Attention²

These classes will be probably rewritten in 5.0.0.

# Walkable 

Rich iterator, which is used to walk from the start of a sequence to the end (normally backed by a `List`) and provide some operations such as `sort`, `distinct` and `map`.

# BiStream

BiStream is a stream designed to be used be Maps, this is not a truly stream, this is a helper stream which allow you to execute same operations as a `Stream` execute, but with special functions for maps (which receives and returns a pair instead of single element).

Examples:

```java
Map<String, Integer> myMap = MapUtils.mapOf(
        "A", 100, "B", 150, "C", 90, "D", 500, "E", 750, "F", 65
);

Map<String, Integer> collect = BiStreams.mapStream(myMap)
        .limit(4)
        .sorted((s, integer, t2, u2) -> u2.compareTo(integer))
        .collect(BiCollectors.toMap(LinkedHashMap::new));

Assert.assertEquals(4, collect.size());
Assert.assertEquals("{D=500, B=150, A=100, C=90}", collect.toString());
```

For default implementation (`WalkableNodeBiStream`) operations are evaluated eager. For `BiJavaStream` it depends, some operations are evaluated lazily because are delegate to `Stream`, other are evaluated eager because is implemented directly on `BiJavaStream`.

**Remember: Everything can change from 4.0.0 to 5.0.0, BiStream rewrite is on roadmap of 5.0.0**