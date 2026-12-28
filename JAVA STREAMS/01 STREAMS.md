
Introduced From Java 8

![[Pasted image 20261228172105.png]]


![[Pasted image 20261228172147.png]]


![[Pasted image 20261228172228.png]]

![[Pasted image 20261228172255.png]]



# Java Streams – Method References (`::`)

Shorthand for Lambda expressions.

|Type|Example|
|---|---|
|Static method|`Integer::parseInt`|
|Particular object|`System.out::println`|
|Arbitrary object|`String::toUpperCase`|
|Constructor|`ArrayList::new`|

```
.map(String::toUpperCase)

// Equivalent
.map(name -> name.toUpperCase())
```

**Method reference with arguments:**

```
BiFunction<String, String, String> fn = String::concat;

// Equivalent
(a, b) -> a.concat(b)
```






## STREAMS Important Concepts

- **Lazy Evaluation:** Intermediate operations execute only when a terminal operation is called.
    
- **Stream Reusability:** A consumed stream cannot be reused.
    
- **Parallel Streams:** Process elements using multiple threads; not always faster.
    
- **Original Collection:** Stream operations don't modify the source collection.
    
- **map vs filter:** `map()` transforms; `filter()` selects.