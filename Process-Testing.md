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

### Test cases for wishlist

One test case per test path; a path used in several test sets has one test case.

| ID | Test path | TDL | Test data | Steps | Expected result |
|:---:|---|:---:|---|---|---|
| TC1 | 1-2-4-6-5-8-9 | 1 | wishlist contains Basic Tee and Graphic Tee; Graphic Tee (S: 0, M: 5) | add Basic Tee to wishlist → view wishlist → click remove on Basic Tee → on Graphic Tee select size S → select size M → move to cart | "Already in wishlist" warning is shown; Basic Tee is removed but wishlist is not empty; size S shows "Out of stock" warning; size M is added to cart successfully |
| TC2 | 1-3-4-7 | 1, 3 | empty wishlist; Basic Tee | add Basic Tee to wishlist → view wishlist → click remove on Basic Tee | item is added successfully; removing it empties the wishlist; "Wishlist is empty" state is displayed, ending the flow |
| TC3 | 1-2-4-7 | 2, 3 | wishlist contains Basic Tee; Basic Tee | add Basic Tee to wishlist → view wishlist → click remove on Basic Tee | "Already in wishlist" warning is shown; removing it empties the wishlist; "Wishlist is empty" state is displayed |
| TC4 | 1-2-5-8-8-9 | 2 | wishlist contains Linen Tee; Linen Tee (S: 0, M: 0, L: 5) | add Linen Tee to wishlist → view wishlist → select size S → select size M → select size L → move to cart | "Already in wishlist" warning is shown; sizes S and M both show "Out of stock" warnings; size L is successfully added to cart |
| TC5 | 1-3-5-9 | 2, 3 | empty wishlist; Linen Tee (M: 5) | add Linen Tee to wishlist → view wishlist → select size M → move to cart | item is added successfully; size M is in stock; item is moved to cart |
| TC6 | 1-3-4-6-4-7 | 2, 3 | wishlist contains Graphic Tee; Basic Tee | add Basic Tee to wishlist → view wishlist → click remove on Graphic Tee → click remove on Basic Tee | Basic Tee is added; removing Graphic Tee leaves wishlist not empty; removing Basic Tee empties the wishlist; "Wishlist is empty" state is displayed |
| TC7 | 1-3-4-6-5-9 | 2, 3 | wishlist contains Graphic Tee; Basic Tee (M: 5) | add Basic Tee to wishlist → view wishlist → click remove on Graphic Tee → on Basic Tee select size M → move to cart | Basic Tee is added; removing Graphic Tee leaves wishlist not empty; size M of Basic Tee is successfully moved to cart |
| TC8 | 1-2-4-6-4-6-5-8-8-8-9 | 3 | wishlist contains Basic Tee, Graphic Tee, Linen Tee; Basic Tee (XS: 0, S: 0, M: 0, L: 5) | add Basic Tee to wishlist → view wishlist → remove Graphic Tee → remove Linen Tee → on Basic Tee select XS → select S → select M → select L → move to cart | "Already in wishlist" warning is shown; wishlist remains not empty after the first two removals; sizes XS, S, and M show "Out of stock"; size L is moved to cart |
| TC9 | 1-2-5-8-9 | 3 | wishlist contains Basic Tee; Basic Tee (S: 0, M: 5) | add Basic Tee to wishlist → view wishlist → select size S → select size M → move to cart | "Already in wishlist" warning is shown; size S shows "Out of stock" warning; size M is moved to cart |
| TC10 | 1-2-5-9 | 3 | wishlist contains Basic Tee; Basic Tee (M: 5) | add Basic Tee to wishlist → view wishlist → select size M → move to cart | "Already in wishlist" warning is shown; size M is moved to cart |
| TC11 | 1-3-5-8-9 | 3 | empty wishlist; Basic Tee (S: 0, M: 5) | add Basic Tee to wishlist → view wishlist → select size S → select size M → move to cart | item is added successfully; size S shows "Out of stock" warning; size M is moved to cart |

