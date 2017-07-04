# Welcome to the JwIUtils wiki!

JwIUtils is a Java utility library. I add features and improve them when I need, but I'm accepting requests.


# Annotations

#### Generated
Marker annotation of generated elements.

#### Immutable
Marker annotation to inform developers that the provided data structure is immutable, for example: `@Immutable List<String> list`.

#### Named
Name provider annotation.

# Array Utilities

`ArrayUtils` class provides a set of utilities for arrays, such as expanding array, adding elements to array, removing elements from array. Same utilities are provided for both `Object Arrays` and `Primitive Arrays`. Note: Primitive Array version was generated using my own class template replacer which was not released yet. Do not send `PR` requesting change to them, request changes only for `Object Array` version and I will update generated methods.

## Primitive Array Converters

`PrimitiveArrayConverter` provides a set of conversions between primitive types and boxed versions.

# Collection Utilities

`Collections3` provides a set of factory methods to create Java Mutable Lists with a predefined set of elements.

# Collection Views

`collection.view` provides utilities to create delegated collection views and collection mapping.

#### Views

JwIUtils provides 3 (three) types of views:

- CollectionView
- ListView
- SetView

#### Creating views

##### Simple view

```java
List<String> list = new ArrayList<>();

List<String> view = ViewCollections.list(list);

view.add("A");

asserTrue(list.contains("A"));
```

##### Add and remove delegated view:

```java
Set<String> set = new HashSet<>();

ViewSet<String, String> view = ViewCollections.setMapped(set, (s, stringIterator) -> IteratorUtil.single(s),
        s -> s.length() > 2 && set.add(s),
        set::remove);

view.add("ViewSet");
view.add("V");

assertTrue(set.size() == 1); // [ViewSet]
```

Obs: For Lists, some work is needed because index based methods are delegated to `ListIterator` instead of to provided `Predicate`.

##### Mapped View
```java
Set<String> set = new HashSet<>();

ViewSet<String, Integer> view = ViewCollections.setMapped(set,
        (s, stringIterator) -> IteratorUtil.mapped(s, stringIterator, Integer::parseInt),
        i -> i % 2 == 0 && set.add(i.toString()),
        i -> set.remove(i.toString()));

view.add(5);
view.add(10);
view.add(90);

Assert.assertTrue(set.size() == 2); // [10, 90]
```

##### Mapped View List

As `index` operations are delegated to `ListIterator` instead of delegated to `Predicate`, we provide an abstract `DelegatedListIterator` which can be sub-classed and allows you to handle all `ListIterator` operations.

See an example:

```java
List<String> list = new ArrayList<>();

Predicate<Integer> addPred = i -> list.add(i.toString());
Predicate<Integer> removePred = i -> list.remove(i.toString());
IntObjConsumer<Integer> set = (i, element) -> list.set(i, element.toString());

ViewList<String, Integer> view = ViewCollections.listMapped(list,
        (s, stringIterator) -> new DelegatedListIterator<Integer>() {
            ListIterator<Integer> delegate = IteratorUtil.mapped(s, stringIterator, Integer::parseInt, Object::toString);

            @Override
            public void add(Integer integer) {
                addPred.test(integer);
            }

            @Override
            public void set(Integer integer) {
                int index = this.getDelegate().nextIndex() - 1;
                set.accept(index, integer);
            }

            @Override
            protected ListIterator<Integer> getDelegate() {
                return delegate;
            }
        },
        addPred,
        removePred);

for (int i = 0; i < 20; ++i)
    view.add(i);

ListIterator<Integer> iterator = view.listIterator();

while (iterator.hasNext()) {
    int next = iterator.next();

    if(next % 2 != 0)
        iterator.set(next - 1);
}

Assert.assertEquals("[0, 0, 2, 2, 4, 4, 6, 6, 8, 8, 10, 10, 12, 12, 14, 14, 16, 16, 18, 18]", list.toString());
```

Obs: Always cache the `delegate` Iterator, if you return a new one in `getDelegate()` then the code will fall through an infinite loop.

#### View Iterators

JwIUtils Views uses `Iterators` to map values and delegates `add` and `remove` calls to a `Predicate<Y>`, this does not applies to methods of `List<E>` which receives `int index`, these operations are delegated to `ListIterator`.

##### Map Iterator

JwIUtils provides a set of utilities for `Iterator` which can be found in `IteratorUtil`, one of them is `mapped`, this `Iterator` allows you to map incoming values `E` to values of type `Y`, note that `mapped` iterators is not the same as `mappedIterator` and `mappedListIterator`, `mapped` iterators are designed to be used only with `ViewCollections` because them only iterate over the provided `value` and only uses received `Iterator` to delegate some methods such as `remove()`, `add(E)`, `set(E)`.

# Iterators

`IteratorUtil` class provides some utilities to work with `Iterators`, some of them should only be used in `CollectionViews`

#### Array Iterator

`IteratorUtil.ofArray(E...)` creates an `Iterator` which iterates over array by index. This `Iterator` does not support removal operations.

#### Iterator to List

`IteratorUtil.toList(Iterator<E>)` Iterates over all remaining elements of `iterator` and adds them to an `ArrayList`.

#### Single Iterator

`IteratorUtil.single(E)`, `IteratorUtil.singleSupplied(Supplier)` and `IteratorUtil.singleListIterator(E)` creates a single element Iterator.

#### Supplied Iterator

`IteratorUtil` also provides supplied iterators, there are 3 (three) types of supplied iterators (with variants for `Iterator` and `ListIterator`):

##### `Single Supplied`

Only one element is read from `Supplier` and only when `next()` is called, for `ListIterator`, the element is cached before first call to `next`.

##### `Amount Supplied`

Only `n` elements are readed from `Supplier` and only when `next()` is called, and for `ListIterator` all elements are cached, so `reverse-iteration` still possible. Call to `next()` immediatelly before `previous()` will return cached element instead of getting from `Supplier`.

##### `Has Next Delegated Supplied`

Same as `Amount Supplied`, but instead of relying on a fixed `size`, this iterator relies on a `BooleanSupplier` which determines whether `Iterator` should continue iterating over supplied elements or not. Elements still cached for `reverse-iteration` through `ListIterator`.

#### Wrapper Iterators and Iterable

`IteratorUtils` provides some wrapper iterators to convert a `Iterator` into a limit `ListIterator` which only supports `hasNext`, `next` and `remove` and provides an interface called `ListIterable` and a wrapper to wrap both `Iterator` into a `Iterable` and `ListIterator` into a `ListIterable`

#### Add Check List Iterator

A special `Iterator` used in `SizedJavaList` which calls a `CRunnable` function when `add(E)` is called (before it is delegated to `wrapped` `ListIterator`).