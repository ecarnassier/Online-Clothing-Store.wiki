[[Home]] › [[Software Testing]] › **Checkpoint 1 – Analysis**

# Checkpoint 1 – Analytical Part

The goal of the analytical part is to design test cases **before** the implementation:
we define the expected behaviour of the system and derive test inputs and scenarios from it.
The results are used later in Checkpoint 3 as the basis for automated tests.

## Tested interface

The analysis focuses on the **product search API** `GET /api/products` (FR-4, FR-5).
It was chosen because it is not a simple form: it has 12 mostly optional parameters
and several cross-parameter rules – for example, the allowed attributes and sizes
depend on the selected category.

The processes for process testing cover the account, wishlist and checkout parts of the store.

## Overview

| Area | Points | Content |
|---|:---:|---|
| Boundary values & equivalence classes | 3 | rules, equivalence classes and boundary values of all search parameters |
| Input data combinations | 3 | 2-way, mixed-strength and 3-way combinations generated in ACTS |
| Process testing | 3 | 3 processes modelled as graphs, test paths for TDL 1–3 |
| Git repository | 1 | members, roles, labels, milestones with due dates |

## Work division

Each area is split into three parts so that every team member contributes to every area.

| Area | Estеr Cаrnаssiеr | Oleksandr Sadovnik | Kateryna Padusenko |
|---|---|---|---|
| Boundary values & equivalence classes | category & attributes | sizes, stock & price | name search, brand, color, sort & pagination |
| Input data combinations | 2-way | mixed strength | 3-way & comparison |
| Process testing | account | wishlist | checkout |

## Artifacts in the repository

| Path | Content |
|---|---|
| `analysis/combinations/` | ACTS model and generated CSV files |
| `analysis/processes/` | process graphs |