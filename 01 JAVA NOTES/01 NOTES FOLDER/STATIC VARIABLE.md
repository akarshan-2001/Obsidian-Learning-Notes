# Static Variable and Object Relation

## Why do we need static variables?

Suppose we have a Student class.

Every student has:

- name
- age

But all students belong to the same college.

### Without static:

```java
class Student {
    String name;
    int age;
    String college = "ABC College";
}
```

Create 3 objects:

```java
Student s1 = new Student();
Student s2 = new Student();
Student s3 = new Student();
```

Memory:

```text
Heap

+----------------------+
| Student Object #1    |
| name                 |
| age                  |
| college = "ABC"      |
+----------------------+

+----------------------+
| Student Object #2    |
| name                 |
| age                  |
| college = "ABC"      |
+----------------------+

+----------------------+
| Student Object #3    |
| name                 |
| age                  |
| college = "ABC"      |
+----------------------+
```

Here, the same value "ABC College" is stored 3 times, wasting memory.


## Using static

```java
class Student {
    String name;
    int age;

    static String college = "ABC College";
}
```

Create 3 objects:

```java
Student s1 = new Student();
Student s2 = new Student();
Student s3 = new Student();
```

Memory:

```text
                         JVM

Heap Memory                     Method Area (Class Area)
+----------------------+      +-------------------------+
| Student Object #1    |      | Student.class           |
| name                 |      | college = "ABC College" |
| age                  |      +-------------------------+
+----------------------+

+----------------------+
| Student Object #2    |
| name                 |
| age                  |
+----------------------+

+----------------------+
| Student Object #3    |
| name                 |
| age                  |
+----------------------+
```

Now:

- name → One copy per object.
- age → One copy per object.
- college → Only one copy for the entire class.


# Why can we access it using the class name?

Since `college` belongs to the class, not to any object, we can access it directly.

Example:

```java
System.out.println(Student.college);
```

No object is required because the static variable is created when the class is loaded.


## Example

```java
class Student {
    String name;
    static String college = "ABC College";
}

public class Main {
    public static void main(String[] args) {

        System.out.println(Student.college);

        Student s1 = new Student();
        Student s2 = new Student();

        System.out.println(s1.college);
        System.out.println(s2.college);
    }
}
```

Output:

```text
ABC College
ABC College
ABC College
```

Although `s1.college` and `s2.college` work, both refer to the same static variable.


# Best Practice

Instead of:

```java
s1.college
```

Use:

```java
Student.college
```

because it clearly shows that the variable belongs to the class.


# Rule to Remember

### Instance Variable

- Belongs to an object.
- One copy per object.
- Stored inside the object (Heap).
- Access using an object.

### Static Variable

- Belongs to the class.
- Only one copy for the entire class.
- Stored in the Method Area (Metaspace) of the [[JVM]].
- Access using the class name.
- No object is required.


# Memory Relation

```text
Student.class
      |
      |-- static college = "ABC College"
      |
      |-- s1 --> Student Object (name, age)
      |-- s2 --> Student Object (name, age)
      |-- s3 --> Student Object (name, age)
```


# Golden Rule

**Instance variables belong to objects.**

**Static variables belong to the class.**

Therefore, static variables can be accessed directly using the class name without creating any objects.
