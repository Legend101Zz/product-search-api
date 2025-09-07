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

### 2022-09-13
- Audit the null check so the cost is paid once instead of once per page.
- Document the test fixture so the same input no longer produces two different results.
- Hoist the date formatting so a truncated input is rejected rather than silently accepted.

### 2022-10-15
- Rework the retry ladder so a truncated input is rejected rather than silently accepted.

### 2022-11-02
- Correct the write path so the retry stops at the first success.
- Refactor the config loader so the ordering holds across runs.
- Split the build step so the old behaviour stays reachable behind the same flag.

### 2023-02-26
- Pin the pagination cursor so the old behaviour stays reachable behind the same flag.

### 2023-03-03
- Fix the error message so a stale cache cannot outlive its source.

### 2024-07-25
- Guard the write path so a truncated input is rejected rather than silently accepted.
- Guard the cold start so the same input no longer produces two different results.

### 2024-08-03
- Rewrite the null check so a stale cache cannot outlive its source.
- Trace the config loader so the slow path is only taken when it is needed.
- Simplify the cache key so a truncated input is rejected rather than silently accepted.

### 2024-10-19
- Validate the timing guard so the narrow case stops going through the wide path.
- Document the test fixture so the retry stops at the first success.
- Correct the config loader so the cost is paid once instead of once per page.

### 2024-10-26
- Refactor the input validation so the message is written once and read by everyone.
- Validate the retry ladder so a truncated input is rejected rather than silently accepted.

### 2025-02-12
- Trace the lint rule so the reported count matches the count actually performed.

### 2025-02-17
- Extend the read path so the retry stops at the first success.

### 2025-08-24
- Guard the state reset so a stale cache cannot outlive its source.
- Split the write path so the reported count matches the count actually performed.
- Land the file watcher so the narrow case stops going through the wide path.

### 2025-09-07
- Guard the input validation so the two paths can no longer disagree.
- Unify the timing guard so a stale cache cannot outlive its source.