[Wishlist-Process-Testing-Graph-A]()  ·  [Wishlist-Process-Testing-Graph-B]()


### Decision points for checkout
 
| Decision point | Inputs | Outputs |
|:---:|:---:|:---:|
| start | – | 1 |
| A | 1, 2 | 2, 3 |
| B | 3 | 4, 5 |
| C | 4, 5 | 6, 7 |
| D | 6, 7 | 8, 9 |
| end | 8, 9 | – |
 
### TDL = 1
 
| Border nodes | Inputs | Outputs | Combinations | Test cases |
|:---:|:---:|:---:|---|---|
| A | 1, 2 | 2, 3 | 1, 2 | 1-2-3-4-6-8 |
| B | 3 | 4, 5 | 3 | 1-3-5-7-9 |
| C | 4, 5 | 6, 7 | 4, 5 |  |
| D | 6, 7 | 8, 9 | 6, 7 |  |
| end | 8, 9 | – | 8, 9 |  |
 
**The final test set for TDL = 1**
 
| No. | Test cases |
|:---:|---|
| 1. | 1-2-3-4-6-8 |
| 2. | 1-3-5-7-9 |
 
The length of the test set is: **11**
 
### TDL = 2
 
| Border nodes | Inputs | Outputs | Combinations | Test cases |
|:---:|:---:|:---:|---|---|
| A | 1, 2 | 2, 3 | 1-2, 1-3, 2-2, 2-3 | 1-2-2-3-4-6-8 |
| B | 3 | 4, 5 | 3-4, 3-5 | 1-3-5-6-9 |
| C | 4, 5 | 6, 7 | 4-6, 4-7, 5-6, 5-7 | 1-3-4-7-8 |
| D | 6, 7 | 8, 9 | 6-8, 6-9, 7-8, 7-9 | 1-3-5-7-9 |
| end | 8, 9 | – | 8, 9 |  |
 
**The final test set for TDL = 2**
 
| No. | Test cases |
|:---:|---|
| 1. | 1-2-2-3-4-6-8 |
| 2. | 1-3-5-6-9 |
| 3. | 1-3-4-7-8 |
| 4. | 1-3-5-7-9 |
 
The length of the test set is: **22**
 
### TDL = 3
 
| Border nodes | Inputs | Outputs | Combinations | Test cases |
|:---:|:---:|:---:|---|---|
| A | 1, 2 | 2, 3 | 1-2-2, 1-2-3, 1-3-4, 1-3-5, 2-2-2, 2-2-3, 2-3-4, 2-3-5 | 1-2-2-2-3-4-6-8 |
| B | 3 | 4, 5 | 3-4-6, 3-4-7, 3-5-6, 3-5-7 | 1-2-3-5-6-8 |
| C | 4, 5 | 6, 7 | 4-6-8, 4-6-9, 4-7-8, 4-7-9, 5-6-8, 5-6-9, 5-7-8, 5-7-9 | 1-3-4-7-8 |
| D | 6, 7 | 8, 9 | 6-8, 6-9, 7-8, 7-9 | 1-3-5-7-8 |
| end | 8, 9 | – | 8, 9 | 1-3-4-6-9 |
| | | | | 1-3-4-7-9 |
| | | | | 1-3-5-6-9 |
| | | | | 1-3-5-7-9 |
 
**The final test set for TDL = 3**
 
| No. | Test cases |
|:---:|---|
| 1. | 1-2-2-2-3-4-6-8 |
| 2. | 1-2-3-5-6-8 |
| 3. | 1-3-4-7-8 |
| 4. | 1-3-5-7-8 |
| 5. | 1-3-4-6-9 |
| 6. | 1-3-4-7-9 |
| 7. | 1-3-5-6-9 |
| 8. | 1-3-5-7-9 |
 
The length of the test set is: **44**
 
### Test cases for checkout
 
One test case per test path; a path used in several test sets has one test case.
 
