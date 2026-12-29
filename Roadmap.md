# FastSTL roadmap

Build a C++20 library in `fast::`, one component at a time. Each stage ends with a practice problem or experiment.

**Bold tasks are the highest priorities for LeetCode or low-latency C++ interviews.** Follow them first. Use `std::` for any helper you haven't built yet. You can start concurrency after Core Stage 3 and work on the stretch goals as soon as you know their prerequisites.

**When to check a box** — Implement the listed behavior, test it against the standard equivalent when one exists, and explain its time, space, and lifetime guarantees. Document any shortcuts. A focused subset is enough for the first pass.

**Project setup** — Use CMake to build one C++20 test executable. Add GoogleTest and CTest as you go. Run sanitizers separately from optimized benchmarks. Use Google Benchmark and Linux `perf` when a stage asks you to measure something.

## Core goals · C++20 standard library

### 1. Arrays, strings, and views

- [ ] **`array<T, N>` — Implement indexing, const access, bounds checking, and iteration.**
- [ ] `pair` — Store two values of different types and compare them.
- [ ] **`string_view` — Slice and search text without copying it. Identify when a view dangles.**
- [ ] `span` — Pass a contiguous sequence with its length and implement `subspan`.
- [ ] `find`, `count`, `equal`, `min`, and `max` — Write your first iterator-based algorithms.

**Practice** — Check whether a string is a palindrome using two indices and no extra buffer.

### 2. Ownership and dynamic storage

- [ ] **`unique_ptr` and `make_unique` — Support moves, `get`, `release`, and `reset`. Prevent copying.**
- [ ] **`vector` — Start with integers. Add `push_back`, `pop_back`, `reserve`, and geometric growth.**
- [ ] **`vector<T>` — Separate capacity from live objects. Add destruction, copying, moving, and `emplace_back`.**
- [ ] **`string` — Own a null-terminated buffer. Implement append, comparison, copy, and move.**
- [ ] `copy`, `move` for ranges, `fill`, and `reverse` — Operate on iterator pairs.

**Practice** — Merge two sorted arrays into one preallocated vector. Explain when a pointer into the vector becomes invalid.

### 3. Searching, partitioning, and selection

- [ ] **`lower_bound`, `upper_bound`, and `binary_search` — Handle duplicates, empty inputs, and missing keys.**
- [ ] **`partition` — Divide a range in place using a predicate.**
- [ ] `remove_if` and `unique` — Return the new logical end without resizing the container.
- [ ] **`nth_element` — Use quickselect to find a rank without fully sorting the range.**
- [ ] `accumulate` and `partial_sum` — Build running totals and prefix sums.

**Practice** — Find the first and last positions of a target, then find the kth largest element without sorting everything.

### 4. Linked structures, stacks, and queues

- [ ] **`forward_list` — Insert, erase, and reverse nodes in a singly linked list.**
- [ ] **`list` — Maintain previous and next links. Move one node with `splice` without reallocating it.**
- [ ] **`stack` — Adapt a vector and implement `push`, `top`, and `pop`.**
- [ ] **`queue` — Adapt a list or `std::deque` and preserve first-in, first-out order.**
- [ ] `deque` — Start with operations at both ends. Add indexed access and segmented storage later.

**Practice** — Validate balanced parentheses with a stack. Use a deque of indices to find each sliding window maximum.

### 5. Hash tables

- [ ] **`hash` and `equal_to` — Support integer keys first. Explain why equal keys must hash identically.**
- [ ] **`unordered_map` — Use separate chaining. Implement insert, find, erase, and `operator[]`.**
- [ ] **`unordered_map` growth — Add load-factor control, `reserve`, and rehashing. Test collisions and reference stability.**
- [ ] **`unordered_set` — Reuse the table for membership and duplicate detection.**
- [ ] `unordered_multimap` and `unordered_multiset` — Support equivalent keys.

**Practice** — Solve Two Sum, then find the longest substring without repeated characters. Explain why hash table lookup is only constant time on average.

### 6. Heaps, priority queues, and sorting

- [ ] **`push_heap` and `pop_heap` — Restore heap order after adding or removing the top element.**
- [ ] **`make_heap` — Build a heap from the bottom up in linear time.**
- [ ] **`priority_queue` — Support min-heaps and max-heaps through a comparator.**
- [ ] `sort_heap` and `partial_sort` — Reuse the heap operations.
- [ ] **`sort` — Implement an in-place comparison sort with worst-case O(n log n) time, such as heapsort.**

