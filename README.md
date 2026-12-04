# collections-iyi

Data structures for [iyi](https://iyi.dev), ported from the Crystal shard [collections](https://github.com/lillevang/collections).
Plain iyi: nothing here needs `--crystal`.

| Import path under the package | What it has                                             |
| ------------------------------ | ------------------------------------------------------- |
| `counter`                      | `Counter(T)`: a tally with `most_common`, `+` and `-`   |
| `disjoint_set`                 | `DisjointSet(T)`: union-find                            |
| `heap/heap`                    | `Heap(T)`: the base class, and the `EmptyHeap` error    |
| `heap/binary_heap`             | `BinaryHeapMin(T)`, `BinaryHeapMax(T)`                  |
| `heap/priority_queue`          | `PriorityQueue(T, P)`: lowest priority first            |
| `graph/graph`                  | `Graph(T)`: undirected, with cliques                    |
| `graph/weighted_graph`         | `WeightedGraph(T, W)`: Dijkstra and shortest paths      |
| `graph/node`                   | `Node(T)`: what `Graph` is made of                      |
| `grid/grid`                    | `Grid(T)`, `Point`: sparse grid, BFS paths, flood fill  |
| `grid/dense_grid`              | `DenseGrid(T)`: flat grid, rectangle updates            |

A file's place under the root is its import path, so the folders above are part of the public names. Tests are in `spec/`, and `examples/` is a small project that uses the package from outside.

## Use

```
iyi get github.com/lillevang/collections-iyi
```

```crystal
import github.com/lillevang/collections-iyi/heap/priority_queue::{PriorityQueue}
import github.com/lillevang/collections-iyi/grid/grid::{Grid}

queue = PriorityQueue(String, Int32).new
queue.push("later", 5).push("first", 1)
while value = queue.pop?
  puts value
end

grid = Grid.from_string("..#\n...")
if found = grid.shortest_path({0, 0}, {1, 2})
  steps, path = found
  puts steps
end
```

To build against a checkout instead of a release, add to the program's
`iyi.mod`:

```
require github.com/lillevang/collections-iyi v0.1.0
replace github.com/lillevang/collections-iyi => ../collections-iyi
```

## What differs from the Crystal shard

iyi has no exceptions and no `!` in names, which changes a few things:

- **Heaps:** `extract_root` is `peek` and `extract_root!` is `pop`. Both answer `T | EmptyHeap`; use `.or(default)`, `.or_panic` or `!`. `sort` is `sorted`. `add` takes one element and `add_all` an array.
- **PriorityQueue:** `pop`, `peek`, `pop_entry` and `peek_entry` answer `EmptyQueue` on an empty queue instead of raising. The `?` variants answer nil as before. The priority type needs `<`.
- **Grids:** a coordinate outside the grid panics. `Point` is its own type in `grid/grid` rather than `Grid::Point`. `shortest_path` takes two `Point`s or two `{row, col}` tuples. `render` returns what `print_grid` prints.
- **Counter:** built from an `Array(T)`; counts are `Int64`, so write `counter.increment(key, 5_i64)`. It is not `Enumerable`; use `keys`, `values`, `to_h`, `each` and `most_common`.

## Tests

```
iyi test       # every spec/*_test.iyi
iyi test -v    # with test names
```

Each test file starts with a `module spec/<name>` line. That is what lets it import the package's modules from the root (`import grid/grid::{Grid}`) while living in a folder; without it imports resolve from `spec/` itself.
The file names end in `_test.iyi` because that is what `iyi test` looks for.

Run them from the package root: two of the test files start other programs by relative path.

- `spec/expect.iyi` holds the one assertion they use: `expect a == b` panics with the expression and its line when it is false.
- `panics_test.iyi` covers what the library answers with a panic. A panic ends the program it happens in, so the test builds `spec/panics.iyi` once and runs it per case, checking the exit code and the message.
- `examples_test.iyi` runs `examples/tour.iyi`, a separate project that requires this package, so a module that stops being importable from outside fails the suite.

## License

MIT. See [LICENSE](LICENSE).
