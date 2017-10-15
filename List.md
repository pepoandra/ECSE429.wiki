## List
For this project deliverable, the following items from the *List* class will be tested.
* [The org.apache.commons.collections4.List package](https://commons.apache.org/proper/commons-collections/javadocs/api-release/org/apache/commons/collections4/list/package-summary.html)
* [The org.apache.commons.collections4.ListUtils class](https://commons.apache.org/proper/commons-collections/javadocs/api-release/org/apache/commons/collections4/ListUtils.html)

### List package
* **Required operations on a list** - This minimalistic set of operations will be used to reduce the number of test cases.
  * void add(E item)
  * void add(int pos, E item)
  * boolean contains(E item)
  * int size()
  * boolean isEmpty()
  * E get(int pos)
  * E remove(int pos)


* **Classes**
  * **Tested** - These classes are tested as they provide several types of implementations of lists.

    * FixedSizeList<E>
    * GrowthList<E>
    * LazyList<E>
    * NodeCachingLinkedList<E>
    * PredicatedList<E>
    * SetUniqueList<E>
    * TransformedList<E>
    * TreeList<E>
    * UnmodifiableList<E>


  * **Not Tested**
    * **Abstract classes** - They are not tested as they provide an interface and not an implementation of a collection.
      * AbstractLinkedList<E>
      * AbstractLinkedList.LinkedListIterator<E>
      * AbstractLinkedList.LinkedSubList<E>
      * AbstractLinkedList.LinkedSubListIterator<E>
      * AbstractLinkedList.Node<E>
      * AbstractListDecorator<E>
      * AbstractSerializableListDecorator<E>
    * **Other classes**  - These are concurrent objects. They require techniques not covered in lectures.
      * CursorableLinkedList<E>
      * CursorableLinkedList.Cursor<E>
      * CursorableLinkedList.SubCursor<E>


### ListUtils class

* **Methods**
  * **Tested** - These are common operations.
    * emptyIfNull(List<T> list)
    * intersection(List<? extends E> list1, List<? extends E> list2)
    * isEqualList(Collection<?> list1, Collection<?> list2)
    * partition(List<T> list, int size)
    * removeAll(Collection<E> collection, Collection<?> remove)
    * retainAll(Collection<E> collection, Collection<?> retain)
    * subtract(List<E> list1, List<? extends E> list2)
    * union(List<? extends E> list1, List<? extends E> list2)
  * **Not Tested** - These are more specific operations that are not intrinsic to lists.
    * defaultIfNull(List<T> list, List<T> defaultList)
    * fixedSizeList(List<E> list)
    * hashCodeForList(Collection<?> list)
    * indexOf(List<E> list, Predicate<E> predicate)
    * lazyList(List<E> list, Factory<? extends E> factory)
    * longestCommonSubsequence(CharSequence a, CharSequence b)
    * longestCommonSubsequence(List<E> a, List<E> b)
    * longestCommonSubsequence(List<E> a, List<E> b, Equator<? super E> equator)
    * predicatedList(List<E> list, Predicate<E> predicate)
    * select(Collection<? extends E> inputCollection, Predicate<? super E> predicate)
    * selectRejected(Collection<? extends E> inputCollection, Predicate<? super E> predicate)
    * sum(List<? extends E> list1, List<? extends E> list2)
    * synchronizedList(List<E> list)
    * transformedList(List<E> list, Transformer<? super E,? extends E> transformer)
    * unmodifiableList(List<? extends E> list)
