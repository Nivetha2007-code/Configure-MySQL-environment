# Configuring MongoDB Compass - Small Shop

## Versions
- MongoDB Server (or Atlas): REPLACE
- MongoDB Compass: REPLACE

## App idea
A small neighbourhood shop that tracks its products and orders.

## Collections
**products** (10 documents): `sku` (unique id), `name`, `category`, `price`, `stock`, `status`
**orders** (5 documents): `orderId` (unique id), `customer`, `sku`, `quantity`

Sample data: [data/products.json](data/products.json), [data/orders.json](data/orders.json)

## Steps
1. Installed MongoDB Community Server and Compass from the official site: https://www.mongodb.com/try/download/community
2. Opened Compass and connected to `mongodb://localhost:27017` (for Atlas, I would use my own connection string and keep it out of the repo).
3. Created database `shop` with collection `products`, then `orders`.
4. Used **ADD DATA > Import JSON or CSV file** to import both files from `data/`.
5. Ran filter and sort queries in the query bar (see [queries.md](queries.md)).
6. Created an index on `category` in the **Indexes** tab.
7. Opened the **Schema** tab and clicked **Analyze Schema**.

## Screenshots
**Compass connected**

![Connected](screenshots/compass-connected.png)

**Data imported**

![Import](screenshots/import.png)

**Schema tab**

![Schema](screenshots/schema-tab.png)

Query and index screenshots are in [queries.md](queries.md).

## Problems I faced
REPLACE: the problem and how you fixed it (or "None").

## What I would add next
REPLACE: for example a customers collection, or an index on `sku`.

## What I learned
REPLACE: 2 or 3 lines in your own words.
