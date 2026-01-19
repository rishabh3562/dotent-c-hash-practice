using System;
using System.Collections.Generic;
using System.Linq;

namespace LinqPractice
{
    class Product
    {
        public int Id;
        public string Name;
        public int Price;
        public string Category;
    }

    class Program
    {
        static void Main()
        {
            // ============================
            // DATA SET (DO NOT CHANGE)
            // ============================

            List<Product> products = new()
            {
                new Product { Id=1, Name="Pen",      Price=10,  Category="Stationery" },
                new Product { Id=2, Name="Notebook", Price=50,  Category="Stationery" },
                new Product { Id=3, Name="Bag",      Price=500, Category="Accessories" },
                new Product { Id=4, Name="Bottle",   Price=150, Category="Accessories" },
                new Product { Id=5, Name="Pencil",   Price=5,   Category="Stationery" }
            };

            // =====================================================
            // TODO 1:
            // Get all products whose Price is greater than 50
            // Store result in: expensiveProducts
            // =====================================================

            // List<Product> expensiveProducts = 
            List<Product> expensiveProducts = products.Where(x => x.Price > 50).ToList();

            // =====================================================
            // TODO 2:
            // Count how many products belong to "Stationery"
            // Store result in: stationeryCount
            // =====================================================

            // int stationeryCount = 

            int stationeryCount = products.Count(x => x.Category.Equals("Stationery"));
            // =====================================================
            // TODO 3:
            // Get ONLY product names as List<string>
            // Store result in: productNames
            // =====================================================

            // List<string> productNames = 
            List<String> productNames = products.Select(x => x.Name).ToList();

            // =====================================================
            // TODO 4:
            // Find minimum price and maximum price
            // Store in: minPrice, maxPrice
            // =====================================================

            // int minPrice = 
            // int maxPrice = 
            int minPrice = products.Min(x => x.Price);
            int maxPrice = products.Max(x => x.Price);

            // =====================================================
            // TODO 5 (INTERVIEW CORE):
            // Get the PRODUCT OBJECT having the LOWEST price
            // Store result in: cheapestProduct
            // =====================================================

            // Product cheapestProduct = 
            Product? cheapestProduct = products.Where(x => x.Price == minPrice).FirstOrDefault();

            // =====================================================
            // TODO 6 (BONUS):
            // Get product names sorted by Price (low → high)
            // Store result in: sortedNames
            // =====================================================

            List<string> sortedNames = products.OrderBy(x => x.Price).Select(x => x.Name).ToList();


            // ============================
            // PRINT (DO NOT CHANGE)
            // ============================
            Console.WriteLine("Original list:");
            products.ForEach(p =>
                Console.WriteLine($"{p.Name} - {p.Price}")
            );

            Console.WriteLine("Stationery count: " + stationeryCount);
            Console.WriteLine("Min price: " + minPrice);
            Console.WriteLine("Max price: " + maxPrice);
            Console.WriteLine("Cheapest product: " + cheapestProduct.Name);

            Console.WriteLine("Sorted product names:");
            sortedNames.ForEach(n => Console.WriteLine(n));

            var sortedProducts =
    products.OrderBy(p => p.Price).ToList();

            Console.WriteLine("\nSorted by price:");
            sortedProducts.ForEach(p =>
                Console.WriteLine($"{p.Name} - {p.Price}")
            );

        }
    }
}

// using System;
// using System.Reflection.Metadata.Ecma335;
// using System.Collections.Generic;
// class Hello
// {

//     public static void Main(string[] args)
//     {
//         Dictionary<char, int> map = new Dictionary<char, int>();
//         string word = "hello";

//         foreach (var item in word)
//         {
//             if (map.ContainsKey(item))
//             {
//                 map[item]++;
//             }
//             else
//             {
//                 map[item]=1;
//             }
//         }

//         foreach(var item in word)
//         {
//             Console.WriteLine("count of: "+item+" is : "+map[item]);
//         }
// int sum=123;
//         Console.WriteLine($"the sum is {sum}");
//         Console.WriteLine($"the count is {map.Count}");
//     }
// }    