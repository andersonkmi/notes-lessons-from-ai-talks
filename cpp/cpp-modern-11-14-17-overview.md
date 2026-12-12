# Modern C++ Overview: What C++11, C++14 and C++17 Added

Related: [Modern C++ Exercises](cpp-modern-exercises.md)

C++11 was the big change to the language. C++14 and C++17 mostly filled gaps and made it easier
to use. Items marked ⭐ are the ones you'll see all the time in modern code.

## 1. C++11: the big change

### Memory and ownership

- ⭐ **Smart pointers**: `std::unique_ptr` (single owner), `std::shared_ptr` (reference-counted),
  `std::weak_ptr` (breaks reference cycles). Raw `new`/`delete` should be rare.
- ⭐ **Move semantics and rvalue references (`T&&`)**: resources such as buffers are moved from
  one object to another instead of copied. `std::move` asks for a move. Containers can hold
  move-only types, and returning large objects by value is cheap.
- **`nullptr`**: a null pointer with its own type, replacing `NULL` and `0`.

### Less verbose code

- ⭐ **`auto`**: the compiler works out the type. `auto it = m.begin();`
- ⭐ **Range-based for**: `for (const auto& x : vec) { ... }`
- ⭐ **Brace (uniform) initialization**: `std::vector<int> v{1, 2, 3};`, `Point p{1, 2};`
- **`decltype(expr)`**: the type of an expression.
- **Type aliases with `using`**: `using Map = std::unordered_map<std::string, int>;`
  Clearer than `typedef` and works with templates.

### Functions and lambdas

- ⭐ **Lambdas**: `[capture](params) { body }`
  ```cpp
  std::sort(v.begin(), v.end(), [](int a, int b) { return a > b; });
  ```
- **`std::function`**: a wrapper that can hold any callable.

### Classes

- **`= default` / `= delete`**: choose explicitly which special members exist.
- **`override` / `final`**: the compiler checks that you really override a virtual function.
- **Delegating constructors** and **default member initializers** (`int count = 0;` in the class).

### Compile-time features

- **`constexpr`**: functions and values computed at compile time.
- **`static_assert`**: assertions checked at compile time.
- **Variadic templates**: `template <typename... Args>`.

### Library additions

- ⭐ **`std::unordered_map` / `std::unordered_set`**: standard hash tables.
- **`std::array`**, **`std::tuple`**, `std::tie`.
- **Concurrency**: `std::thread`, `std::mutex`, `std::lock_guard`, `std::atomic`,
  `std::future`/`std::async`, plus a defined memory model.
- **`<chrono>`** for time and **`<random>`** for random numbers (replaces `rand()`).
- **`emplace_back`**: builds an element directly inside the container.
- **Scoped enums**: `enum class Color { Red, Green };`

## 2. C++14: small improvements

- ⭐ **`std::make_unique`**: the factory C++11 forgot.
- **Generic lambdas**: `[](auto a, auto b) { return a < b; }`
- **Return type deduction**: `auto f() { return 42; }`
- **Relaxed `constexpr`**: loops and local variables are allowed.
- **Lambda init-capture**: `[p = std::move(ptr)] { ... }`
- **Binary literals and digit separators**: `0b1010`, `1'000'000`.
- **`std::exchange`**, `[[deprecated]]`.

## 3. C++17: easier to use

- ⭐ **Structured bindings**:
  ```cpp
  for (const auto& [key, value] : myMap) { ... }
  auto [it, inserted] = set.insert(x);
  ```
- ⭐ **`std::optional<T>`**: a value or nothing, instead of sentinel values like `-1`.
- **`std::variant`** (type-safe union) and **`std::any`**.
- ⭐ **`std::string_view`**: a read-only view of a string that doesn't copy it.
- **`if` / `switch` with an initializer**: `if (auto it = m.find(k); it != m.end()) { ... }`
- **`if constexpr`**: picks a branch at compile time inside templates.
- **Class template argument deduction (CTAD)**: `std::pair p{1, 2.0};`
- **Fold expressions**: `(args + ...)`.
- **`std::filesystem`** and **parallel algorithms** (`std::execution::par`).
- **Inline variables**, nested namespaces (`namespace a::b::c {}`), and the attributes
  `[[nodiscard]]`, `[[maybe_unused]]` and `[[fallthrough]]`.
- **Guaranteed copy elision**: returning a temporary (prvalue) is guaranteed not to copy.

## 4. Mindset changes from 2010-era C++

| Old habit | Modern practice |
|---|---|
| `new` / `delete` by hand | RAII and smart pointers (`std::make_unique`) |
| Out-parameters to avoid copies | Return by value (move semantics, copy elision) |
| Hand-written copy constructor and destructor | Rule of Zero: let members manage resources |
| Functor classes, hand-written loops | Lambdas and STL algorithms |
| `NULL`, `typedef`, plain `enum` | `nullptr`, `using`, `enum class` |

## 5. What came next

- **C++20**: Concepts, Ranges, Coroutines, Modules, `std::span`, `std::format`, `<=>`.
- **C++23**: `std::expected`, `std::print`, and more.

## 6. Going deeper

- Scott Meyers, *Effective Modern C++* (O'Reilly, 2014): 42 items on C++11/14.
- Bjarne Stroustrup, *A Tour of C++* (3rd ed.): short overview of modern C++ up to C++20.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/): modern best practices.
- [cppreference.com](https://en.cppreference.com/): shows which standard added each feature.
