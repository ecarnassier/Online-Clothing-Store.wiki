## 1. Category & type-specific attributes

### Category tree
Two levels: gender → category. Products belong only to **leaf** categories;
root nodes (`women`, `men`) are used for navigation only.

| Leaf category | Attributes and allowed values |
|---|---|
| `women-tshirts`, `men-tshirts` | `neckline`: crew, v-neck, polo · `sleeveLength`: short, long |
| `women-jackets`, `men-jackets` | `closure`: zip, buttons · `hood`: yes, no |
| `women-trousers`, `men-trousers`, `women-jeans`, `men-jeans` | `rise`: low, mid, high · `fit`: slim, regular, relaxed, wide |
| `women-skirts` | `rise`: low, mid, high · `length`: mini, midi, maxi |
| `women-sneakers`, `men-sneakers` | `soleMaterial`: rubber, leather, foam |

### Rules (specification)
- **C-R1** at least one of `category` or `q` must be set.
- **C-R2** an attribute is allowed only if it is listed in the selected category's attributes.
- **C-R3** an attribute value must be one of the allowed values for that attribute.
- **C-R4** attributes are not allowed without a category.

### Equivalence class types by input type
| Parameter | Input type | Boundary values |
|---|---|---|
| `category` | discrete values | not applicable |
| `attr.<name>` | discrete values (depends on `category`) | not applicable |
| attribute value | discrete values (depends on the attribute) | not applicable |

All parameters in this part are discrete values, therefore no boundary values
are applicable; the parameters are fully covered by equivalence classes.

### Equivalence classes
Validity types: **V** – valid EC · **IB** – invalid EC from business view ·
**IT** – invalid EC from technical view.

| ID | Parameter | Equivalence class | Type | Representative values | Expected result |
|---|---|---|:---:|---|---|
| C1 | category | not set, `q` set | V | `q=tee` | 200, search across all categories |
| C1b | category | not set, `q` not set | IB | `minPrice=500` | 400 – category or search query required |
| C2 | category | existing leaf category | V | `women-tshirts` | 200, products of the category |
| C3 | category | existing root category | IB | `women` | 400 – not a leaf category |
| C4 | category | well-formed id, category does not exist | IB | `women-hats` | 404 – category not found |
| C5 | category | empty value | IT | `category=` | 400 – empty category |
| C6 | category | malformed value | IT | `category=%%%` / 300 characters | 400 – invalid category |
| C7 | attr | allowed for the category | V | `women-tshirts` + `attr.neckline=crew` | 200, filtered |
| C8 | attr | several allowed for the category | V | `women-tshirts` + `attr.neckline=crew` + `attr.sleeveLength=short` | 200, both applied |
| C9 | attr | existing attribute of another category | IB | `women-tshirts` + `attr.rise=high` | 400 – attribute not available |
| C10 | attr | allowed + not allowed together | IB | `women-tshirts` + `attr.neckline=crew` + `attr.rise=high` | 400 – attribute not available |
| C11 | attr | without category | IB | `attr.neckline=crew` | 400 – category required |
| C12 | attr | unknown attribute name | IT | `women-tshirts` + `attr.pockets=2` | 400 – unknown attribute |
| C13 | attr value | allowed value | V | `attr.neckline=crew` | 200, filtered |
| C14 | attr value | value not in the allowed list | IB | `attr.neckline=turtleneck` | 400 – invalid value |
| C15 | attr value | empty value | IT | `attr.neckline=` | 400 – empty value |

### Values relevant to test (input for combinations)
Only valid classes are used for combinations; invalid classes are tested separately, one at a time.
One leaf category is selected as a representative of each set of attributes.

| API parameter | Abbreviation | Values relevant to test |
|---|---|---|
| category | `Category` | `-`, `women-tshirts`, `men-jackets`, `women-trousers`, `women-skirts`, `men-sneakers` |
| type-specific attribute | `TypeFilter` | `-`, `neckline`, `closure`, `rise`, `soleMaterial` |

`-` = parameter not set.

## 2. Sizes, stock & price
 
