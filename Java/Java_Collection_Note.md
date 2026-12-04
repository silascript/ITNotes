---
aliases: []
tags:
  - java
  - collection
  - map
created: 2026-07-20 20:53:28
modified: 2026-11-30 21:25:48
---

# Java 集合框架笔记

---

## 简介

[Java](Java_Note.md) 集合相关的接口和类，是放在 `java.base` 这个「模块」（module）中 `java.util` 包（Package）下。

集合框架主要分两大块：[Collection](#Collection) 和 [Map](#Map)。

### 集合的类图

> [!tip] 
> 
> 以下类图基于 [JDK21](Java_Note.md#JDK21) 版本。

```mermaid
classDiagram

%%%	direction LR

%% Collection 接口体系：

	class Iterator~E~{
		<<interface>>
		+ forEachRemaining(Consumer~? super E~ action) void <<default>>
		+ hasNext() boolean
		+ next() E
		+ remove() void <<default>>
	}

	class Iterable{
		<<interface>>
		+ forEach(Consumer~? super T~ action) void <<default>>
		+ inerator() Interator~T~
		+ spliterator() Spliterator~T~ <<default>>
	}

	class Collection~E~{
		<<interface>>
		+ add(E e) boolean
		+ addAll(Collection<? extends E> c) boolean
		+ clear() void
		+ contains(Object o) boolean
		+ containsAll(Collection<?> c) boolean
		+ isEmpty() boolean
		+ remove(Object o) boolean
		+ removeAll(Collection<?> c) boolean
		+ removeIf(Predicate<? super E> filter) boolean <<default>>
		+ size() int
		+ toArray() Object[]
		+ toArray(T[] a) <T> T[]
	}

	class SequencedCollection~E~{
		<<interface>>
		 + addFirst(E e) void <<default>>
		 + addLast(E e) void <<default>>
		 + getFirst() E <<default>>
		 + getLast() E <<default>>
		 + removeFirst() E <<default>>
		 + removeLast() E <<default>>
		 + reversed() SequencedCollection~E~
	}

	class List~E~{
		<<interface>>
		boolean add(E e)
		void add(int index,E element)
		boolean addAll(int index, Collection<? extends E> c)
		boolean addAll(Collection<? extends E> c)
		default void addFirst(E e)
		default void addLast(E e)
		E remove(int index)
		boolean remove(Object o)
		Object set(int index,Object obj)
		E get(int index)
		int indexOf(Object obj)
		int lastIndex(Object obj)
		static <E> List<E> of()
		static <E> List<E> of(E e1)
		static <E> List<E> of(E... element)
		static <E> List<E> of(E e1, E e2)
		static <E> List<E> of(E e1, E e2, E e3)
		static <E> List<E> of(E e1, E e2, E e3, E e4)
		static <E> List<E> of(E e1, E e2, E e3, E e4, E e5)
		static <E> List<E> of(E e1, E e2, E e3, E e4, E e5, E e6)
		static <E> List<E> of(E e1, E e2, E e3, E e4, E e5, E e6, E e7)
		static <E> List<E> of(E e1, E e2, E e3, E e4, E e5, E e6, E e7, E e8)
		static <E> List<E> of(E e1, E e2, E e3, E e4, E e5, E e6, E e7, E e8, E e9)
		static <E> List<E> of(E e1, E e2, E e3, E e4, E e5, E e6, E e7, E e8, E e9, E e10)
	}

	class Set~E~{
		<<interface>>
		+ add(E e) boolean
		+ addAll(Collection<? extends E> c) boolean
		+ contains(Object o) boolean
		+ containsAll(Collection<?> c) boolean
		+ copyOf(Collection<? extends E> coll)$ Set~E~
		+ hashCode() int
		+ isEmpty() boolean
		+ iterator() Iterator~E~
		+ of()$ Set~E~
		+ of(E e1)$ Set~E~
		+ of(E... elements)$ Set~E~
		+ of(E e1, E e2) $ Set~E~
		+ of(E e1, E e2, E e3)$ Set~E~
		+ of(E e1, E e2, E e3, E e4)$ Set~E~
		+ of(E e1, E e2, E e3, E e4, E e5)$ Set~E~
		+ of(E e1, E e2, E e3, E e4, E e5, E e6)$ Set~E~
		+ of(E e1, E e2, E e3, E e4, E e5, E e6, E e7)$ Set~E~
		+ of(E e1, E e2, E e3, E e4, E e5, E e6, E e7, E e8)$ Set~E~
		+ of(E e1, E e2, E e3, E e4, E e5, E e6, E e7, E e8, E e9)$ Set~E~
		+ of(E e1, E e2, E e3, E e4, E e5, E e6, E e7, E e8, E e9, E e10)$ Set~E~
		+ remove(Object o) boolean
		+ removeAll(Collection<?> c) boolean
		+ size() int
		+ spliterator() Spliterator~E~ <<default>>
		+ toArray() Object[]
		+ toArray(T[] a) T[]
	}
	
	
	class Queue~E~{
		<<interface>>
		+ add(E e) boolean
		+ element() E
		+ offer(E e) boolean
		+ peek() E
		+ poll() E
		+ remove() E
	}
	
	class Deque~E~{
		<<interface>>
		
	}
	
	class SequencedSet~E~{
		<<interface>>
		SequencedSet<E> reversed()
	}

	class AbstractCollection~E~{
		<<abstract>>
		boolean add(E e)
		boolean addAll(Collection<? extends E> c)
		boolean contains(Object o)
		boolean containsAll(Collection<?> c)
		boolean isEmpty()
		abstract Iterator<E> iteratork()
		boolean remove(Object o)
		boolean removeAll(Collection<?> c)
		Object[] toArray()
		<T> T[] toArray(T[] a)
	}
	
	class AbstractList~E~{
		<<abstract>>
	}
	
	class AbstractSequentialList~E~{
		<<abstract>>
	}


	class ArrayList~E~{
	
		boolean add(E e)
		void add(int index, E element)
		void addFirst(E element)
		void addLast(E element)
		boolean addAll(int index, Collection<? extends E> c)
		boolean addAll(Collection<? extends E> c)
		E remove(int index)
		boolean remove(Object o)
		boolean removeAll(Collection<?> c)
		E removeFirst()
		E removeLast()
		E set(int index,E element)
		E get(int index)
		default E getFirst()
		default E getLast()
		void forEach(Consumer<? super E> action)
		Object[] toArray()
		int size()
		boolean isEmpty()
		boolean contains(Object o)
		int indexOf(Object o)
		int lastIndex(Object o)
		boolean isEmpty()
	}

	class LinkedList~E~{
		
	}
	
	class AbstractSet{
		<<abstract>>
		boolean equals(Object o)
		int hashCode()
		boolean removeAll(Collection<?> c)
	}
	
	class HashSet~E~{
		
	}
	
	class LinkedHashSet~E~{
		void addFirst(E e)
		void addLast(E e)
		E getFirst()
		E getLast()
		E removeFirst()
		E removeLast()
		static <T> LinkedHashSet newLinkedHashSet(int numElements)
		SequencedSet<E> reversed()
		
	}

	
	Iterator <.. Iterable
	Iterable <|-- Collection
	Collection <|-- SequencedCollection
	SequencedCollection <|-- List
	Collection <|-- Set
	Collection <|-- Queue
	Queue <|-- Deque
	SequencedCollection <|-- Deque
	Set <|-- SequencedSet
	SequencedCollection <|-- SequencedSet
	AbstractCollection <|-- AbstractList
	AbstractList <|-- AbstractSequentialList
	List <|.. AbstractList
	List <|.. ArrayList
	AbstractSequentialList <|-- LinkedList
	List <|.. LinkedList
	Deque <|.. LinkedList
	Set <|.. AbstractSet
	Collection <|.. AbstractCollection
	AbstractCollection <|-- AbstractSet
	AbstractSet <|-- HashSet
	Set <|.. HashSet
	HashSet <|-- LinkedHashSet
	SequencedSet <|.. LinkedHashSet


%% Map 接口体系：


	class Map~K,V~{
		<<interface>>
		+ put(K key,V value) V
		+ putAll(Map<? extends K,? extends V> m) void
		+ get(Object key) V
		+ getOrDefault(Object key, V defaultValue) V <<default>>
		+ remove(Object key) V
		+ remove(Object key, Object value) boolean <<default>>
		+ forEach(BiConsumer<? super K, ? super V> action) void <<default>>
		+ isEmpty() boolean
		+ size() int
		+ values() Collection~V~
		+ of()$ Map~K,V~
		+ of(K k1,V v1)$ Map~K,V~
		+ of(K k1,V v1, K k2, V v2)$ Map~K,V~
		+ of(K k1,V v1, K k2, V v2, K k3, V v3)$ Map~K,V~
		+ of(K k1,V v1, K k2, V v2, K k3, V v3, K k4, V v4)$ Map~K,V~
		+ of(K k1,V v1, K k2, V v2, K k3, V v3, K k4, V v4, K k5, V v5)$ Map~K,V~
		+ of(K k1,V v1, K k2, V v2, K k3, V v3, K k4, V v4, K k5, V v5, K k6, V v6)$ Map~K,V~
		+ of(K k1,V v1, K k2, V v2, K k3, V v3, K k4, V v4, K k5, V v5, K k6, V v6, K k7, V v7)$ Map~K,V~
		+ of(K k1,V v1, K k2, V v2, K k3, V v3, K k4, V v4, K k5, V v5, K k6, V v6, K k7, V v7, K k8, V v8)$ Map~K,V~
		+ of(K k1,V v1, K k2, V v2, K k3, V v3, K k4, V v4, K k5, V v5, K k6, V v6, K k7, V v7, K k8, V v8, K k9, V v9)$ Map~K,V~
		+ of(K k1,V v1, K k2, V v2, K k3, V v3, K k4, V v4, K k5, V v5, K k6, V v6, K k7, V v7, K k8, V v8, K k9, V v9, K k10, V v10)$ Map~K,V~
	}

	class AbstractMap{
		<<abstract>>
		boolean containsKey(Object key)
		boolean containsValue(Object value)
		V get(Object key)
		boolean isEmpty()
		Set<K> keySet()
		Collection<V> values()
		V put(K key,V value)
		void putAll(Map<? extends K,? extends V> m)
		V remove(Object key)
		int size()
		
	}

	class HashMap{
		
	}

	Collection <.. Map
	Map <|.. AbstractMap
	AbstractMap <|.. HashMap

```

---

## Iterable

[Collection](#Collection) 接口的所有子接口或子类，均继承或实现的 `Iterable` 接口。所以 `Collection` 接口所有接口及类，本身自带「可遍历性」。

## Collection

`Collection` 接口在 JDK 1.2 时，只是一个独立的接口，但到了 [JDK5](Java_Note.md#JDK5) 后，变成了 [Iterable](#Iterable) 接口的子接口。

> [!info] 
> 
> 因为 `Collection` 接口是 [Iterable](#Iterable) 接口的子接口，也就是意味着 `Collection` 接口及其「子孙」接口都拥有「迭代」能力。

## SequencedCollection

`SequencedCollection` 是在 [JDK21](Java_Note.md#JDK21) 新添加的接口。此接口主要多了一堆的 [默认方法](Java_Note.md#默认方法)。

## List

`List` 接口继承自 [Collection](#Collection) 接口，用于定义以列表形式存储的集合。

> [!info] 
> 
> 从 [JDK21](Java_Note.md#JDK21) 版本开始， `List` 接口并不直接继承自 [Collection](#Collection) 接口，而是直接继承了 [SequencedCollection](#SequencedCollection) 接口。

List 集合特点：

* 允许重复元素
* 元素是**有序**的，即元素的存入顺序与取出顺序一致
* 元素以线性方式进行存储
* 元素可以通过索引来访问

> [!info] 
> 
> 从 [JDK 21](Java_Note.md#JDK21) 开始，`List` 接口多了一个父接口：`SequencedCollection`。

`List` 接口提供了四种用于按位置（索引）访问列表元素的方法。

* `get(int index)`：通过索引返回元素
* `getFirst()`：返回 List 中第一个元素，这是 [JDK21](Java_Note.md#JDK21) 新加的
* `getLast()`：返回 List 中最后一个元素，这是 [JDK21](Java_Note.md#JDK21) 新加的

`List` 接口有两个最常用的实现类：[ArrayList](#ArrayList) 和 [LinkedList](#LinkedList)。

### of 方法

JDK 9 开始引入的 `List.of(...)` 一系列的静态方法，其系列方法提供了 **0 到 10 个固定参数**的重载方法，外加一个**可变参数**重载 `List.of(E... elements)`。

`List.of(...)` 是将指定的元素转为 `List` 集合，但其集合是**不可变**的，并且不允许 `null` 元素，传入 `null` 会直接抛出 `NullPointerException`。

> [!tip] 
> 
> `of` 方法生成的集合，如果要做添加或其他修改操作，会 `throw` 出 `UnsupportedOperationException` （`uoe`）异常。

### ArrayList

### LinkedList

`LinkedList` 同时实现了 [List](#List) 接口及 [Deque](#Deque) 接口。`LinkedList` 就是「宣统皇帝」溥仪，「兼姚两房」哈哈！

---

## Set

`Set` 是直接与数学中的集合概念对应的接口。

> [!info] 
> 
> As implied by its name, this interface models the mathematical *set* abstraction.

> [!tip] 
> 
> [Python](../Python/Python_Note.md) 中的 [集合](../Python/Python_Syntax.md#集合) 就称为 `set`。

`Set` 接口特性：

* 无序
* 元素不重复

---

## Queue

`Queue` 是 [Collection](#Collection) 接口的子接口，它提供了一种「**先进先出**」的操作方式，只允许在队列的前端进行删除操作，队列后端进行插入操作。

### Deque

`Deque` 是 [JDK6](Java_Note.md#JDK6) 开始新加入的接口。

`Deque` 的其中一个实现类是： [LinkedList](#LinkedList)。

> [!tip] 
> 
> deque 发音：['dek] ，是 「double-ended Queue」，即「双向队列」 的缩写。

---

## Map

`Map` 集合是以 Key-Value「键值对」作为存储元素实现的哈希结构。

Key 按某种哈希函数计算后是唯一的，Value 则是可以重复的。

`Map` 指向 [Collection](#Collection) 的箭头，表明这两接口存在是依赖关系，其实就是 `Map` 接口的三种视图用到了 `Collection` 接口的类型。

### Map 视图

`Map` 类提供 3 种 [Collection](#Collection) 视图：

1. `keySet()`：查看所有的 key
2. `values()`：查看所有的 Value
3. `entrySet()`：查看所有的键值对

---

## 相关笔记

* [Java 笔记](Java_Note.md)
* [Java 基础语法笔记](Java_Base_Note.md)
* [Java 泛型笔记](Java_Generics_Note.md)
* [Java 资料清单](Java_Material.md)
* [Java 视频清单](Java_Videos.md)