### Decision points

| Decision point | Inputs | Outputs |
|:---:|:---:|:---:|
| start | – | 1 |
| A | 1 | 2, 3 |
| B | 2, 4 | 4, 5 |
| C | 3, 6 | 6, 7 |
| D | 5, 7, 8 | 8, 9 |
| end | 9 | – |

### TDL = 1

| Border nodes | Inputs | Outputs | Combinations | Test cases |
|:---:|:---:|:---:|---|---|
| A | 1 | 2, 3 | 1 | 1-2-4-5-8-9 |
| B | 2, 4 | 4, 5 | 2, 4 | 1-3-6-7-9 |
| C | 3, 6 | 6, 7 | 3, 6 | |
| D | 5, 7, 8 | 8, 9 | 5, 7, 8 | |
| end | 9 | – | 9 | |

**The final test set for TDL = 1**

| No. | Test cases |
|:---:|---|
| 1. | 1-2-4-5-8-9 |
| 2. | 1-3-6-7-9 |

The length of the test set is: **11**

### TDL = 2

| Border nodes | Inputs | Outputs | Combinations | Test cases |
|:---:|:---:|:---:|---|---|
| A | 1 | 2, 3 | 1-2, 1-3 | 1-2-4-4-5-8-8-9 |
| B | 2, 4 | 4, 5 | 2-4, 2-5, 4-4, 4-5 | 1-2-5-9 |
| C | 3, 6 | 6, 7 | 3-6, 3-7, 6-6, 6-7 | 1-3-6-6-7-8-9 |
| D | 5, 7, 8 | 8, 9 | 5-8, 5-9, 7-8, 7-9, 8-8, 8-9 | 1-3-7-9 |
| end | 9 | – | 9 | |

**The final test set for TDL = 2**

| No. | Test cases |
|:---:|---|
| 1. | 1-2-4-4-5-8-8-9 |
| 2. | 1-2-5-9 |
| 3. | 1-3-6-6-7-8-9 |
| 4. | 1-3-7-9 |

The length of the test set is: **23**

### TDL = 3

| Border nodes | Inputs | Outputs | Combinations | Test cases |
|:---:|:---:|:---:|---|---|
| A | 1 | 2, 3 | 1-2-4, 1-2-5, 1-3-6, 1-3-7 | 1-2-4-4-4-5-8-8-8-9 |
| B | 2, 4 | 4, 5 | 2-4-4, 2-4-5, 2-5-8, 2-5-9, 4-4-4, 4-4-5, 4-5-8, 4-5-9 | 1-2-4-5-9 |
| C | 3, 6 | 6, 7 | 3-6-6, 3-6-7, 3-7-8, 3-7-9, 6-6-6, 6-6-7, 6-7-8, 6-7-9 | 1-2-5-8-9 |
| D | 5, 7, 8 | 8, 9 | 5-8-8, 5-8-9, 5-9, 7-8-8, 7-8-9, 7-9, 8-8-8, 8-8-9, 8-9 | 1-2-5-9 |
| end | 9 | – | 9 | 1-3-6-6-6-7-8-8-9 |
| | | | | 1-3-6-7-9 |
| | | | | 1-3-7-8-9 |
| | | | | 1-3-7-9 |

**The final test set for TDL = 3**

| No. | Test cases |
|:---:|---|
| 1. | 1-2-4-4-4-5-8-8-8-9 |
| 2. | 1-2-4-5-9 |
| 3. | 1-2-5-8-9 |
| 4. | 1-2-5-9 |
| 5. | 1-3-6-6-6-7-8-8-9 |
| 6. | 1-3-6-7-9 |
| 7. | 1-3-7-8-9 |
| 8. | 1-3-7-9 |

The length of the test set is: **47**

