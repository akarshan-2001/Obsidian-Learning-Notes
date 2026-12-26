# Array of User-Defined Objects

## 1. What is it?

An array that stores objects of your own class.


Example:

```java
class Student {
    int id;
    String name;
}

Student[] students = new Student[3];
```


# 2. Memory

```text
Stack                     Heap

students ---------> [ ][ ][ ]
                      │
                      │
                     null
```

Initially, all elements are null.


# 3. Creating Objects

```java
students[0] = new Student();
students[1] = new Student();
students[2] = new Student();
```

Memory:

```text
students -----> [ * ][ * ][ * ]
                  │    │    │
                  ▼    ▼    ▼
              Student Student Student
```


# 4. Assign Values

```java
students[0].id = 1;
students[0].name = "Alex";

students[1].id = 2;
students[1].name = "Bob";
```


# 5. Access Objects

```java
students[0].id
students[0].name
```


# 6. Loop Through

```java
for(Student s : students){
    System.out.println(s.name);
}
```


# 7. NullPointerException

```java
Student[] students = new Student[2];

students[0].name = "Alex";   // ❌
```

**Reason:**

`students[0]` is still null — this causes a [[ERROR HANDLING|NullPointerException]].

**Correct:**

```java
students[0] = new Student();
students[0].name = "Alex";
```


# 8. Quick Revision

```text
Student[] arr
│
├─ Array stores references
├─ Objects are in Heap
├─ Initially all elements = null
├─ Create object using new
├─ Access using arr[i].field
└─ Loop using for / foreach
```


---

# Array of User-Defined Objects

Example:

```java
class Student {
    int id;
    String name;
}

Student[] students = new Student[2];
```


## Initially

```text
students --> [null][null]
```


## Create Objects

```java
students[0] = new Student();
students[1] = new Student();
```

```text
students --> [ * ][ * ]
               │     │
               ▼     ▼
           Student Student
```


## Assign Values

```java
students[0].id = 101;
students[0].name = "Alex";
```


## Access

```java
students[0].id
students[0].name
```


## Important

❌

```java
students[0].name = "Alex";   // NullPointerException
```


✔

```java
students[0] = new Student();
students[0].name = "Alex";
```


## Remember

- Array stores object references.
- Each object must be created using `new`.
- Access fields using `students[i].field`.
