---
aliases: []
tags:
  - java
  - collection
  - map
created: 2026-07-20 20:53:28
modified: 2026-11-28 21:30:09
---

# Java 集合框架笔记

---

## 简介

[Java](Java_Note.md) 集合相关的接口和类，是放在 `java.base` 这个「模块」（module）中 `java.util` 包（Package）下。

```mermaid
classDiagram


	class Iterable{
		<<interface>>
		default void forEach(Consumer<? super T> action)
		Interator<T> inerator()
		default Spliterator<T> spliterator()
	}

	class Collection~E~{
		<<interface>>
		boolean add(E e)
		boolean addAll(Collection<? extends E> c)
		void clear()
		boolean contains(Object o)
		boolean containsAll(Collection<?> c)
		boolean isEmpty()
		boolean remove(Object o)
		boolean removeAll(Collection<?> c)
		default boolean removeIf(Predicate<? super E> filter)
		int size()
		Object[] toArray()
		<T> T[] toArray(T[] a)
		
	}

	class Map{
		<<interface>>
		V put(K key,V value)
		void putAll(Map<? extends K,? extends V> m)
		V get(Object key)
		default V getOrDefault(Object key, V defaultValue)
		V remove(Object key)
		default boolean remove(Object key, Object value)
		default void forEach(BiConsumer<? super K, ? super V> action)
		boolean isEmpty()
		int size()
		Collection<V> values()
	}


	class SequencedCollection{
		<<interface>>
		default void addFirst(E e)
		default void addLast(E e)
		default E getFirst()
		default E getLast()
		default E removeFirst()
		default E removeLast()
		SequencedCollection<E> reversed()	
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

	class Set{
		<<interface>>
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

	class LinkedList{
		
	}

	class HashSet{
		
	}

	class AbstractMap{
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

	Iterable <|-- Collection

	Collection <|-- List
	Iterable <|-- List
	SequencedCollection <|-- List
	List <|.. ArrayList
	List <|.. LinkedList
	Collection <|-- Set
	Iterable <|-- Set
	Set <|.. HashSet

	Map <|.. AbstractMap
	AbstractMap <|.. HashMap

```

## Collection

`Collection` 接口是 `Iterable` 接口的子接口，也就是意味着 `Collection` 接口及其「子孙」接口都拥有「迭代」能力。

## List

`List` 接口继承自 [Collection](#Collection) 接口，用于定义以列表形式存储的集合。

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

### of 方法

Java 9 开始引入的 `List.of(...)` 提供了 **0 到 10 个固定参数**的重载方法，外加一个**可变参数**重载 `List.of(E... elements)`。

`List.of(...)` 返回的是不可变集合，且不允许 `null` 元素，传入 `null` 会直接抛出 `NullPointerException`。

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

## Map

---

## 相关笔记

* [Java 笔记](Java_Note.md)
* [Java 基础语法笔记](Java_Base_Note.md)
* [Java 资料清单](Java_Material.md)
* [Java 视频清单](Java_Videos.md)