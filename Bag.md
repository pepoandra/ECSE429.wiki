## Bag
For this project deliverable, the following items from the *Bag* class will be tested.
* [The org.apache.commons.collections4.Bag package](https://commons.apache.org/proper/commons-collections/javadocs/api-release/org/apache/commons/collections4/bag/package-summary.html)
* [The org.apache.commons.collections4.BagUtils class](https://commons.apache.org/proper/commons-collections/javadocs/api-release/org/apache/commons/collections4/BagUtils.html)

### Bag package
* **Required operations on a bag** - This minimalistic set of operations will be used to reduce the number of test cases.
  * boolean add(E object)
  * boolean add(E object, int nCopies)
  * boolean containsAll(Collection<?> coll)
  * int getCount(Object object)
  * int	size()


* **Classes**
  * **Tested** - These classes are tested as the provide several types of implementations of Bags.

    * CollectionBag<E>
    * CollectionSortedBag<E>
    * HashBag<E>
    * PredicateBag<E>
    * PredicatedSortedBag<E>
    * SynchronizedBag<E>
    * SynchronizedSortedBag<E>
    * TransformedBag<E>
    * TransformedSortedBag<E>
    * TreeBag<E>
    * UnmodifiableBag<E>
    * UnmodifiableSortedBag<E>



  * **Not Tested**
    * **Abstract classes** - They are not tested as they provide an interface and not an implementation of a collection.
      * AbstractBagDecorator<E>
      * AbstractMapBag<E>
      * AbstractMapBag.MutableInteger
      * AbstractSortedBagDecorator<E>
 

### BagUtils class

* **Methods**
  * **Not Tested** - Only operations in BagUtils are to create different types of Bags
    * collectionBag(Bag<E> bag)
    * emptyBag()
    * emptySortedBag()
    * predicatedBag(Bag<E> bag, Predicate<? super E> predicate)
    * predicatedSortedBag(SortedBag<E> bag, Predicate<? super E> predicate)
    * synchronizedBag(Bag<E> bag)
    * synchronizedSortedBag(SortedBag<E> bag)
    * transformingBag(Bag<E> bag, Transformer<? super E,? extends E> transformer)
    * transformingSortedBag(SortedBag<E> bag, Transformer<? super E,? extends E> transformer)
    * unmodifiableBag(Bag<? extends E> bag)
    * unmodifiableSortedBag(SortedBag<E> bag)
   