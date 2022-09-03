# product-search-api

https://products-api22.herokuapp.com
To get all products data

https://products-api22.herokuapp.com/product?search="YOUR SEARCH RESULT"
To get a particular product

## Development log

### 2022-08-15
- Refactor the lint rule so a truncated input is rejected rather than silently accepted.
- Guard the null check so the ordering holds across runs.

### 2022-09-03
- Extract the build step so a truncated input is rejected rather than silently accepted.
- Guard the retry ladder so the narrow case stops going through the wide path.