### Size sets
Every leaf category belongs to exactly one size set.
 
| Size set | Leaf categories | Allowed sizes |
|---|---|---|
| letter | `women-tshirts`, `men-tshirts`, `women-jackets`, `men-jackets`, `women-skirts` | `XS`, `S`, `M`, `L`, `XL`, `XXL` (case-insensitive) |
| waist | `women-trousers`, `men-trousers`, `women-jeans`, `men-jeans` | whole numbers 24–40 (inches) |
| shoeEU | `women-sneakers`, `men-sneakers` | whole numbers 35–47 (EU) |
 
### Rules (specification)
- **S-R1** `size` is allowed only together with `category`.
- **S-R2** before validation, `size` is converted to upper case (`m` → `M`, `xl` → `XL`).
  The converted value must be one of the allowed sizes of the selected category's size set.
- **S-R3** only one `size` value can be selected.
- **ST-R1** `inStock` accepts only `true` or `false`:
  - `true` – only products that have at least one variant with `stock > 0`,
  - `false` – only products that have no variant with `stock > 0` (sold out),
  - not set – stock is not taken into account.
- **ST-R2** if `size` is set, `inStock` is evaluated only on the variants of that size –
  both conditions must hold for the **same variant**.
- **P-R1** `minPrice` and `maxPrice` are whole numbers (CZK) in the range 0–50 000.
- **P-R2** if both are set, `minPrice ≤ maxPrice` (`minPrice = maxPrice` is allowed).
- **P-R3** both limits are inclusive: a product is returned if `minPrice ≤ price ≤ maxPrice`.
### Equivalence class types by input type
| Parameter | Input type | Boundary values |
|---|---|---|
| `size` (letter set) | discrete values (depends on `category`) | not applicable |
| `size` (waist set) | interval [24, 40], whole numbers | 23, 24, 25, 39, 40, 41 |
| `size` (shoeEU set) | interval [35, 47], whole numbers | 34, 35, 36, 46, 47, 48 |
| `inStock` | discrete values (boolean) | not applicable |
| `minPrice`, `maxPrice` | interval [0, 50 000], whole numbers | −1, 0, 1, 49 999, 50 000, 50 001 |
| `minPrice` vs `maxPrice` | relation `minPrice ≤ maxPrice` | min = max − 1, min = max, min = max + 1 |
 
### Equivalence classes
Validity types: **V** – valid EC · **IB** – invalid EC from business view ·
**IT** – invalid EC from technical view.
 
