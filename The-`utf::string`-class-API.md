# Member types

# Public member functions

## Constructors

#### `string::string ()`
Default constructor. Does not allocate any memory in the heap.

#### `string::string (string const&)`
Copy constructor.

#### `string::string (string&&)`
Move constructor.

#### `string::string (const char*)`
Converting constructor from a C-string.

#### `string::string (view const&)`
Converting constructor from a string view. The effect is equivalent to invoke `view::to_string ()`.

#### `string::string (string::char_type Ch, string::size_type N)`
Constructs a string as a copy of `Ch` character `N` times.

#### ![static](https://img.shields.io/badge/static-blue) `string::from_bytes (std::vector<uint8_t> const&) -> string`
Converting constructor from a vector of UTF-8 bytes. For example,
```C++
utf::string::from_bytes({ 0b11000010, 0b10100101, '1', '0' })
```
is equal to `"¥10"`.

#### ![static](https://img.shields.io/badge/static-blue) `string::from_unicode (std::initializer_list<string::char_type>) -> string`
Converting constructor from a list of Unicode codepoints. For example,
```C++
utf::string::from_unicode({ 0xA5, '1', '0' });
```
is equal to `"¥10"`.

#### ![static](https://img.shields.io/badge/static-blue) `string::from_std_string (std::string const&) -> string`
Converting constructor from an STL string object.

## Destructor

#### `string::~string ()`
Frees an allocated memory chunk.

## Convertors

#### ![const](https://img.shields.io/badge/const-red) `string::as_bytes () -> std::vector<uint8_t>`
Creates and returns an `std::vector` object containing UTF-8-encoded bytes of the string.

#### ![const](https://img.shields.io/badge/const-red) `string::as_unicode () -> std::vector<string::char_type>`
Creates and returns an `std::vector` object containing the Unicode codepoints of the string's characters.

## Transforming algorithms

#### `string::clear () -> string&`
Completely clears the string by deallocating its owned memory.

**Returns** `*this`.