| ID | Test path | TDL | Test data | Steps | Expected result |
|:---:|---|:---:|---|---|---|
| TC1 | 1-2-3-4-6-8 | 1 | guest; customer without a saved address; Linen Tee (M: 0, S: 6) | select Linen Tee M → select Linen Tee S → add to cart, proceed to checkout → log in → fill in the address form → let the reservation expire → confirm the order | M is shown as sold out; after login the cart is kept; the order is **not** created, the customer sees "reservation expired", the reserved piece is returned to stock (S: 6) |
| TC2 | 1-3-5-7-9 | 1, 2, 3 | logged-in customer with a saved address; Basic Tee (M: 5) | select Basic Tee M → add to cart, proceed to checkout → keep the saved address → confirm the order | the order is created; the cart is empty; stock of Basic Tee M is 4 |
| TC3 | 1-2-2-3-4-6-8 | 2 | guest; customer without a saved address; Graphic Tee (M: 0, L: 0), Linen Tee (S: 6) | select Graphic Tee M → select Graphic Tee L → select Linen Tee S → add to cart, proceed to checkout → log in → fill in the address form → let the reservation expire → confirm the order | both Graphic Tee sizes are shown as sold out; the order is **not** created, the reserved piece is returned to stock |
| TC4 | 1-3-5-6-9 | 2, 3 | logged-in customer without a saved address; Basic Tee (M: 5) | select Basic Tee M → add to cart, proceed to checkout → fill in the address form → confirm the order | no login step is shown; the order is created with the new address; stock of Basic Tee M is 4 |
| TC5 | 1-3-4-7-8 | 2, 3 | guest; customer with a saved address; Basic Tee (M: 5) | select Basic Tee M → add to cart, proceed to checkout → log in → keep the saved address → let the reservation expire → confirm the order | the saved address is pre-filled; the order is **not** created, the reserved piece is returned to stock (M: 5) |
| TC6 | 1-2-2-2-3-4-6-8 | 3 | guest; customer without a saved address; Graphic Tee (M: 0, L: 0), Linen Tee (M: 0, S: 6) | select Graphic Tee M → select Graphic Tee L → select Linen Tee M → select Linen Tee S → add to cart, proceed to checkout → log in → fill in the address form → let the reservation expire → confirm the order | all three sizes are shown as sold out; the order is **not** created, the reserved piece is returned to stock |
| TC7 | 1-2-3-5-6-8 | 3 | logged-in customer without a saved address; Linen Tee (M: 0, S: 6) | select Linen Tee M → select Linen Tee S → add to cart, proceed to checkout → fill in the address form → let the reservation expire → confirm the order | M is shown as sold out; no login step is shown; the order is **not** created, the reserved piece is returned to stock (S: 6) |
| TC8 | 1-3-5-7-8 | 3 | logged-in customer with a saved address; Basic Tee (M: 5) | select Basic Tee M → add to cart, proceed to checkout → keep the saved address → let the reservation expire → confirm the order | the order is **not** created, the reserved piece is returned to stock (M: 5) |
| TC9 | 1-3-4-6-9 | 3 | guest; customer without a saved address; Basic Tee (M: 5) | select Basic Tee M → add to cart, proceed to checkout → log in → fill in the address form → confirm the order | the order is created with the new address; the address is saved to the account; stock of Basic Tee M is 4 |
| TC10 | 1-3-4-7-9 | 3 | guest; customer with a saved address; Basic Tee (M: 5) | select Basic Tee M → add to cart, proceed to checkout → log in → keep the saved address → confirm the order | the order is created with the saved address; stock of Basic Tee M is 4 |
 
[Checkout-Process-Testing-Graph-A](https://github.com/user-attachments/assets/f5f5634a-4537-4e48-a091-1b13ed2c08cc)  ·  [Checkout-Process-Testing-Graph-B](https://github.com/user-attachments/assets/2a054370-c016-4382-80d8-ac459b8c77fe)
 