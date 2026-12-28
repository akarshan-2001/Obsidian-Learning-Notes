

### 1. Definition

- Processes stream elements concurrently using multiple threads.
    
- Uses ForkJoinPool common pool by default.
    
- Useful for large datasets and CPU-intensive operations.
    

### 2. Creating Parallel Streams

```java
// Directly
list.parallelStream()
    .forEach(System.out::println);

// Convert existing stream
list.stream()
    .parallel()
    .forEach(System.out::println);
```

### 3. Sequential vs Parallel

```java
list.stream();          // Sequential
list.parallelStream();  // Parallel
```

### 4. Important Points

- Execution order is not guaranteed with `forEach()`.
    
- Use `forEachOrdered()` to preserve encounter order.
    
- Not always faster than sequential streams.
    
- Avoid shared mutable state and thread-safety issues.
    
- Best suited for large datasets and CPU-intensive tasks.
    
- Small datasets may perform worse due to thread-management overhead.
    

### 5. Example

```java
numbers.parallelStream()
    .filter(n -> n % 2 == 0)
    .forEach(System.out::println);
```

### 6. Interview Tip

**Q: When should you avoid Parallel Streams?**

- Small datasets.
    
- I/O-intensive operations.
    
- Operations involving shared mutable state.
    
- When strict execution order is required.