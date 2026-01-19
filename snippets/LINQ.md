
# 📘 LINQ Essentials — Exam & Practice Notes (C#)

This document summarizes **core LINQ concepts** used in exam-style problems  
based on the **Toy / BookStore discussion**.

---

## 🔹 What is LINQ?
LINQ (Language Integrated Query) allows querying collections (`arrays`, `lists`, etc.)
using a **declarative, readable syntax**.

You usually work with:
- `IEnumerable<T>` (query stage)
- `List<T>` / `T[]` (execution stage)

---

## 🔹 IEnumerable<T> (VERY IMPORTANT)

### What it is
`IEnumerable<T>` represents a **sequence of items**, not stored results.

```csharp
var data = bookList.Where(b => b.IsDigital);
````

* No execution happens here
* No memory allocated
* This is called **lazy evaluation**

---

### Why LINQ returns IEnumerable<T>

* Improves performance
* Allows chaining multiple operations
* Executes only when needed

Example:

```csharp
var q = bookList.Where(b => b.IsDigital)
                .Select(b => b.Title);
```

Still **nothing runs** until materialized.

---

## 🔹 Materialization (ToList / ToArray)

### Why we need `ToList()` / `ToArray()`

```csharp
var result = bookList.Where(b => b.IsDigital).ToArray();
```

* Executes the LINQ query
* Stores results in memory
* Converts `IEnumerable<T>` → concrete collection

### When to use what

| Method      | Use when                            |
| ----------- | ----------------------------------- |
| `ToArray()` | Method return type is `T[]` (EXAMS) |
| `ToList()`  | You need add/remove later           |

> In exams, **always match return type exactly**

---

## 🔹 Where — Filtering

### Purpose

Filters items based on condition.

```csharp
.Where(b => b.IsDigital)
```

* Returns: `IEnumerable<Book>`
* Does NOT modify original data

---

## 🔹 Select — Transformation

### Purpose

Creates **new shape / new objects**

```csharp
.Select(b => new Book(
    b.Title,
    b.Author,
    b.Price * 1.10,
    b.Copies,
    b.IsDigital
))
```

* Used to apply business logic (discount, increase)
* Required when question says **“create new array”**
* Original objects remain unchanged

---

## 🔹 OrderBy / OrderByDescending

### Purpose

Sort data before selection

```csharp
.OrderBy(b => b.Price)
```

Common use:

* Find min / max using `FirstOrDefault()`

---

## 🔹 FirstOrDefault

### Purpose

Safely return first element or `null`

```csharp
.FirstOrDefault()
```

* Avoids exceptions
* Exam-friendly
* Works well after `Where` + `OrderBy`

---

## 🔹 Case-Insensitive String Comparison (IMPORTANT)

```csharp
b.Author.Equals(author, StringComparison.OrdinalIgnoreCase)
```

### Why this is correct

* Fast
* Culture-safe
* Explicit

❌ Avoid:

```csharp
ToLower() / ToUpper()
```

---

## 🔹 Full Example from Our Discussion

```csharp
var result = bookList
    .Where(b => b.IsDigital)
    .Select(b => new Book(
        b.Title,
        b.Author,
        b.Price + (b.Price * 0.10),
        b.Copies,
        b.IsDigital
    ))
    .ToArray();

return result.Length == 0 ? null : result;
```

### Breakdown

1. `Where` → filters digital books
2. `Select` → creates new Book objects + updates price
3. `ToArray` → executes and stores result
4. Length check → handles edge case

---

## 🔹 Lazy Execution Summary

```csharp
var q = bookList.Where(...);   // not executed
var r = q.ToArray();          // executed here
```

> LINQ runs **only when results are requested**

---

## 🔹 Common Exam Mistakes 🚫

* Forgetting to filter before sorting
* Mutating original objects inside `Select`
* Returning empty array instead of `null`
* Missing case-insensitive comparison
* Forgetting `ToArray()` / `ToList()`

---

## 🧠 One-Line Mental Model

> **Filter → Transform → Materialize → Validate**

---

## ✅ Exam Tip

If confused, remember:

* LINQ returns `IEnumerable`
* `ToArray()` / `ToList()` makes it real
* `Select` = new objects
* `Where` = filter only

---




