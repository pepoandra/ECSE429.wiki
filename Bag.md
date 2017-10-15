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
    * HashBag<E>
    * PredicateBag<E>
    * SynchronizedBag<E>
    * TransformedBag<E>
    * TreeBag<E>
    * UnmodifiableBag<E>




  * **Not Tested**
    * **Abstract classes** - They are not tested as they provide an interface and not an implementation of a collection.
      * AbstractBagDecorator<E>
      * AbstractMapBag<E>
      * AbstractMapBag.MutableInteger
      * AbstractSortedBagDecorator<E>
    * **Other classes** - Implementation is already tested on similar classes.
      * CollectionSortedBag
      * PredicatedSortedBag
      * SynchronizedSortedBag
      * TransformedSortedBag
      * UnmodifiableSortedBag

 
### BagUtils class

* **Methods**
  * **Not Tested** - Only operations on BagUtils are to create different types of Bags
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
   