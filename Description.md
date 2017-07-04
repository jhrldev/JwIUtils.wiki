Stores description of signature of Java elements such as methods and fields.

Example:
```java
Description description = DescriptionUtil.from(DescriptionTest.class.getDeclaredMethod("test"));

String returnType = description.getType();
String[] parameterTypes = description.getParameterTypes();
```