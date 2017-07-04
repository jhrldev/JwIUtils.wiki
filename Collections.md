# Collection Utilities

`Collections3` provides a set of factory methods to create Java Mutable Lists with a predefined set of elements.

# Special Collection

JwIUtils provides some special collections:

## SizedList

A List which only allows a fixed amount of elements, this list also supports `subList` (using `DynamicSizedList`)

## DynamicSizedList

Same as sized list, but suports dynamic sizes, this is used in `subList` implementation to retain `limit` capability without breaking semantics (and wrapped list).

## PredicateList

One of most old features, the interface was introduced on `04/07/2016` (and was called `IPredicateList`) but the default implementation was introduced on `24/06/2016`.

PredicateList is a type of list which only accepts elements that matches a `Predicate`, if you take a look inside the default implementation `PredicateArrayList` I sub-classed `ArrayList`, which actually is a thing which I avoid to do, and this is the main reason of deprecation.

## StaticList

Wow, this is old, exists since initial commit of project (on 17/02/2016), this class was deprecated recently, use **SizedList** instead.

This version (`StaticList`) is an array based Sized List, this was deprecated because:

- Is too old and is Array-Based (which is not bad, but would be better if it was a Wrapper)
- This is not based on `Java Collections Framework`, `StaticList` together with `StaticListSet`, `ListContainer` and `IndexedListContainer` are now deprecated and will be removed.
- Requires a base class to create the list to mimic reification.

# Map Utilities

`MapUtils` provide some methods to create maps.

# Special Maps

## ListHashMap

A simple `HashMap` which have a `List<V>` value type and provide helper methods to insert and remove.

## WeakValueHashMap

An implementation of `HashMap` which have weak values.

## TypedMap

An `Map` with stored values and their reified types.

### TempTypedMap

Suppors temporary keys.

### BackedTypedMap

A `TypedMap` implementation backed by another map.

### BackedTempTypedMap

A `TempTypedMap` implementation backed by another map.

### UnmodTypedMap

Read-only wrapper of `TypeMap`.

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

##### **Single Supplied**

Only one element is read from `Supplier` and only when `next()` is called, for `ListIterator`, the element is cached before first call to `next`.

##### **Amount Supplied**

Only `n` elements are readed from `Supplier` and only when `next()` is called, and for `ListIterator` all elements are cached, so `reverse-iteration` still possible. Call to `next()` immediatelly after `previous()` will return cached element instead of getting from `Supplier`.

##### **Has Next Delegated Supplied**

Same as `Amount Supplied`, but instead of relying on a fixed `size`, this iterator relies on a `BooleanSupplier` which determines whether `Iterator` should continue iterating over supplied elements or not. Elements still cached for `reverse-iteration` through `ListIterator`.

#### Wrapper Iterators and Iterable

`IteratorUtils` provides some wrapper iterators to convert a `Iterator` into a limit `ListIterator` which only supports `hasNext`, `next` and `remove` and provides an interface called `ListIterable` and a wrapper to wrap both `Iterator` into a `Iterable` and `ListIterator` into a `ListIterable`

#### Add Check List Iterator

A special `Iterator` used in `SizedJavaList` which calls a `CRunnable` function when `add(E)` is called (before it is delegated to `wrapped` `ListIterator`).