**Practice** — Track the median of a stream with two heaps. Compare a heap with `nth_element` for a one-time top-k query.

### 7. Ordered containers

- [ ] **`map` — Start with a binary search tree. Implement find, insert, erase, and in-order traversal.**
- [ ] **`map` balancing — Add AVL or red-black rotations and verify logarithmic height.**
- [ ] **`set` — Reuse the balanced tree for unique keys and implement member `lower_bound`.**
- [ ] `multiset` and `multimap` — Support repeated keys and erase a single occurrence.

**Practice** — Maintain live bid and ask prices. Find the best price, cancel an order, and remove an empty price level. Compare sparse and dense price ranges.

### 8. Modern C++ internals

- [ ] `integral_constant`, `is_same`, `remove_reference`, `conditional`, and `enable_if` — Practice type traits.
- [ ] **`move`, `forward`, and `swap` — Explain value categories and reference collapsing.**
- [ ] `iterator_traits`, `reverse_iterator`, `distance`, and `advance` — Support different iterator categories.
- [ ] **`optional` — Construct and destroy a value only when present.**
- [ ] **`shared_ptr` and `weak_ptr` — Share a control block. Separate object destruction from control-block destruction.**
- [ ] `make_shared` — Explore a single allocation for the control block and object.
- [ ] **`function` — Store different callable types behind one signature. Explain the cost of an indirect call.**
- [ ] `tuple`, `apply`, `variant`, and `visit` — Practice variadic templates and dispatch.

**Practice** — Explain why `std::move` alone transfers no resources. Show how a weak reference breaks an ownership cycle.

### 9. Allocators and exception safety

- [ ] `allocator` and `allocator_traits` — Implement a small subset for allocation, construction, destruction, and release.
- [ ] `construct_at`, `destroy_at`, `uninitialized_copy`, and `uninitialized_move` — Clean up partially constructed ranges.
- [ ] **Allocator-aware `vector` — Test growth with a move-only type and a type whose copy can throw.**
- [ ] `pmr::monotonic_buffer_resource` — Allocate from a buffer and release storage in bulk.
- [ ] `pmr::unsynchronized_pool_resource` — Reuse blocks for repeated small allocations.

**Practice** — Count allocations with and without `reserve`. Predict what happens if construction fails halfway through growth, then test the prediction.

## Concurrency goals · C++20 standard library

Use `std::thread`, `std::mutex`, `std::condition_variable`, and `std::atomic` as building blocks. Use ThreadSanitizer and stress tests to look for bugs. Explain which operation makes a write visible to another thread.

### 1. Lock ownership

- [ ] **`lock_guard` — Lock on construction and unlock on scope exit, including early returns.**
- [ ] **`unique_lock` — Add deferred locking, explicit unlock, and movable ownership.**
- [ ] `shared_lock` — Wrap an existing reader-writer mutex.
- [ ] **`scoped_lock` — Acquire multiple mutexes with `std::lock` and release them on scope exit.**

**Practice** — Transfer values between two accounts in opposite directions from two threads. Explain how you avoid deadlock.

### 2. Coordination and the memory model

- [ ] **`once_flag` and `call_once` — Publish a successful initialization and retry after an exception.**
- [ ] **`counting_semaphore` — Implement acquire, release, and try-acquire with a mutex and a condition variable.**
- [ ] `binary_semaphore` — Reuse the semaphore with a maximum-count requirement of one.
- [ ] **`latch` — Build a one-shot countdown. Try a second version using C++20 atomic wait and notification.**
- [ ] `barrier` — Reuse the synchronization point across phases. Track which phase each thread is waiting for.
- [ ] `shared_mutex` — Allow parallel readers and one exclusive writer. Discuss starvation.

**Practice** — Have workers fill separate result slots before a reader proceeds. Explain how a latch makes the results visible and why a relaxed counter alone is insufficient.

### 3. Results and cancellation

- [ ] **`promise` and `future` — Share one result or exception between a producer and a waiting consumer.**
- [ ] `shared_future` — Allow multiple readers to wait for the same result.
- [ ] `packaged_task` — Wrap a callable and deliver its result through a future.
- [ ] `stop_source` and `stop_token` — Share a cooperative stop request.
- [ ] **`jthread` — Wrap a thread, request a stop, and join during destruction.**

**Practice** — Shut down an idle worker waiting for input. Explain how the worker wakes up and why the owner can safely join it.

## Stretch goals