| ID | Parameter | Equivalence class | Type | Representative values | Expected result |
|---|---|---|:---:|---|---|
| S1 | size | not set | V | `category=women-tshirts` | 200, no size filter |
| S2 | size | letter size of the category | V | `women-tshirts` + `size=M` | 200, products with a variant in size M |
| S2b | size | letter size of the category in lower or mixed case | V | `women-tshirts` + `size=m` / `size=Xl` | 200, same result as `size=M` / `size=XL` |
| S3 | size | waist size in the range | V | `women-trousers` + `size=32` | 200, products with a variant in size 32 |
| S4 | size | EU shoe size in the range | V | `men-sneakers` + `size=42` | 200, products with a variant in size 42 |
| S5 | size | allowed size, no product has it | V | `women-tshirts` + `size=XXL` | 200, empty list |
| S6 | size | size from another size set | IB | `women-tshirts` + `size=32` / `men-sneakers` + `size=M` | 400 – size not available for the category |
| S7 | size | number outside the range of the size set | IB | `women-trousers` + `size=41` / `men-sneakers` + `size=34` | 400 – size not available for the category |
| S8 | size | letter value not in the list | IB | `women-tshirts` + `size=XXXL` / `size=xxxl` | 400 – size not available for the category |
| S9 | size | without category | IB | `q=tee` + `size=M` | 400 – category required for size |
| S10 | size | several values | IT | `women-tshirts` + `size=M,L` | 400 – only one size allowed |
| S11 | size | malformed value | IT | `women-trousers` + `size=32.5` / `size=%%%` / 300 characters | 400 – invalid size |
| S12 | size | empty value | IT | `size=` | 400 – empty size |
| ST1 | inStock | not set | V | – | 200, products regardless of stock |
| ST2 | inStock | `true` | V | `inStock=true` | 200, only products with a variant in stock |
| ST3 | inStock | `false` | V | `inStock=false` | 200, only sold-out products |
| ST4 | inStock | not a boolean | IT | `inStock=yes` / `inStock=1` | 400 – invalid inStock value |
| ST5 | inStock | empty value | IT | `inStock=` | 400 – empty inStock |
| P1 | price | no limit set | V | – | 200, no price filter |
| P2 | minPrice | only lower limit, in range | V | `minPrice=1000` | 200, products with price ≥ 1000 |
| P3 | maxPrice | only upper limit, in range | V | `maxPrice=1000` | 200, products with price ≤ 1000 |
| P4 | minPrice + maxPrice | both set, min < max | V | `minPrice=500&maxPrice=1500` | 200, products with 500 ≤ price ≤ 1500 |
| P5 | minPrice + maxPrice | both set, min = max | V | `minPrice=1190&maxPrice=1190` | 200, products priced exactly 1190 |
| P6 | minPrice / maxPrice | below 0 | IB | `minPrice=-1` / `maxPrice=-100` | 400 – price out of range |
| P7 | minPrice / maxPrice | above 50 000 | IB | `minPrice=50001` / `maxPrice=250000` | 400 – price out of range |
| P8 | minPrice + maxPrice | min > max | IB | `minPrice=2000&maxPrice=1000` | 400 – minPrice greater than maxPrice |
| P9 | minPrice / maxPrice | not a number | IT | `minPrice=abc` / `maxPrice=12abc` | 400 – type mismatch |
| P10 | minPrice / maxPrice | decimal number | IT | `maxPrice=99.5` | 400 – price must be a whole number |
| P11 | minPrice / maxPrice | number larger than the integer type | IT | `maxPrice=99999999999999999999` | 400 – price out of range (not 500) |
| P12 | minPrice / maxPrice | empty value | IT | `minPrice=` | 400 – empty price |
 
### Size + stock on the same variant (ST-R2)
Test products in `women-tshirts`: **Linen Tee** (M: stock 0, S: stock 6), **Graphic Tee** (M: stock 0, L: stock 0).
 
| ID | Equivalence class | Type | Request | Test product | Expected result |
|---|---|:---:|---|---|---|
| SV1 | requested size in stock | V | `size=S&inStock=true` | Linen Tee | 200, product returned |
| SV2 | requested size sold out, another size in stock | V | `size=M&inStock=true` | Linen Tee | 200, product **not** returned |
| SV3 | requested size sold out, `inStock=false` | V | `size=M&inStock=false` | Linen Tee | 200, product returned |
| SV4 | no size, some variants in stock | V | `inStock=true` / `inStock=false` | Linen Tee | returned / **not** returned |
| SV5 | no size, all variants sold out | V | `inStock=true` / `inStock=false` | Graphic Tee | **not** returned / returned |
 
### Boundary values
**ON** – point on the boundary · **OFF** – nearest point on the other side of the boundary ·
**IN** – nearest point inside the valid range.
 
| Parameter | Rule | Boundary | ON | OFF | IN | Expected result |
|---|---|---|---|---|---|---|
| `minPrice`, `maxPrice` | P-R1 | lower, 0 | 0 | −1 | 1 | ON, IN → 200 · OFF → 400 – price out of range |
| `minPrice`, `maxPrice` | P-R1 | upper, 50 000 | 50 000 | 50 001 | 49 999 | ON, IN → 200 · OFF → 400 – price out of range |
| `minPrice` vs `maxPrice` (`maxPrice=1000`) | P-R2 | min ≤ max | `minPrice=1000` | `minPrice=1001` | `minPrice=999` | ON, IN → 200 · OFF → 400 – minPrice greater than maxPrice |
| `size` (`women-trousers`) | S-R2 | lower, 24 | 24 | 23 | 25 | ON, IN → 200 · OFF → 400 – size not available for the category |
| `size` (`women-trousers`) | S-R2 | upper, 40 | 40 | 41 | 39 | ON, IN → 200 · OFF → 400 – size not available for the category |
| `size` (`men-sneakers`) | S-R2 | lower, 35 | 35 | 34 | 36 | ON, IN → 200 · OFF → 400 – size not available for the category |
| `size` (`men-sneakers`) | S-R2 | upper, 47 | 47 | 48 | 46 | ON, IN → 200 · OFF → 400 – size not available for the category |
 
