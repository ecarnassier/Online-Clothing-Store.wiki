## 2-way uniform strength coverage

> **Author:** Ester Carnassier · **Tool:** ACTS 3.2 · **Algorithm:** IPOG

Every valid pair of values of any two parameters appears in at least one test case.

| Metric | Value |
|---|---|
| Number of test cases | **38** |
| Covered 2-way combinations | 749 (100 %) |
| Exhaustive testing (without constraints) | 1 296 000 |

Without combinatorial testing, all 1 296 000 combinations would have to be tested.
The 2-way set reduces this to 38 test cases. The theoretical minimum is 30 (6 × 5, the two largest domains);
constraints prevent denser packing of pairs.

Coverage grows quickly at first – about 50 % of pairs after 10 tests, 90 % after 24 tests –
and reaches 100 % at test 38.

![2-way coverage graph](https://github.com/user-attachments/assets/ba14a029-7cd2-4040-8741-7f8e36255354)

📄 [combinations-2way.csv](https://github.com/ecarnassier/Online-Clothing-Store/blob/dev/analysis/combinations/combinations-2way.csv) · [model.txt](https://github.com/ecarnassier/Online-Clothing-Store/blob/dev/analysis/combinations/model.txt)

## Mixed strength coverage
 
> **Author:** Oleksandr Sadovnik · **Tool:** ACTS 3.2 · **Algorithm:** IPOG (Strength: mixed)
 
Every valid pair of values of any two parameters appears in at least one test case,
and every valid triple of values of `Category`, `TypeFilter`, `Size` and `InStock` appears in at least one test case.
 
| Metric | Value |
|---|---|
| Number of test cases | **53** |
| Covered 2-way combinations (all parameters) | 749 (100 %) |
| Covered 3-way combinations (`Category`, `TypeFilter`, `Size`, `InStock`) | 126 (100 %) |
| Exhaustive testing (without constraints) | 1 296 000 |
 
These four parameters get strength 3 because the specification links them: allowed attributes and sizes depend
on the category (C-R2, S-R2), and size and stock must hold for the same variant (ST-R2).
No rule links three of the other parameters, so pairwise coverage is enough for them.
 
The mixed-strength set needs 53 test cases: 15 more than 2-way and 148 fewer than 3-way.
The 2-way set covers only 88 of the 126 triples (70 %).
 
Coverage grows quickly at first – about 50 % after 11 tests, 90 % after 28 tests – and reaches 100 % at test 53.
 
![Mixed-strength coverage graph](https://github.com/user-attachments/assets/24a3ac15-41b5-46db-99ac-98d333de33a4)
 📄 [combinations-mixed.csv](https://github.com/ecarnassier/Online-Clothing-Store/blob/dev/analysis/combinations/combinations-mixed.csv) · [model-mixed.txt](https://github.com/ecarnassier/Online-Clothing-Store/blob/dev/analysis/combinations/model-mixed.txt)

## 3-way uniform strength coverage

> **Author:** Kateryna Padusenko · **Tool:** ACTS 3.2 · **Algorithm:** IPOG (Strength: 3)

Every valid triple of values of any three parameters appears in at least one test case.

| Metric | Value |
|---|---|
| Number of test cases | **201** |
| Covered 3-way combinations | 7 553 (100 %) |
| Exhaustive testing (without constraints) | 1 296 000 |

Without combinatorial testing, all 1 296 000 combinations would have to be tested.
The 3-way set reduces this to 201 test cases. Higher interaction strength provides more thorough defect detection at the cost of a larger test suite.

Coverage grows progressively and reaches 100 % at test 201.

![3-way coverage graph](https://github.com/ecarnassier/Online-Clothing-Store/blob/29-process-testing-wishlist/analysis/processes/wishlist/WishlistProcessTestingGraphA.png)
📄 [combinations-3way.csv](https://github.com/ecarnassier/Online-Clothing-Store/blob/dev/analysis/combinations/combinations-3way.csv)

## Comparison
 
| Coverage | Strength | Test cases | Covered combinations | All valid triples covered | Triples of `Category`, `TypeFilter`, `Size`, `InStock` covered | Share of exhaustive testing |
|---|---|:---:|:---:|:---:|:---:|:---:|
| 2-way | 2 for all parameters | 38 | 749 | 3 678 of 7 553 (49 %) | 88 of 126 (70 %) | 0.003 % |
| Mixed strength | 2 for all, 3 for `Category`, `TypeFilter`, `Size`, `InStock` | 53 | 875 (749 + 126) | 4 462 of 7 553 (59 %) | 126 of 126 (100 %) | 0.004 % |
| 3-way | 3 for all parameters | 201 | 7 553 | 7 553 of 7 553 (100 %) | 126 of 126 (100 %) | 0.016 % |
| Exhaustive (without constraints)| – | 1 296 000 | – | – | – | 100 % |
 
3-way coverage needs 5.3× more test cases than 2-way (201 vs 38).
Mixed strength needs 53 test cases, 3.8× fewer than 3-way. It covers all triples of the four parameters
linked by the specification (category-dependent attributes and sizes, size and stock on the same variant),
which the 2-way set covers only to 70 %, and keeps the remaining parameters pairwise.
 