Pick one track at a time. The first two tracks are custom extensions. The third follows C++23 library features.

### A. Data structures and low-latency primitives

#### After arrays, vectors, and queues

- [ ] **`circular_buffer` — Implement a fixed-capacity ring. Test wraparound and full versus empty states.**
- [ ] `static_vector` — Store a bounded number of live objects without allocating.
- [ ] `small_vector` — Start with inline storage and grow onto the heap.
- [ ] **`monotonic_queue` — Maintain the minimum or maximum of a sliding window in amortized constant time.**
- [ ] **`disjoint_set` — Implement union by size and path compression for connectivity queries.**
- [ ] **`graph` — Build an adjacency list. Implement breadth-first search, depth-first search, and topological sorting.**
- [ ] **`trie` — Support prefix lookup, word search, and deletion.**
- [ ] `fenwick_tree` — Support point updates and prefix sums.
- [ ] `segment_tree` — Support range queries and updates.

#### After hash tables, heaps, and trees

- [ ] **`lru_cache` — Combine a hash map and a doubly linked list. Evict the least recently used item in constant time on average.**
- [ ] **`flat_hash_map` — Start with linear probing. Measure successful and failed lookups at different load factors.**
- [ ] `robin_hood_map` — Track probe distances and implement backward-shift deletion.
- [ ] **`indexed_heap` — Update priorities and remove elements by ID.**
- [ ] **Weighted `graph` — Implement Dijkstra’s shortest-path algorithm for nonnegative weights with a priority queue.**
- [ ] `order_statistic_tree` — Track subtree sizes for rank and percentile queries.
- [ ] **`object_pool` and `intrusive_list` — Reuse storage and unlink orders without allocating new list nodes.**
- [ ] **`limit_order_book` — Combine an order-ID index, price levels, and FIFO queues. Handle adds, cancellations, and partial fills.**

**Interview experiment** — Replay the same orders through two implementations. Check identical book states before comparing latency. Explain any lost pointer stability, capacity limits, or memory costs.

### B. Concurrency and low-latency primitives

#### After lock ownership and coordination

- [ ] **`atomic_counter` — Compare mutex-protected and atomic increments. Explain when relaxed ordering suffices.**
- [ ] **`spinlock` — Use `atomic_flag` with acquire and release. Compare spinning with blocking under contention.**
- [ ] `ticket_lock` — Explore fairness and the cost of a shared counter.
- [ ] **`bounded_blocking_queue` — Handle full and empty states, spurious wakeups, and clean shutdown.**
- [ ] `thread_pool` — Reuse the blocking queue and futures. Define what happens to queued tasks at shutdown.

#### After the circular buffer and memory ordering

- [ ] **`spsc_queue` — Build a bounded ring for one producer and one consumer. Explain both slot publication and safe reuse.**
- [ ] **Cache-aware `spsc_queue` — Separate frequently written indices. Measure the effect of false sharing.**
- [ ] `mpsc_queue` — Coordinate multiple producers and one consumer. Distinguish reserving a slot from publishing it.
- [ ] `mpmc_queue` — Coordinate multiple producers and consumers. Test wraparound, contention, and progress guarantees.
- [ ] `lock_free_stack` — Address repeated pointer values and safe memory reclamation before claiming correctness.

**Interview experiment** — Compare a blocking queue with the single-producer, single-consumer ring under light load and bursts. Track CPU use, dropped messages, and per-message latency. Explain why average throughput can hide slow handoffs.

### C. C++23 standard library additions

Keep these targets separate so the rest of FastSTL still builds as C++20.

- [ ] `to_underlying` and `byteswap` — Practice enum conversion and byte order in a binary message.
- [ ] **`expected` and `unexpected` — Return a decoded value or a specific parsing error.**
- [ ] `optional::and_then`, `transform`, and `or_else` — Chain operations on optional values.
- [ ] **`flat_map` and `flat_set` — Store sorted keys contiguously and compare lookup and insertion with a tree.**
- [ ] `move_only_function` — Store a callable that captures a unique resource.
- [ ] `allocator_traits::allocate_at_least` — Use the actual capacity returned by an allocator.
- [ ] `vector::append_range` and `insert_range` — Handle sized and single-pass input ranges.
- [ ] `mdspan` — Index multidimensional storage through a non-owning view.

**Interview experiment** — Compare `map`, `flat_map`, and your custom `flat_hash_map` on the same workload. Explain which support sorted iteration, range queries, and stable references after growth.
