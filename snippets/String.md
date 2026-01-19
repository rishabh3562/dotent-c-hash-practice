


# 📘 C# String Essentials — Exam & Practice Notes

This document summarizes **important string concepts, methods, and techniques**
commonly tested in **C# exams and coding assessments**.

---

## 🔹 What is a string in C#?

- `string` is a **reference type**
- **Immutable** → once created, it cannot be changed
- Any “modification” creates a **new string in memory**

```csharp
string s = "hello";
s = s.ToUpper(); // new string created
````

---

## 🔹 Immutability (VERY IMPORTANT)

### Why it matters

* Methods like `Replace`, `ToLower`, `Trim` do **not** modify the original string
* You must **assign the result back**

❌ Wrong:

```csharp
s.ToUpper();
```

✅ Correct:

```csharp
s = s.ToUpper();
```

---

## 🔹 String Comparison (EXAM GOLD)

### Case-insensitive comparison (BEST PRACTICE)

```csharp
s1.Equals(s2, StringComparison.OrdinalIgnoreCase)
```

✔ Fast
✔ Culture-safe
✔ Explicit

---

### ❌ Avoid in exams

```csharp
s1.ToLower() == s2.ToLower()
```

Problems:

* Extra allocations
* Culture issues
* Considered bad practice

---

## 🔹 `==` vs `Equals`

```csharp
s1 == s2        // value comparison (strings override ==)
s1.Equals(s2)  // safer, more explicit
```

✔ Prefer `Equals` in exams.

---

## 🔹 Commonly Used String Methods

### Trim family

```csharp
s.Trim();       // removes spaces both ends
s.TrimStart();
s.TrimEnd();
```

Used for cleaning user input.

---

### Contains / StartsWith / EndsWith

```csharp
s.Contains("abc");
s.StartsWith("Mr");
s.EndsWith(".com");
```

Case-insensitive version:

```csharp
s.Contains("abc", StringComparison.OrdinalIgnoreCase)
```

---

## 🔹 Split (VERY COMMON)

```csharp
string[] parts = s.Split(',');
```

Example:

```csharp
"Alice,Bob,Charlie".Split(',')
```

Result:

```
["Alice", "Bob", "Charlie"]
```

---

## 🔹 Join

```csharp
string result = string.Join("-", arr);
```

Example:

```csharp
string.Join("$", new[] { "A", "B", "C" })
```

Output:

```
A$B$C
```

---

## 🔹 Substring

```csharp
s.Substring(startIndex);
s.Substring(startIndex, length);
```

Example:

```csharp
"HelloWorld".Substring(0, 5) // Hello
```

⚠️ Index errors are common — be careful.

---

## 🔹 Replace

```csharp
s.Replace("old", "new");
```

* Replaces **all occurrences**
* Returns new string

---

## 🔹 IndexOf / LastIndexOf

```csharp
s.IndexOf("a");
s.LastIndexOf("a");
```

* Returns `-1` if not found
* Can be used with `StringComparison`

---

## 🔹 String Formatting

### Interpolation (BEST)

```csharp
$"{name}${price}${qty}"
```

Used heavily in output formatting questions.

---

### string.Format (older style)

```csharp
string.Format("{0}${1}", name, price);
```

---

## 🔹 Parsing Strings to Numbers

```csharp
int x = int.Parse(s);
double d = double.Parse(s);
```

Safe version:

```csharp
int.TryParse(s, out x);
```

---

## 🔹 StringBuilder (When to use)

Used when:

* Many concatenations in a loop

```csharp
StringBuilder sb = new StringBuilder();
sb.Append("Hello");
sb.Append("World");
```

❌ Usually NOT required in exams unless explicitly mentioned.

---

## 🔹 Null / Empty / Whitespace Checks

```csharp
string.IsNullOrEmpty(s);
string.IsNullOrWhiteSpace(s);
```

✔ Use this instead of manual checks.

---

## 🔹 Real Exam Example (from our discussion)

```csharp
x.Author.Equals(author, StringComparison.OrdinalIgnoreCase)
```

Why this wins marks:

* Explicit
* Correct
* No hidden bugs

---

## 🔹 Common Exam Mistakes 🚫

* Forgetting strings are immutable
* Using `ToLower()` instead of `StringComparison`
* Not reassigning modified strings
* Index out of range in `Substring`
* Comparing strings with `==` without thinking

---

## 🧠 One-Line Mental Model

> **Strings never change — methods return new strings**

---

## ✅ Exam Strategy

* Prefer `Equals(..., StringComparison.OrdinalIgnoreCase)`
* Assign results back
* Use interpolation for output
* Don’t over-optimize unless asked

---

