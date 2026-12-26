# Java Collections API

## End-to-End Interview Notes

# 1. Why Collections?

## Problem

Suppose you're building an E-Commerce application.

Need to store:

- ✔ Shopping Cart
- ✔ Registered Users
- ✔ Orders
- ✔ Customer Details
- ✔ Product Details

[[ARRAY|Arrays]] have limitations:

- ✖ Fixed Size
- ✖ Difficult Insert/Delete
- ✖ Limited utility methods

Solution:

↓

**Java Collections Framework (JCF)** — built on [[INTERFACE|interfaces]] like List, Set, Queue, Map.


# 2. Collection Hierarchy

```text
                             Iterable
                                │
                            Collection
              ┌─────────────────┼─────────────────┐
              │                 │                 │
             List              Set              Queue
              │                 │                 │
        ┌─────┼─────┐      ┌────┼─────┐      ┌────┴─────────┐
        │     │     │      │    │     │      │              │
   ArrayList LinkedList Vector HashSet LinkedHashSet TreeSet

                                  LinkedList
                               PriorityQueue


                   Map (Separate Interface)
                           │
            ┌──────────────┼──────────────┬──────────────┐
            │              │              │              │
         HashMap    LinkedHashMap      TreeMap       Hashtable
```


# 3. List

## Intention

> "I care about order."

### Characteristics

- ✔ Ordered
- ✔ Duplicates Allowed
- ✔ Index Based

### Real-Time Example

Shopping Cart 🛒

```text
Laptop
Mouse
Keyboard
Mouse
```

Duplicates are allowed.

### Implementations

- ArrayList
- LinkedList
- Vector


## ArrayList

### Intention

→ Fast reading and random access.

### Example

Shopping Cart 🛒

```text
Milk
Bread
Eggs
Milk
```

### Characteristics

- ✔ Ordered
- ✔ Duplicates Allowed
- ✔ Fast `get(index)`


## LinkedList

### Intention

→ Frequent insertions and deletions.

### Example

Train Coaches 🚆

```text
Engine ⇄ A ⇄ B ⇄ C
```

Adding or removing a coach is easy.

### Characteristics

- ✔ Ordered
- ✔ Duplicates Allowed
- ✔ Fast Insert/Delete


## Vector

### Intention

→ Same as ArrayList but Thread Safe.

### Example

Shared Shopping Cart 🛡️

### Characteristics

- ✔ Thread Safe
- ✖ Slightly Slower


# 4. Set

## Intention

> "I only want unique values."

### Characteristics

- ✔ No Duplicates
- ✖ No Indexing


## HashSet

### Intention

→ Fast uniqueness checking.

### Example

Registered Email IDs 📧

```text
abc@gmail.com
xyz@gmail.com
abc@gmail.com
```

Stored as:

```text
abc@gmail.com
xyz@gmail.com
```

### Characteristics

- ✔ Fastest
- ✖ No Order


## LinkedHashSet

### Intention

→ Unique values + preserve insertion order.

### Example

Guest Register 📖

```text
Alex
Bob
John
```

Displayed as:

```text
Alex
Bob
John
```

### Characteristics

- ✔ Unique
- ✔ Ordered


## TreeSet

### Intention

→ Automatically sorted unique values.

### Example

School Roll Numbers 🎓

Input:

```text
105
101
103
```

Stored as:

```text
101
103
105
```

### Characteristics

- ✔ Unique
- ✔ Sorted


# 5. Queue

## Intention

→ Process items one by one.

### Characteristics

- ✔ FIFO (First In First Out)


## Queue (LinkedList)

### Example

Ticket Counter 🎫

```text
Front

A → B → C
```

After removing A:

```text
B → C
```

(First Come First Out)


## PriorityQueue

### Intention

→ Highest priority first.

### Example

Hospital 🏥

```text
Critical
   ↓
Serious
   ↓
Normal
```

### Characteristics

- ✔ Priority Based
- ✖ Not FIFO


# 6. Map

## Intention

→ Search data using a Key.

### Characteristics

- ✔ Key → Value
- ✔ Keys are Unique
- ✔ Values can be duplicated


## HashMap

### Intention

