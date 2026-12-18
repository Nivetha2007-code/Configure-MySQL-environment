# Queries (Compass query bar)

Open the `products` collection > **Documents** tab and paste into the query bar.

## 1. Filter: what can I buy now?
**Filter**
```
{ status: "available" }
```
Returns the 7 products that are in stock.

![Query 1](screenshots/query-1.png)

## 2. Filter + sort: cheapest Grocery items first
**Filter**
```
{ category: "Grocery", status: "available" }
```
**Sort**
```
{ price: 1 }
```
Returns Wheat Flour (55), Tea Powder (120), Rice Bag (320) in that order.

![Query 2](screenshots/query-2.png)

## 3. Filter: products that need restocking
**Filter**
```
{ stock: 0 }
```
Returns the 3 out-of-stock products.

![Query 3](screenshots/query-3.png)

## Index
In the **Indexes** tab I created an index on `{ category: 1 }` because I search by category often.

![Index](screenshots/index.png)
