## Set
For this project deliverable, with respect to the Set data structure we will test:
* [The org.apache.commons.collections4.set Package](https://commons.apache.org/proper/commons-collections/javadocs/api-release/index.html) 
* [The org.apache.commons.collections4.SetUtis Class](https://commons.apache.org/proper/commons-collections/javadocs/api-release/index.html)

### Set Package
* **Classes**
   * **To Test**
      * _CompositeSet<E>_:  Decorates a set of other sets to provide a single unified view.
        
         **Why:** it's a superset of sets, useful for generalization
      * _ListOrderedSet<E>_: Decorates another Set to ensure that the order of addition is retained and used by the iterator.

        **Why:** it allows to test set+iterator integration
      * _MapBackedSet<E,V>_: Decorates a Map to obtain Set behaviour.
        
         **Why:** it allows to test implementation of decoration of a Map
      * _PredicatedSet<E>_: Decorates another Set to validate that all additions match a specified predicate.
        
         **Why:** it allows to test predicate functionalities
      * _TransformedSet<E>_: Decorates another Set to transform objects that are added.
       
         **Why:** it allows to test transformation of added set elements
      * _UnmodifiableSet<E>_: Decorates another Set to ensure it can't be altered.
        
         **Why:** allows to test unmodification of set elements

   * **Not To Test**
      * **Abstract Classes:** because their correct implementation is inheritently tested during the test of classes that implement this abstract classes 	
          * _AbstractNavigableSetDecorator<E>_	
          * _AbstractSerializableSetDecorator<E>_	
          * _AbstractSetDecorator<E>_	
          * _AbstractSortedSetDecorator<E>_
      * **None Abstract Classes:** 
          * _PredicatedNavigableSet<E>_: Decorates another NavigableSet to validate that all additions match a specified predicate.

             **Why:** most of its implementation is already tested by PredicatedSet 
          * _PredicatedSortedSet<E>_: Decorates another SortedSet to validate that all additions match a specified predicate.

             **Why:** its implementation is already tested by SortedSet and PredicatedSet
          * _TransformedNavigableSet<E>_: Decorates another NavigableSet to transform objects that are added.

             **Why:** most its implementation is already tested by NavigatableSet
          * _TransformedSortedSet<E>_: Decorates another SortedSet to transform objects that are added.

             **Why:** its implementation is already tested by SortedSet and NavigatableSet
          * _UnmodifiableNavigableSet<E>_: Decorates another NavigableSet to ensure it can't be altered.

             **Why:** its implementation is already tested by UnmodifiableSet and NavigatableSet
          * _UnmodifiableSortedSet<E>_: Decorates another SortedSet to ensure it can't be altered.

             **Why:** its implementation is already tested by UnmodifiableSet and NavigatableSet

### SetUtils Class
Provides utility methods and decorators for Set and SortedSet instances.

#### Methods
* **To Test:** Methods related to set theory and set data visualization
   * _union(Set<? extends E> a, Set<? extends E> b)_
Returns a unmodifiable view of the union of the given Sets.

   * _difference(Set<? extends E> a, Set<? extends E> b)_
Returns a unmodifiable view containing the difference of the given Sets, denoted by a \ b (or a - b).

   * _disjunction(Set<? extends E> a, Set<? extends E> b)_
Returns a unmodifiable view of the symmetric difference of the given Sets.

   * _intersection(Set<? extends E> a, Set<? extends E> b)_
Returns a unmodifiable view of the intersection of the given Sets.

   * _isEqualSet(Collection<?> set1, Collection<?> set2)_
      Tests two sets for equality as per the equals() contract in Set.equals(java.lang.Object).

* **Not To Test:**  complex functionality not intrinsic to set theory or programming with sets
   * _EmptyIfNull(Set<T> set)_
Returns an immutable empty set if the argument is null, or the argument itself otherwise.

   * _emptySet()_
Get a typed empty unmodifiable Set.

   * _emptySortedSet()_
Get a typed empty unmodifiable sorted set.

   * _hashCodeForSet(Collection<T> set)_
Generates a hash code using the algorithm specified in Set.hashCode().

   * _newIdentityHashSet()_
Returns a new hash set that matches elements based on == not equals().

   * _orderedSet(Set<E> set)_
Returns a set that maintains the order of elements that are added backed by the given set.

   * _predicatedNavigableSet(NavigableSet<E> set, Predicate<? super E> predicate)_
Returns a predicated (validating) navigable set backed by the given navigable set.

   * _predicatedSet(Set<E> set, Predicate<? super E> predicate)_
Returns a predicated (validating) set backed by the given set.

   * _predicatedSortedSet(SortedSet<E> set, Predicate<? super E> predicate)_
Returns a predicated (validating) sorted set backed by the given sorted set.

   * _synchronizedSet(Set<E> set)_
Returns a synchronized set backed by the given set.

   * _synchronizedSortedSet(SortedSet<E> set)_
Returns a synchronized sorted set backed by the given sorted set.

   * _TransformedNavigableSet(NavigableSet<E> set, Transformer<? super E,? extends E> transformer)_
Returns a transformed navigable set backed by the given navigable set.

   * _transformedSet(Set<E> set, Transformer<? super E,? extends E> transformer)_
Returns a transformed set backed by the given set.

   * _transformedSortedSet(SortedSet<E> set, Transformer<? super E,? extends E> transformer)_
Returns a transformed sorted set backed by the given set.

   * _unmodifiableNavigableSet(NavigableSet<E> set)_
Returns an unmodifiable navigable set backed by the given navigable set.

   * _unmodifiableSet(Set<? extends E> set)_
Returns an unmodifiable set backed by the given set.

   * _unmodifiableSortedSet(SortedSet<E> set)_
Returns an unmodifiable sorted set backed by the given sorted set.