### Filter boundaries
| Boundary | Rule | Test product | ON | OFF | IN |
|---|---|---|---|---|---|
| price ≥ minPrice | P-R3 | Linen Tee, price 1190 | `minPrice=1190` → returned | `minPrice=1191` → not returned | `minPrice=1189` → returned |
| price ≤ maxPrice | P-R3 | Linen Tee, price 1190 | `maxPrice=1190` → returned | `maxPrice=1189` → not returned | `maxPrice=1191` → returned |
| variant stock ≥ 1 | ST-R1 | Longsleeve Tee (XL: 1, M: 2), Linen Tee (M: 0) | `size=XL&inStock=true` → Longsleeve Tee returned | `size=M&inStock=true` → Linen Tee not returned | `size=M&inStock=true` → Longsleeve Tee returned |
 
### Values relevant to test (input for combinations)
Only valid classes are used for combinations; invalid classes are tested separately, one at a time.
Size sets are bound to categories as in the ACTS model: letter → `women-tshirts`, `men-jackets`, `women-skirts`;
waist → `women-trousers`; shoeEU → `men-sneakers`.
 
| API parameter | Abbreviation | Values relevant to test |
|---|---|---|
| `size` | `Size` | `-`, `letter` (`M`), `waist` (`32`), `shoeEU` (`42`) |
| `inStock` | `InStock` | `-`, `true`, `false` |
| `minPrice`, `maxPrice` | `Price` | `-`, `minOnly` (`minPrice=500`), `maxOnly` (`maxPrice=2000`), `range` (`500`–`2000`), `equal` (`1190`–`1190`) |
 
`-` = parameter not set.
 

## 3. Common filters, search and pagination

### Equivalence class types by input type
Categorization of parameters `q`, `brand`, `color`, `sort`, `page`, and `pageSize`.

| Parameter | Input type | Boundary values |
|---|---|---|
| `q` | interval [2, 50] chars | 1, 2, 3, 49, 50, 51 |
| `brand` | discrete values | not applicable |
| `color` | discrete palette + interval [1, 5] | count: 0, 1, 2, 4, 5, 6 |
| `sort` | discrete values | not applicable |
| `page` | interval $\ge 0$ | -1, 0, 1 |
| `pageSize` | interval [1, 50] | 0, 1, 2, 49, 50, 51 |

### Rules (specification) 
- **Q-R1** Search query sanitization: Leading and trailing whitespaces are trimmed. Queries consisting entirely of whitespace are invalid (length evaluates to 0). Special characters and diacritics must be processed safely without throwing server errors.
- **F-R1** The search query (`q`) must be between 2 and 50 characters long.
- **F-R2** Requested `brand` names must exist in the database.
- **F-R3** A maximum of 5 `color` values can be selected simultaneously.
- **F-R4** Selected `color` values must belong to the predefined palette and must not contain duplicates.
- **F-R5** The `sort` parameter must be one of the explicitly allowed sorting options.
- **F-R6** Pagination rules: `page` must be $\ge 0$, and `pageSize` must be strictly in the range [1, 50].

### Equivalence classes
Validity types: **V** – valid EC · **IB** – invalid EC from business view · **IT** – invalid EC from technical view.