[Process-Testing-Graph-A](https://github.com/user-attachments/assets/78a585fa-b07d-4541-9343-73d5bc06dbd1)  ·  [Process-Testing-Graph-B](https://github.com/user-attachments/assets/63265e9c-3459-42c8-8500-ea55293a7cfc)

### Decision points for wishlist

| Decision point | Inputs | Outputs |
|:---:|:---:|:---:|
| start | – | 1 |
| A | 1 | 2, 3 |
| B | 2, 3, 6 | 4, 5 |
| C | 4 | 6, 7 |
| D | 5, 8 | 8, 9 |
| end | 7, 9 | – |

### TDL = 1

| Border nodes | Inputs | Outputs | Combinations | Test cases |
|:---:|:---:|:---:|---|---|
| A | 1 | 2, 3 | 1 | 1-2-4-6-5-8-9 |
| B | 2, 3, 6 | 4, 5 | 2, 3, 6 | 1-3-4-7 |
| C | 4 | 6, 7 | 4 | |
| D | 5, 8 | 8, 9 | 5, 8 | |
| end | 7, 9 | – | 7, 9 | |

**The final test set for TDL = 1**

| No. | Test cases |
|:---:|---|
| 1. | 1-2-4-6-5-8-9 |
| 2. | 1-3-4-7 |

The length of the test set is: **11**

### TDL = 2

| Border nodes | Inputs | Outputs | Combinations | Test cases |
|:---:|:---:|:---:|---|---|
| A | 1 | 2, 3 | 1-2, 1-3 | 1-2-4-7 |
| B | 2, 3, 6 | 4, 5 | 2-4, 2-5, 3-4, 3-5, 6-4, 6-5 | 1-2-5-8-8-9 |
| C | 4 | 6, 7 | 4-6, 4-7 | 1-3-5-9 |
| D | 5, 8 | 8, 9 | 5-8, 5-9, 8-8, 8-9 | 1-3-4-6-4-7 |
| end | 7, 9 | – | 7, 9 | 1-3-4-6-5-9 |

**The final test set for TDL = 2**

| No. | Test cases |
|:---:|---|
| 1. | 1-2-4-7 |
| 2. | 1-2-5-8-8-9 |
| 3. | 1-3-5-9 |
| 4. | 1-3-4-6-4-7 |
| 5. | 1-3-4-6-5-9 |

The length of the test set is: **26**

### TDL = 3

| Border nodes | Inputs | Outputs | Combinations | Test cases |
|:---:|:---:|:---:|---|---|
| A | 1 | 2, 3 | 1-2-4, 1-2-5, 1-3-4, 1-3-5 | 1-2-4-6-4-6-5-8-8-8-9 |
| B | 2, 3, 6 | 4, 5 | 2-4-6, 2-4-7, 2-5-8, 2-5-9, 3-4-6, 3-4-7, 3-5-8, 3-5-9, 6-4-6, 6-4-7, 6-5-8, 6-5-9 | 1-2-4-7 |
| C | 4 | 6, 7 | 4-6-4, 4-6-5, 4-7 | 1-2-5-8-9 |
| D | 5, 8 | 8, 9 | 5-8-8, 5-8-9, 5-9, 8-8-8, 8-8-9, 8-9 | 1-2-5-9 |
| end | 7, 9 | – | 7, 9 | 1-3-4-6-4-7 |
| | | | | 1-3-4-7 |
| | | | | 1-3-4-6-5-9 |
| | | | | 1-3-5-8-9 |
| | | | | 1-3-5-9 |

**The final test set for TDL = 3**

| No. | Test cases |
|:---:|---|
| 1. | 1-2-4-6-4-6-5-8-8-8-9 |
| 2. | 1-2-4-7 |
| 3. | 1-2-5-8-9 |
| 4. | 1-2-5-9 |
| 5. | 1-3-4-6-4-7 |
| 6. | 1-3-4-7 |
| 7. | 1-3-4-6-5-9 |
| 8. | 1-3-5-8-9 |
| 9. | 1-3-5-9 |

The length of the test set is: **49**

[Wishlist-Process-Testing-Graph-A]()  ·  [Wishlist-Process-Testing-Graph-B]()