# Modern C++ Exercises: Practicing C++11, C++14 and C++17

Related: [Modern C++ Overview](cpp-modern-11-14-17-overview.md)

The exercises go roughly from easy to hard, grouped by feature. Compile with
`-std=c++17 -Wall -Wextra`, and add `-fsanitize=address,undefined` to catch memory bugs.
Starter files are in the local `~/Projects/modern-cpp-practice` project.

## 1. Less verbose code (`auto`, range-for, brace init, lambdas)

**1.1 Rewrite old code.** Modernize this C++03-style code:

```cpp
std::map<std::string, std::vector<int> > scores;
for (std::map<std::string, std::vector<int> >::const_iterator it = scores.begin();
     it != scores.end(); ++it) {
    int sum = 0;
    for (size_t i = 0; i < it->second.size(); ++i) sum += it->second[i];
    std::cout << it->first << ": " << sum << "\n";
}
```

Use range-for, `auto`, structured bindings and `std::accumulate`. Brace-initialize the map.

**1.2 Sorting with lambdas.** Given `std::vector<std::pair<std::string, int>>` (name, age):

- Sort by age, descending.
- Sort by name length, then alphabetically.
- Count people over 30 with `std::count_if`.
- Write a lambda that captures `threshold` by value, and one that increments a counter
  captured by reference.

**1.3 LeetCode:** Two Sum (#1), Group Anagrams (#49), Top K Frequent Elements (#347).
Use a `std::priority_queue` with a lambda comparator:

```cpp
auto cmp = [](const auto& a, const auto& b) { return a.second > b.second; };
std::priority_queue<std::pair<int,int>, std::vector<std::pair<int,int>>, decltype(cmp)> pq(cmp);
```

## 2. Smart pointers and ownership

**2.1 Linked list with `unique_ptr`.** Each node owns the next through `std::unique_ptr<Node>`.
Implement `push_front`, `pop_front`, `reverse` and a print function.
Bonus: build a list with 1 million nodes and destroy it. The recursive destructor can overflow
the stack. Fix it with an iterative destructor.

**2.2 Tree with a parent pointer.** Parents own children (`shared_ptr`) and children point
back to their parent. First use `shared_ptr` for the parent and print `use_count()`: nothing gets
freed (a cycle). Fix it with `std::weak_ptr` and `lock()`.

**2.3 Convert raw pointers.** Rewrite a tree problem such as LeetCode #105 locally with
`std::unique_ptr<TreeNode>` instead of `new TreeNode(...)`.

## 3. Move semantics and the special member functions

**3.1 `Buffer` class** managing `new int[n]`:

- Implement the Rule of Five, with a `std::cout` line in each special member.
- Test: `Buffer b2 = b1;`, `Buffer b3 = std::move(b1);`, returning a `Buffer` from a function,
  `vec.push_back(Buffer(10))` compared with `vec.emplace_back(10)`.
- Remove `noexcept` from the move constructor: `std::vector` then copies instead of moving
  when it grows.

**3.2 Rule of Zero.** Replace the raw array with `std::vector<int>` or `std::unique_ptr<int[]>`
and delete all five special members. It still behaves correctly.

**3.3 Non-copyable type.** A `FileHandle` wrapping `FILE*`: move-only (copy operations
`= delete`), closes the file in its destructor (RAII).

## 4. C++17 vocabulary types

**4.1 `std::optional`.** `std::optional<int> parseInt(std::string_view s)` returns
`std::nullopt` for invalid input. Call it with `if (auto v = parseInt(s); v) { ... }`.

**4.2 `std::variant` and `std::visit`.** Evaluate Reverse Polish Notation (LeetCode #150)
with `using Token = std::variant<int, char>;` and the "overloaded" idiom:

```cpp
template<class... Ts> struct overloaded : Ts... { using Ts::operator()...; };
template<class... Ts> overloaded(Ts...) -> overloaded<Ts...>;  // deduction guide
```

**4.3 `std::string_view`.** `split(std::string_view s, char delim)` returning
`std::vector<std::string_view>` with no allocation of new strings. Then return views into a
temporary `std::string` and run with AddressSanitizer: a dangling view.

## 5. Compile-time programming

**5.1 `constexpr`.** Fibonacci and factorial with loops (C++14), checked with
`static_assert(factorial(5) == 120);`.

**5.2 Variadic templates and folds.** `sum(args...)` with `(args + ...)`, `printAll(args...)`
with a comma fold, `allTrue(args...)` with `(... && args)`.

**5.3 `if constexpr`.** One `toString(T value)` template for arithmetic types
(`std::to_string`), `std::string` (unchanged) and anything else (static_assert failure).

## 6. Concurrency

**6.1 Data race, then fix.** 4 `std::thread`s each increment a shared `int` 1,000,000 times.
Fix it with `std::mutex` + `std::lock_guard`, `std::atomic<int>`, and per-thread local sums.
Time all three with `<chrono>`.

**6.2 `std::async`.** Split a vector sum across 4 tasks and collect with `future::get()`.

**6.3 LeetCode:** Print in Order (#1114), Print FooBar Alternately (#1115), Building H2O
(#1117). Practice `std::mutex`, `std::condition_variable`, `std::unique_lock`.

## 7. Final project: generic LRU cache

LeetCode #146, but templated:

```cpp
template <typename K, typename V>
class LRUCache {
public:
    explicit LRUCache(std::size_t capacity);
    std::optional<V> get(const K& key);
    void put(K key, V value);  // take by value, then std::move inside
};
```

Uses `std::list`, `std::unordered_map`, `std::optional`, move semantics, `emplace`,
structured bindings and `[[nodiscard]]`.

## 8. Tools

| Tool | Use |
|---|---|
| [Compiler Explorer](https://godbolt.org) | See generated assembly: check moves, `constexpr` evaluation |
| [C++ Insights](https://cppinsights.io) | See what lambdas, range-for and structured bindings become |
| clang-tidy `modernize-*` checks | Get C++11/14/17 rewrite suggestions for old code |
