A simple element grabbing utility, Grabbers are based on concept of blacklisted indexes and whitelisted indexes (but does not have a real whitelist).

Elements in same index as blacklisted index cannot be grabbed, and an `ExcludedElementIndexException` will be throw if you try to grab the element.

Withelist elements can be grabbed, when grabbed their indexes are included in `blacklist`

Example:

```java
List<Integer> of = Collections3.listOf(1, 2, 3, 4, 5, 6, 7, 8, 9);

Grabber<Integer> grabber = new ListGrabber<>(of);
    
grabber.grab(i -> i % 2 == 0); // Grab all even numbers. Results in: [1, 3, 5, 7, 9]

List<Integer> integers = grabber.collectRemainingToList(3); // Grab 3 elements from whitelist

System.out.println(integers); // Prints [1, 3, 5]

System.out.println(grabber.collectRemainingToList()); // Prints [7, 9]
```