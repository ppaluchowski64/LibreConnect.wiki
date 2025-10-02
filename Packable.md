# Package Class Documentation

## Overview
The `Package` class is a templated class designed to handle serialization and deserialization of structured data packages.  
It supports both primitive and user-defined `Packable` types, with facilities for creating, moving, and retrieving package contents.

---

## Class Definition
```cpp
template <PackageTypeConcept T>
class Package final {
public:
    Package();
    Package(const Package&) = delete;
    Package& operator=(const Package&) = delete;
    Package(Package&& other) noexcept;
    Package& operator=(Package&& other) noexcept;
    ~Package();

    explicit Package(const PackageHeader& header);

    NO_DISCARD PackageHeader& GetHeader();
    NO_DISCARD PackageHeader GetHeaderCopy() const;
    NO_DISCARD uint8_t* GetRawBody();

    template <Serializable T0>
    NO_DISCARD T0 GetValue();

    template <Serializable T0>
    void GetValue(T0& value);

    template <Serializable... Args>
    static Package Create(T type, Args... args);

    template <Serializable... Args>
    static std::unique_ptr<Package> CreateUnique(T type, Args... args);

private:
    template <Serializable T0>
    static void InsertElementToBody(T0& arg, Package& package, size_t& offset);

    template <Serializable T0>
    static void CalculateElementSize(const T0& arg, PackageHeader& header);

    std::vector<uint8_t> m_buffer;
    PackageHeader        m_header{};
    size_t               m_readOffset{0};
};
```

---

## Constructors & Destructor
- **`Package()`**  
  Default constructor. Initializes an empty package with zeroed header.

- **`explicit Package(const PackageHeader& header)`**  
  Constructs a package with a given header and resizes internal buffer.

- **`Package(Package&& other) noexcept`**  
  Move constructor. Transfers ownership of buffer and header.

- **`Package& operator=(Package&& other) noexcept`**  
  Move assignment operator. Clears old buffer and takes over another package’s data.

- **`~Package()`**  
  Default destructor.

**Deleted Functions**
- `Package(const Package&) = delete;`
- `Package& operator=(const Package&) = delete;`

(Copy semantics are intentionally disallowed to avoid duplication issues with internal buffer ownership.)

---

## Public Member Functions

### Header Access
- **`PackageHeader& GetHeader()`**  
  Returns reference to the internal package header.

- **`PackageHeader GetHeaderCopy() const`**  
  Returns a copy of the package header.

- **`uint8_t* GetRawBody()`**  
  Returns raw pointer to the internal buffer body.

---

### Value Extraction
- **`template <Serializable T0> T0 GetValue()`**  
  Retrieves and deserializes a value from the package.

- **`template <Serializable T0> void GetValue(T0& value)`**  
  Deserializes a value into an existing reference.

---

### Package Creation
- **`template <Serializable... Args> static Package Create(T type, Args... args)`**  
  Creates a new `Package` with the given type and serialized contents.

- **`template <Serializable... Args> static std::unique_ptr<Package> CreateUnique(T type, Args... args)`**  
  Creates a new `Package` on the heap and returns it as `std::unique_ptr`.

---

## Private Helper Functions
- **`template <Serializable T0> static void InsertElementToBody(T0& arg, Package& package, size_t& offset)`**  
  Serializes and inserts an element into the package buffer.

- **`template <Serializable T0> static void CalculateElementSize(const T0& arg, PackageHeader& header)`**  
  Calculates and accumulates the serialized size of an element into the header.

---

## Member Variables
- `std::vector<uint8_t> m_buffer;` — Internal buffer holding serialized data.
- `PackageHeader m_header;` — Metadata about package type, size, and flags.
- `size_t m_readOffset;` — Current read position in the buffer.

---

## Related Types
- **`PackageHeader`**  
  Contains package metadata: type, size, and flags.
- **`PackageFlag`**  
  Enum defining optional flags for a package.

---
