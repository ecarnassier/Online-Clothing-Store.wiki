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

📄 [combinations-2way.csv](https://github.com/ecarnassier/Online-Clothing-Store/blob/25-combinations-2-way-coverage/analysis/combinations/model.txt) · [model.txt](https://github.com/ecarnassier/Online-Clothing-Store/blob/25-combinations-2-way-coverage/analysis/combinations/combinations-2way.csv)

## 3-way uniform strength coverage

> **Author:** Kateryna Padusenko · **Tool:** ACTS 3.2 · **Algorithm:** IPOG (Strength: 3)

Every valid triple of values of any three parameters appears in at least one test case.

| Metric | Value |
|---|---|
| Number of test cases | **210** |
| Covered 3-way combinations | 8 730 (100 %) |
| Exhaustive testing (without constraints) | 1 296 000 |

Without combinatorial testing, all 1 296 000 combinations would have to be tested.
The 3-way set reduces this to 210 test cases. Higher interaction strength provides more thorough defect detection at the cost of a larger test suite.

Coverage grows progressively and reaches 100 % at test 210.

![3-way coverage graph](https://github.com/user-attachments/assets/836e4b1d-e526-4286-a35c-5a125f7afa28)
📄 [combinations-3way.csv](https://github.com/ecarnassier/Online-Clothing-Store/blob/27-combinations-3-way-coverage-comparison/analysis/combinations/combinations-3way.csv)