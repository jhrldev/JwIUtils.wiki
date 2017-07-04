Simple pattern matching:

```java
int input = 10;

OptObject<String> opt = When(When.STANDARD,
        input,
        Matches(k -> k % 2 == 0, k -> "Even"),
        Else(k -> "Odd")
);

Assert.assertEquals("Even", opt.getValue());
```