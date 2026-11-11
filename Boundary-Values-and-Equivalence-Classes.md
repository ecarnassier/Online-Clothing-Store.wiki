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