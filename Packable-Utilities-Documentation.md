## Overview
This header provides a standardized way to **serialize and deserialize** data to/from binary form in a consistent, portable, and extensible way.

---

## Concepts

### Primitive
```cpp
template <typename T>
concept Primitive = std::integral<T> || std::floating_point<T>;
```
- Represents **basic built-in fixed-size types** like `int`, `char`, `double`, etc.
- These types are directly copied into the buffer using `memcpy`.
- Example:
  ```cpp
  int x = 42;
  SerializeObject(x, buffer, offset);
  ```

---

### Packable
```cpp
template <typename T>
concept Packable = requires(T a, std::vector<uint8_t>& buf, size_t& offset) {
    { a.Serialize(buf, offset) };
    { a.Deserialize(buf, offset) };
    { a.GetSerializedSize() } -> std::convertible_to<size_t>;
};
```
A type is **Packable** if it can:
- **Serialize** itself to a byte buffer
- **Deserialize** itself from a byte buffer
- **Report its serialized size**

Example:
```cpp
struct Point {
    int x, y;

    void Serialize(std::vector<uint8_t>& buffer, size_t& offset) const {
        SerializeObject(x, buffer, offset);
        SerializeObject(y, buffer, offset);
    }

    void Deserialize(const std::vector<uint8_t>& buffer, size_t& offset) {
        DeserializeObject(x, buffer, offset);
        DeserializeObject(y, buffer, offset);
    }

    size_t GetSerializedSize() const {
        return GetObjectSerializedSize(x) + GetObjectSerializedSize(y);
    }
};
```

---

### Serializable
```cpp
template <typename T>
concept Serializable =
    Primitive<T> ||
    Packable<T> ||
    std::is_same_v<T, std::string> ||
    is_packable_vector<T>::value;
```
This defines the **umbrella concept** for everything that can be serialized.

Serializable types are:
- **Primitive** types (`int`, `float`, etc.)
- **Packable** user-defined objects
- **Strings**
- **Vectors** of serializable types

---

## Core Functions

### Primitive Serialization
```cpp
template <Primitive T>
void SerializeObject(T object, std::vector<uint8_t>& buffer, size_t& offset);
```
- Converts `object` into **big-endian** order.
- Copies raw bytes into `buffer` starting at `offset`.
- Increments `offset` by `sizeof(T)`.

```cpp
template <Primitive T>
void DeserializeObject(T& object, const std::vector<uint8_t>& buffer, size_t& offset);
```
- Reads `sizeof(T)` bytes from buffer.
- Converts from **big-endian** to host order.
- Increments `offset`.

```cpp
template <Primitive T>
constexpr size_t GetObjectSerializedSize(T& object);
```
- Returns `sizeof(T)`.

**Example:**
```cpp
int a = 123;
size_t offset = 0;
SerializeObject(a, buffer, offset);   // 4 bytes written
int b;
offset = 0;
DeserializeObject(b, buffer, offset); // restores 123
```

---

### String Serialization
```cpp
void SerializeObject(const std::string& object, std::vector<uint8_t>& buffer, size_t& offset);
```
- First writes string length (`size_t`, big-endian).
- Then writes raw string bytes (without null terminator).

```cpp
void DeserializeObject(std::string& object, const std::vector<uint8_t>& buffer, size_t& offset);
```
- Reads length (`size_t`).
- Extracts that many bytes into `object`.

```cpp
constexpr size_t GetObjectSerializedSize(const std::string& object);
```
- Returns `sizeof(size_t) + object.size()`.

**Example:**
```cpp
std::string msg = "Hi!";
SerializeObject(msg, buffer, offset);
// buffer = [ length=3 ][ 'H' ][ 'i' ][ '!' ]
```

---

### Vector of Primitives
```cpp
template <Primitive T>
void SerializeObject(const std::vector<T>& object, std::vector<uint8_t>& buffer, size_t& offset);
```
- Writes vector length (`size_t`).
- Serializes each element.

```cpp
template <Primitive T>
void DeserializeObject(std::vector<T>& object, const std::vector<uint8_t>& buffer, size_t& offset);
```
- Reads vector length.
- Resizes vector.
- Deserializes elements.

```cpp
template <Primitive T>
constexpr size_t GetObjectSerializedSize(const std::vector<T>& object);
```
- Returns `sizeof(size_t) + sizeof(T) * object.size()`.

**Example:**
```cpp
std::vector<int> v{10, 20, 30};
SerializeObject(v, buffer, offset);
// buffer = [ size=3 ][ 10 ][ 20 ][ 30 ]
```

---

### Vector of Packables
```cpp
template <Packable T>
void SerializeObject(const std::vector<T>& object, std::vector<uint8_t>& buffer, size_t& offset);
```
- Writes vector length.
- Calls `Serialize()` for each element.

```cpp
template <Packable T>
void DeserializeObject(std::vector<T>& object, const std::vector<uint8_t>& buffer, size_t& offset);
```
- Reads vector length.
- Calls `Deserialize()` for each element.

```cpp
template <Packable T>
constexpr size_t GetObjectSerializedSize(const std::vector<T>& object);
```
- Returns `sizeof(size_t) + sum of element sizes`.

---

### Vector of Strings
```cpp
void SerializeObject(const std::vector<std::string>& object, std::vector<uint8_t>& buffer, size_t& offset);
void DeserializeObject(std::vector<std::string>& object, const std::vector<uint8_t>& buffer, size_t& offset);
constexpr size_t GetObjectSerializedSize(const std::vector<std::string>& object);
```
- Works like vector of packables, except elements are strings.

**Example:**
```cpp
std::vector<std::string> names{"Alice", "Bob"};
SerializeObject(names, buffer, offset);
// buffer = [ size=2 ] [ len=5 "Alice" ] [ len=3 "Bob" ]
```

---

## Reference Table

| Function | Purpose | Example |
|----------|---------|---------|
| `SerializeObject(T, buffer, offset)` | Writes object to buffer | `SerializeObject(42, buf, off);` |
| `DeserializeObject(T&, buffer, offset)` | Reads object from buffer | `DeserializeObject(x, buf, off);` |
| `GetObjectSerializedSize(T)` | Gets byte size | `GetObjectSerializedSize("Hello")` |
| `SerializeObject(std::vector<T>, ...)` | Writes array-like data | `SerializeObject(v, buf, off);` |
| `DeserializeObject(std::vector<T>&, ...)` | Reads array-like data | `DeserializeObject(v, buf, off);` |

---

## Summary
- **All primitives**: fixed-size raw copies, endian-safe.
- **Strings**: length + bytes (binary-safe, no null terminator).
- **Vectors**: size + serialized elements.
- **Packables**: user-defined, recursive serialization.
- **Offset handling**: all functions automatically advance the buffer position so multiple fields can be serialized/deserialized sequentially.

This design allows **complex nested data structures** to be safely serialized across platforms.
