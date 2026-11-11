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
## 2. Common filters, search and pagination

### Equivalence class types by input type & Boundary values
Categorization of parameters `q`, `brand`, `color`, `sort`, `page`, and `pageSize`[cite: 119].

| Parameter | Input type | Boundary values |
|---|---|---|
| `q` | interval [2, 50] chars | 1, 2, 3, 49, 50, 51 |
| `brand` | discrete values | not applicable |
| `color` | discrete palette + interval [1, 5] | count: 0, 1, 2, 4, 5, 6 |
| `sort` | discrete values | not applicable |
| `page` | interval $\ge 0$ | -1, 0, 1 |
| `pageSize` | interval [1, 50] | 0, 1, 2, 49, 50, 51 |

### Rules (specification) for Common Filters
- **F-R1** The search query (`q`) must be between 2 and 50 characters long.
- **F-R1a** Search query sanitization: Leading and trailing whitespaces are trimmed. Queries consisting entirely of whitespace are invalid (length evaluates to 0). Special characters and diacritics must be processed safely without throwing server errors.
- **F-R2** Requested `brand` names must exist in the database.
- **F-R3** A maximum of 5 `color` values can be selected simultaneously.
- **F-R4** Selected `color` values must belong to the predefined palette and must not contain duplicates.
- **F-R5** The `sort` parameter must be one of the explicitly allowed sorting options.
- **F-R6** Pagination rules: `page` must be $\ge 0$, and `size` must be strictly in the range [1, 50].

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
| B3 | `brand` | non-existent brand | IB | `brand=UnknownBrand` | 400 / 404 – brand not found |
| COL1 | `color` | 1 to 5 allowed colors | V | `color=black,red` | 200, filtered by variant colors |
| COL2 | `color` | > 5 colors | IB | `color=red,blue,green,black,white,yellow` | 400 – too many colors |
| COL3 | `color` | duplicate colors | IB | `color=red,red` | 400 – duplicate values |
| COL4 | `color` | unknown color | IT | `color=ultraviolet` | 400 – invalid color value |
| SRT1 | `sort` | allowed value | V | `sort=price_asc` | 200, sorted products |
| SRT2 | `sort` | equal prices stability check | V | `sort=price_desc` (db has equal prices) | 200, stable sorting order |
| SRT3 | `sort` | unknown value | IT | `sort=popularity` | 400 – unknown sort attribute |
| PAG1 | `page` | $\ge 0$ | V | `page=0` | 200, paginated results |
| PAG2 | `page` | < 0 | IB | `page=-1` | 400 – invalid page number |
| PAG3 | `page` | not a number | IT | `page=one` | 400 – type mismatch |
| PAG4 | `pageSize` | between 1 and 50 | V | `pageSize=20` | 200, correct page size |
| PAG5 | `pageSize` | 0 or > 50 | IB | `pageSize=0` / `pageSize=100` | 400 – size out of bounds |
| PAG6 | `pageSize` | not a number | IT | `pageSize=large` | 400 – type mismatch |

### Values relevant to test (input for combinations)
Only valid classes are used for combinations; invalid classes are tested separately, one at a time.

| API parameter | Abbreviation | Values relevant to test |
|---|---|---|
| `q` | `Search` | `-`, `basic`, `t-shirt!` |
| `brand` | `Brand` | `-`, `Nordwear`, `Nordwear,Adidas` |
| `color` | `Color` | `-`, `black`, `black,red` |
| `sort` | `Sort` | `-`, `price_asc` |
| `page` | `Page` | `0`, `1` |
| `pageSize` | `PageSize` | `20`, `50` |

`-` = parameter not set.