| ID | Parameter | Equivalence class | Type | Representative values | Expected result |
|---|---|---|:---:|---|---|
| Q1 | `q` | valid length (2-50), alphanumeric | V | `q=basic` | 200, filtered products |
| Q2 | `q` | valid length, diacritics/special chars | V | `q=t-shirt!` | 200, filtered products |
| Q3 | `q` | length < 2 or > 50 | IB | `q=a` / `q=VeryLongSearchQuery...` (51 chars) | 400 – invalid query length |
| Q4 | `q` | whitespace only | IT | `q=%20%20` | 400 – invalid query format |
| B1 | `brand` | existing brand | V | `brand=Nordwear` | 200, filtered by brand |
| B2 | `brand` | several existing brands | V | `brand=Nordwear,Adidas` | 200, products from specified brands |
| B3 | `brand` | non-existent brand | IB | `brand=UnknownBrand` | 400 – brand not found |
| COL1 | `color` | 1 to 5 allowed colors | V | `color=black,red` | 200, filtered by variant colors |
| COL2 | `color` | > 5 colors | IB | `color=red,blue,green,black,white,yellow` | 400 – too many colors |
| COL3 | `color` | duplicate colors | IB | `color=red,red` | 400 – duplicate values |
| COL4 | `color` | unknown color | IT | `color=ultraviolet` | 400 – invalid color value |
| SRT1 | `sort` | allowed value | V | `sort=priceAsc` | 200, sorted products |
| SRT2 | `sort` | equal prices stability check | V | `sort=priceDesc` (db has equal prices) | 200, stable sorting order |
| SRT3 | `sort` | unknown value | IT | `sort=popularity` | 400 – unknown sort attribute |
| PAG1 | `page` | $\ge 0$ | V | `page=0` | 200, paginated results |
| PAG2 | `page` | < 0 | IB | `page=-1` | 400 – invalid page number |
| PAG3 | `page` | not a number | IT | `page=one` | 400 – type mismatch |
| PAG4 | `pageSize` | between 1 and 50 | V | `pageSize=20` | 200, correct page size |
| PAG5 | `pageSize` | 0 or > 50 | IB | `pageSize=0` / `pageSize=100` | 400 – size out of bounds |
| PAG6 | `pageSize` | not a number | IT | `pageSize=large` | 400 – type mismatch |

### Boundary values
**ON** – point on the boundary · **OFF** – nearest point on the other side of the boundary · **IN** – nearest point inside the valid range.

| Parameter | Rule | Boundary | ON | OFF | IN | Expected result |
|---|---|---|---|---|---|---|
| `q` (length) | F-R1 | lower, 2 | 2 | 1 | 3 | ON, IN → 200 · OFF → 400 – invalid query length |
| `q` (length) | F-R1 | upper, 50 | 50 | 51 | 49 | ON, IN → 200 · OFF → 400 – invalid query length |
| `color` (count) | F-R3 | upper, 5 | 5 | 6 | 4 | ON, IN → 200 · OFF → 400 – too many colors |
| `page` | F-R6 | lower, 0 | 0 | -1 | 1 | ON, IN → 200 · OFF → 400 – invalid page number |
| `pageSize` | F-R6 | lower, 1 | 1 | 0 | 2 | ON, IN → 200 · OFF → 400 – size out of bounds |
| `pageSize` | F-R6 | upper, 50 | 50 | 51 | 49 | ON, IN → 200 · OFF → 400 – size out of bounds |

### Values relevant to test (input for combinations)
Only valid classes are used for combinations; invalid classes are tested separately, one at a time.

| API parameter | Abbreviation | Values relevant to test |
|---|---|---|
| `q` | `Q` | `-`, `minLength` (`ab`), `regular` (`basic`), `maxLength` (50 chars) |
| `brand` | `Brand` | `-`, `one` (`Nordwear`), `several` (`Nordwear,Adidas`) |
| `color` | `Color` | `-`, `one` (`black`), `several` (`black,red`) |
| `sort` | `Sort` | `-`, `priceAsc`, `priceDesc`, `newest`, `popular` |
| `pageSize` | `PageSize` | `-`, `min` (`1`), `regular` (`20`), `max` (`50`) |

`-` = parameter not set.