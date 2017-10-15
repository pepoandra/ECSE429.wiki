# 2.3.1 Operations

The following list contains a minimalistic set of operations that satisfy the **CRUD** approach. For each implementation or decorator of a Map, only these will be considered in addition to the class specific functionalities.

**C**

# 2.3.2 Classes
- The following implementations will be **tested** based on CRUD and specific functionalities.
   - CaseInsensitiveMap<K,V>
   - HashedMap<K,V>
   - LinkedMap<K,V>
   - LRUMap<K,V>
   - ReferenceMap<K,V>
   - SingletonMap<K,V>
   - StaticBucketMap<K,V>
- The following abstract classes were **not tested** as the only provide an interface and not an implementation of an abstract data type
   - AbstractHashedMap<K,V>
   - AbstractHashedMap.EntrySet<K,V>
   - AbstractHashedMap.EntrySetIterator<K,V>
   - AbstractHashedMap.HashEntry<K,V>
   - AbstractHashedMap.HashIterator<K,V>
   - AbstractHashedMap.HashMapIterator<K,V>
   - AbstractHashedMap.KeySet<K>
   - AbstractHashedMap.KeySetIterator<K>
   - AbstractHashedMap.Values<V>
   - AbstractHashedMap.ValuesIterator<V>
   - AbstractIterableMap<K,V>
   - AbstractLinkedMap<K,V>
   - AbstractLinkedMap.EntrySetIterator<K,V>
   - AbstractLinkedMap.KeySetIterator<K>
   - AbstractLinkedMap.LinkEntry<K,V>
   - AbstractLinkedMap.LinkIterator<K,V>
   - AbstractLinkedMap.LinkMapIterator<K,V>
   - AbstractLinkedMap.ValuesIterator<V>
   - AbstractMapDecorator<K,V>
   - AbstractOrderedMapDecorator<K,V>
   - AbstractReferenceMap<K,V>
   - AbstractReferenceMap.ReferenceEntry<K,V>
   - AbstractSortedMapDecorator<K,V>
   - AbstractSortedMapDecorator.SortedMapIterator<K,V>