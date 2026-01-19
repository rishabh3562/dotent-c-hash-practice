# 📘 LINQ Practice — BookStore Functions

## 🧩 Problem Context
You are implementing two LINQ-based methods inside the `BookStore` class.

- Data source: `Book[] bookList`
- Goal: filtering, ordering, transforming using LINQ
- Constraints:
  - Case-insensitive string comparison
  - Return `null` when no valid result exists
  - Create **new objects**, do not mutate originals

---

## ✍️ Method 1: Find Book With Minimum Price By Author

### Requirement
- Filter books by `author` (case-insensitive)
- From filtered books, return the one with **minimum price**
- If no book matches, return `null`

### Your Implementation
```csharp
// Paste your method here
using System;
using System.Linq;

class Book
{
    public string Title { get; set; }
    public string Author { get; set; }
    public double Price { get; set; }
    public int Copies { get; set; }
    public bool IsDigital { get; set; }

    public Book(string title, string author, double price, int copies, bool isDigital)
    {
        Title = title;
        Author = author;
        Price = price;
        Copies = copies;
        IsDigital = isDigital;
    }
}

class BookStore
{
    public Book[] bookList = new Book[]
    {
        new Book("Clean Code", "Robert Martin", 500, 10, false),
        new Book("The Pragmatic Programmer", "Andy Hunt", 450, 5, true),
        new Book("Refactoring", "Martin Fowler", 600, 7, true),
        new Book("Agile Principles", "Robert Martin", 400, 3, false),
        new Book("Design Patterns", "GoF", 700, 4, true)
    };

    // ✍️ YOU WRITE ONLY THIS
    public Book FindBookWithMinPriceByAuthor(string author)
    {
        // TODO
        
        Book? ans= bookList.Where(x=>x.Author.Equals(author,StringComparison.OrdinalIgnoreCase)).OrderBy(x=>x.Price).FirstOrDefault();
        return ans;
    }

    // ✍️ YOU WRITE ONLY THIS
    public Book[] UpdatePriceOfDigitalBooks()
    {
        // TODO
        Book[] ans = bookList.Where(x=>x.IsDigital).Select(b=> new Book(b.Title,b.Author,b.Price+ (b.Price/10),b.Copies,b.IsDigital) ).ToArray();

        return ans;
    }
}

class Program
{
    static void Main()
    {
        BookStore store = new BookStore();

        Console.WriteLine("=== Find Min Price Book by Author ===");
        Book b = store.FindBookWithMinPriceByAuthor("Robert Martin");

        if (b != null)
            Console.WriteLine($"{b.Title}${b.Author}${b.Price}${b.Copies}${b.IsDigital}");
        else
            Console.WriteLine("No book found");

        Console.WriteLine("\n=== Update Price of Digital Books ===");
        Book[] updated = store.UpdatePriceOfDigitalBooks();

        if (updated != null)
        {
            foreach (Book book in updated)
                Console.WriteLine($"{book.Title}${book.Author}${book.Price}${book.Copies}${book.IsDigital}");
        }
        else
        {
            Console.WriteLine("No digital book found");
        }
    }
}
