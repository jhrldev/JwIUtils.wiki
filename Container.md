Containers are object holders which can be mutated (or not), this can be used in lambdas, example:

```java
IntContainer index = new IntContainer(0);
list.forEach(s -> {
  System.out.println(String.format("Element: %s, Index: %d"), index.get());
  index.add();
})
```