## Queue
For this project deliverable, the following items from the *Queue* class will be tested.
* [The org.apache.commons.collections4.queue package](https://commons.apache.org/proper/commons-collections/javadocs/api-release/org/apache/commons/collections4/queue/package-summary.html)
* [The org.apache.commons.collections4.queueUtils class](https://commons.apache.org/proper/commons-collections/javadocs/api-release/org/apache/commons/collections4/QueueUtils.html)


### Queue package
* **Required operations on a Queue** - This minimalistic set of operations will be used to reduce the number of test cases.
  * E peek()
  * int size()
  * boolean isEmpty()
  * boolean isFull()
  * E get(int pos)
  * E element()
  * boolean isAtFullCapacity()
  * int getMaxSize()
  * boolean add(E e)
  * boolean offer(E e)
  * E remove(int pos)
  * E removeAll()
  * void clear()
  * E poll(int pos)


* **Classes**
  * **Tested** - These classes are tested as the provide several types of implementations of Queues.

    * CircularFifoQueue<E>
    * PredicatedQueue<E>
    * TransformedQueue<E>
    * UnmodifiableQueue<E>




  * **Not Tested**
    * **Abstract classes** - They are not tested as they provide an interface and not an implementation of a collection.
      * AbstractQueueDecorator<E>
 
### Queue Utils class

* **Methods**
  * **Not Tested** - Only operations on QueueUtils are to create different types of Queues
    * emptyQueue()
    * predicatedQueue(Queue<E> queue, Predicate<? super E> predicate)
    * transformingQueue(Queue<E> queue, Transformer<? super E,? extends E> transformer)
    * unmodifiableQueue(Queue<? extends E> queue)
   