→ Fast lookup.

### Example

Dictionary 📖

```text
Apple → Fruit
Dog   → Animal
```

### Characteristics

- ✔ Fastest
- ✖ No Order


## LinkedHashMap

### Intention

→ Fast lookup + preserve insertion order.

### Example

Browser History 🌐

```text
Google
  ↓
YouTube
  ↓
GitHub
```

### Characteristics

- ✔ Ordered


## TreeMap

### Intention

→ Automatically sort Keys.

### Example

Student Register 📚

Input:

```text
103 → Alex
101 → Bob
102 → John
```

Stored as:

```text
101 → Bob
102 → John
103 → Alex
```

### Characteristics

- ✔ Sorted by Key


## Hashtable

### Intention

→ Thread Safe HashMap.

### Characteristics

- ✔ Thread Safe
- ✖ No null Key
- ✖ No null Value


# 7. Quick Decision

### Need order + duplicates?

→ **ArrayList**

### Need frequent insert/delete?

→ **LinkedList**

### Need unique values?

→ **HashSet**

### Need unique + insertion order?

→ **LinkedHashSet**

### Need unique + sorted?

→ **TreeSet**

### Need FIFO?

→ **Queue**

### Need priority processing?

→ **PriorityQueue**

### Need Key → Value?

→ **HashMap**

### Need Key → Value + insertion order?

→ **LinkedHashMap**

### Need Key → Value + sorted?

→ **TreeMap**


# 8. Easy Memory Trick

| Collection | Remember As |
|---|---|
| ArrayList | Shopping Cart 🛒 |
| LinkedList | Train Coaches 🚆 |
| Vector | Thread-safe Shopping Cart 🛡️ |
| HashSet | Registered Email IDs 📧 |
| LinkedHashSet | Guest Register 📖 |
| TreeSet | School Roll Numbers 🎓 |
| Queue | Ticket Counter 🎫 |
| PriorityQueue | Hospital Emergency 🏥 |
| HashMap | Dictionary 📖 |
| LinkedHashMap | Browser History 🌐 |
| TreeMap | Student Register 📚 |
| Hashtable | Thread-safe Dictionary 🔒 |


# 9. Golden Interview Rule

### Need ordered collection?

→ **List**

### Need unique elements?

→ **Set**

### Need FIFO processing?

→ **Queue**

### Need key-value lookup?

→ **Map**

### Need sorting?

→ **TreeSet / TreeMap**

### Need insertion order?

→ **LinkedHashSet / LinkedHashMap**

### Need fastest lookup?

→ **HashSet / HashMap**

### Need thread safety?

→ **Vector / Hashtable**


# 10. Entire Hierarchy (Interview Revision)

```text
Java Collections Framework
│
├── Collection
│   │
│   ├── List
│   │   │
│   │   ├── ArrayList
│   │   │      └── Shopping Cart 🛒
│   │   │
│   │   ├── LinkedList
│   │   │      └── Train Coaches 🚆
│   │   │
│   │   └── Vector
│   │          └── Thread Safe List 🛡️
│   │
│   ├── Set
│   │   │
│   │   ├── HashSet
│   │   │      └── Unique Emails 📧
│   │   │
│   │   ├── LinkedHashSet
│   │   │      └── Guest Register 📖
│   │   │
│   │   └── TreeSet
│   │          └── Sorted Roll Numbers 🎓
│   │
│   └── Queue
│       │
│       ├── LinkedList
│       │      └── Ticket Counter 🎫
│       │
│       └── PriorityQueue
│              └── Hospital Queue 🏥
│
└── Map (Separate Interface)
    │
    ├── HashMap
    │      └── Dictionary 📖
    │
    ├── LinkedHashMap
    │      └── Browser History 🌐
    │
    ├── TreeMap
    │      └── Sorted Student Register 📚
    │
    └── Hashtable
           └── Thread-safe Dictionary 🔒
```


# 🔑 Interview Tip

Whenever you hear:

- **Unique** → Think **Set**
- **Ordered + Duplicates** → Think **List**
- **Unique + Insertion Order** → Think **LinkedHashSet**
- **Unique + Sorted** → Think **TreeSet**
