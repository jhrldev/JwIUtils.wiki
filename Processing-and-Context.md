Processing utilities designed to be used in [CodeAPI](https://github.com/JonathanxD/CodeAPI/) (but was not).

Context holds current context of processing.

ContextHolder manage all contexts of the processing, and allow context analysis, such as throwing exceptions with context.

## Simple example from `ContextTest.java`

```java
public class ContextTest {

    @Test
    public void contextTest() {
        Context context = Context.create();

        a(context);

        Assert.assertTrue(context.getContexts().isEmpty());
        Assert.assertTrue(context.getAllContexts().size() == 3);

        List<ContextHolder> lifoAllContexts = context.getLifoAllContexts();

        Assert.assertEquals("c()", lifoAllContexts.get(0).getContext());
        Assert.assertEquals("b()", lifoAllContexts.get(1).getContext());
        Assert.assertEquals("a()", lifoAllContexts.get(2).getContext());
    }

    public void a(Context context) {
        context.enterContext("a()");
        this.b(context);
        context.exitContext("a()");
    }

    public void b(Context context) {
        context.enterContext("b()");
        c(context);
        context.printContext(true, true);
        context.exitContext("b()");
    }

    public void c(Context context) {
        context.enterContext("c()");
        context.exitContext("c()");
    }

}
```