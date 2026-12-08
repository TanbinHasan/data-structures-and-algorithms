# Algorithm and Data Structure Implementations

Standalone C++ implementations; one algorithm per file.

## Structure
- Path: `<category>/<subcategory>/<file>.cpp`
- A folder holds either subfolders or files, never both

## Categories
- `algorithm-paradigms/`: backtracking, brute force, greedy, recursion, heuristic search
- `data-structures/`: general-purpose structures
- `dynamic-programming/`: any DP solution
- `fundamentals/`: core techniques (binary search, bit manipulation, sorting)
- `graphs/`: graph and tree algorithms
- `math/`: number theory, combinatorics, modular arithmetic
- `range-queries/`: prefix sum, sparse table, segment tree
- `strings/`: string algorithms
- `problems/`: solved problem sets, one folder per source

## Placement
- Solved with DP → `dynamic-programming/`
- Answers range queries → `range-queries/`
- Contest or course problem → `problems/<source>/`

## Naming
- Lowercase kebab-case, full words
- Subcategory: standard topic name, singular
- File: `<what>-<how>.cpp`, unique across the repo
  - `what`: standard algorithm or problem name
  - `how`: method, only when several exist (`-bfs`, `-memoization`, `-nlogn`)
- Problem file: `<id>-<title>.cpp`
- Abbreviations: only widely known ones (`bfs`, `dfs`, `gcd`, `lis`, `kmp`)

## Adding an algorithm
1. Pick the category
2. Reuse or create the subcategory
3. Name the file `<what>-<how>.cpp`
4. Never duplicate; improve the existing file
