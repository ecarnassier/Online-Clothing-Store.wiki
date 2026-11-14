<div align="center">

# 🛍️ Online Clothing Store

**Team semester project at CTU FEL**
Database Systems II · Software Testing

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Cassandra](https://img.shields.io/badge/Cassandra-1287B1?style=for-the-badge&logo=apachecassandra&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=for-the-badge&logo=neo4j&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=for-the-badge&logo=keycloak&logoColor=white)

</div>

---

## 📌 About the project

An e-commerce platform for an online clothing store. Customers browse a catalog organised
into categories, filter items by size, colour, price and category-specific attributes,
keep a wishlist, add items to a cart with temporary stock reservation and place orders.

The same system is used as the semester project for two courses: one focuses on how
the data is modelled and stored, the other on how the system is analysed and tested.

➡️ [[Functional Requirements]]

---

## 🗃️ Polyglot persistence

Each part of the system uses the database that fits its access pattern best.

| Database | Used for | Why |
|---|---|---|
| **MongoDB** | product catalog, category tree, users, orders, wishlists | flexible documents for products with category-specific attributes and embedded variants |
| **Redis** | stock reservations, popularity ranking, recently viewed products, query cache | in-memory speed, atomic counters, sorted sets, expiring temporary state |
| **Cassandra** | history of user activity events (views, cart additions, purchases) | append-heavy time-series data with high write rate |
| **Neo4j** | product recommendations ("frequently bought together") | relationships between customers, orders and products are the core of the queries |

---

## 📚 Courses

<table>
<tr>
<th width="50%">🗄️ Database Systems II</th>
<th width="50%">🧪 Software Testing</th>
</tr>
<tr>
<td valign="top">

Data modelling and querying in four NoSQL databases:
MongoDB, Redis, Cassandra and Neo4j,
each applied to a different part of the store.

**➡️ [[Database Systems II]]**

</td>
<td valign="top">

Test analysis, automated tests on multiple levels,
project management and CI/CD pipeline
for the product search, cart, wishlist and orders.

**➡️ [[Software Testing]]**

</td>
</tr>
</table>

---

## 🧱 Repository overview

| Path | Content |
|---|---|
| `src/` | Spring Boot application |
| `homework/` | Database Systems II homeworks (MongoDB, Redis, Cassandra, Neo4j) |
| `analysis/` | test analysis artifacts (ACTS models, CSV combinations, process graphs) |
| `keycloak/` | realm export for authentication |
| `compose.yaml` | databases and Keycloak for local development |

---

## 👥 Team

| Member | Role |
|---|---|
| Estеr Cаrnаssiеr | … |
| Kateryna Padusenko | … |
| Oleksandr Sadovnik | … |