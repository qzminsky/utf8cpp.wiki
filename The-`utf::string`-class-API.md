# Contents
1. [Member types](../wiki/The-%60utf::string%60-class-API#member-types)
2. [Public member functions](../wiki/The-%60utf::string%60-class-API#public-member-functions)
   1. [Constructors](../wiki/The-%60utf::string%60-class-API#constructors)
      * [`string ()`](../wiki/The-%60utf::string%60-class-API#-stringstring-)
      * [`string (string const&)`](../wiki/The-%60utf::string%60-class-API#-stringstring-string-const)
      * [`string (string&&)`](../wiki/The-%60utf::string%60-class-API#-stringstring-string)
      * [`string (const char*)`](../wiki/The-%60utf::string%60-class-API#-stringstring-const-char)
      * [`string (view const&)`](../wiki/The-%60utf::string%60-class-API#-stringstring-view-const)
      * [`string (string::char_type, string::size_type)`](../wiki/The-%60utf::string%60-class-API#-stringstring-stringchar_type-ch-stringsize_type-n)
      * [`from_bytes (std::vector<uint8_t> const&) -> string`](../wiki/The-%60utf::string%60-class-API#-stringfrom_bytes-stdvectoruint8_t-const---string-)
      * [`from_unicode (std::initializer_list<string::char_type>) -> string`](../wiki/The-%60utf::string%60-class-API#-stringfrom_unicode-stdinitializer_liststringchar_type---string-)
      * [`from_std_string (std::string const&) -> string`](../wiki/The-%60utf::string%60-class-API#-stringfrom_std_string-stdstring-const---string-)
   2. [Destructor](../wiki/The-%60utf::string%60-class-API#destructor)
      * [`~string ()`](../wiki/The-%60utf::string%60-class-API#-stringstring--1)
   3. [Convertors](../wiki/The-%60utf::string%60-class-API#convertors)
      * [`as_bytes () -> std::vector<uint8_t>`](../wiki/The-%60utf::string%60-class-API#-stringas_bytes----stdvectoruint8_t-)
      * [`as_unicode () -> std::vector<string::char_type>`](../wiki/The-%60utf::string%60-class-API#-stringas_unicode----stdvectorstringchar_type-)
   4. [Transforming algorithms](../wiki/The-%60utf::string%60-class-API#transforming-algorithms)
      * [`clear () -> string&`](../wiki/The-%60utf::string%60-class-API#-stringclear----string)
      * [`clone () -> string`](../wiki/The-%60utf::string%60-class-API#-stringclone----string-)
      * [`erase (string::size_type, string::size_type) -> string&`](../wiki/The-%60utf::string%60-class-API#-stringerase-stringsize_type-pos-stringsize_type-n--1---string)
      * [`erase (string_view const&) -> string&`](../wiki/The-%60utf::string%60-class-API#-stringerase-string_view-const-vi---string)
      * [`erase (string_view::iterator const&) -> string&`](../wiki/The-%60utf::string%60-class-API#-stringerase-string_viewiterator-const-iter---string)
      * [`insert (string::size_type, string::char_type) -> string&`](../wiki/The-%60utf::string%60-class-API#-stringinsert-stringsize_type-pos-stringchar_type-ucode---string)
      * [`insert (string::size_type, string_view const&) -> string&`](../wiki/The-%60utf::string%60-class-API#-stringinsert-stringsize_type-pos-string_view-const---string)
      * [`insert (string_view::iterator const&, string::char_type) -> string&`](../wiki/The-%60utf::string%60-class-API#-stringinsert-string_viewiterator-const-iter-stringchar_type-ucode---string)
      * [`insert (string_view::iterator const&, string_view const&) -> string&`](../wiki/The-%60utf::string%60-class-API#-stringinsert-string_viewiterator-const-iter-string_view-const---string)
      * [`pop () -> string::char_type`](../wiki/The-%60utf::string%60-class-API#-stringpop----stringchar_type)
      * [`push (string::char_type) -> string&`](../wiki/The-%60utf::string%60-class-API#-stringpush-stringchar_type-ucode---string)
      * [`push (string_view const&) -> string&`](../wiki/The-%60utf::string%60-class-API#-stringpush-string_view-const---string)
      * [`remove_if (Functor&&) -> string&`](../wiki/The-%60utf::string%60-class-API#-stringremove_if-functor---string--)
      * [`remove (string::char_type, Char...) -> string&`](../wiki/The-%60utf::string%60-class-API#-stringremove-stringchar_type-char---string-)
      * [`remove (string_view const&, View const&...) -> string&`](../wiki/The-%60utf::string%60-class-API#-stringremove-string_view-const-view-const---string--)
      * [`replace_all_if (Functor&&, string::char_type) -> string&`](../wiki/The-%60utf::string%60-class-API#-stringreplace_all_if-functor-stringchar_type-ucode---string-)

# Member types

# Public member functions

## Constructors

##### ¶ `string::string ()`
Default constructor. Does not allocate any memory in the heap.
***
##### ¶ `string::string (string const&)`
Copy constructor.
***
##### ¶ `string::string (string&&)`
Move constructor.
***
##### ¶ `string::string (const char*)`
Converting constructor from a C-string.
***
##### ¶ `string::string (view const&)`
Converting constructor from a string view. The effect is equivalent to invoke `view::to_string ()`.
***
##### ¶ `string::string (string::char_type Ch, string::size_type N)`
Constructs a string as a copy of `Ch` character `N` times.
***
##### ¶ `string::from_bytes (std::vector<uint8_t> const&) -> string` ![static](https://img.shields.io/badge/static-blue)
Converting constructor from a vector of UTF-8 bytes. For example,
```C++
utf::string::from_bytes({ 0b11000010, 0b10100101, '1', '0' })
```
is equal to `"¥10"`.
***
##### ¶ `string::from_unicode (std::initializer_list<string::char_type>) -> string` ![static](https://img.shields.io/badge/static-blue)
Converting constructor from a list of Unicode codepoints. For example,
```C++
utf::string::from_unicode({ 0xA5, '1', '0' });
```
is equal to `"¥10"`.
***
##### ¶ `string::from_std_string (std::string const&) -> string` ![static](https://img.shields.io/badge/static-blue)
Converting constructor from an STL string object.

## Destructor

##### ¶ `string::~string ()`
Frees an allocated memory chunk.

## Convertors

##### ¶ `string::as_bytes () -> std::vector<uint8_t>` ![const](https://img.shields.io/badge/const-red)
Creates and returns an `std::vector` object containing UTF-8-encoded bytes of the string.
***
##### ¶ `string::as_unicode () -> std::vector<string::char_type>` ![const](https://img.shields.io/badge/const-red)
Creates and returns an `std::vector` object containing the Unicode codepoints of the string's characters.

## Transforming algorithms

##### ¶ `string::clear () -> string&`
Completely clears the string by deallocating its owned memory.

**Returns** `*this`.
***
##### ¶ `string::clone () -> string` ![const](https://img.shields.io/badge/const-red)
Returns the copy of the original string. Useful for chaining, e.g.,
```C++
auto ModifiedCopy = StayOriginal.clone().insert(5, "substring");
```
***
##### ¶ `string::erase (string::size_type pos, string::size_type N = 1) -> string&`
Removes `N` characters starting from the given index `pos`.

⚠ **Throws:**
  * `utf::invalid_argument` if `pos` is negative;
  * `utf::length_error` if `N` is negative.

**Returns** `*this`.
***
##### ¶ `string::erase (string_view const& vi) -> string&`
Removes all characters in the given range.

⚠ **Throws** `utf::out_of_range` if `vi` ⊄ `*this`.

**Returns** `*this`.
***
##### ¶ `string::erase (string_view::iterator const& iter) -> string&`
Removes one character by an iterator `iter`.

⚠ **Throws** `utf::out_of_range` if `iter` ∉ `*this`.

**Returns** `*this`.
***
##### ¶ `string::insert (string::size_type pos, string::char_type ucode) -> string&`
Inserts a character `ucode` into the string before the `pos`-th.

⚠ **Throws:**
  * `utf::invalid_argument` if `pos` is negative;
  * `utf::unicode_error` in case of `ucode`s invalid codepoint.

**Returns** `*this`.
***
##### ¶ `string::insert (string::size_type pos, string_view const&) -> string&`
Inserts a substring into the string before the `pos`-th.

⚠ **Throws** `utf::invalid_argument` if `pos` is negative.

**Returns** `*this`.
***
##### ¶ `string::insert (string_view::iterator const& iter, string::char_type ucode) -> string&`
Inserts a character `ucode` into the string before the character pointing by `iter`.

⚠ **Throws:**
  * `utf::out_of_range` if `iter` ∉ `*this`;
  * `utf::unicode_error` in case of `ucode`s invalid codepoint.

**Returns** `*this`.
***
##### ¶ `string::insert (string_view::iterator const& iter, string_view const&) -> string&`
Inserts a substring into the string before the character pointing by `iter`.

⚠ **Throws** `utf::out_of_range` if `iter` ∉ `*this`.

**Returns** `*this`.
***
##### ¶ `string::pop () -> string::char_type`
Removes the last character from the string and returns its codepoint.

⚠ **Throws** `utf::underflow_error` if `*this` was empty before modifying.
***
##### ¶ `string::push (string::char_type ucode) -> string&`
Appends a given Unicode character to the end of the string.

⚠ **Throws** `utf::unicode_error` in case of `ucode`s invalid codepoint.

**Returns** `*this`.
***
##### ¶ `string::push (string_view const&) -> string&`
Appends a given substring to the end of current string.

**Returns** `*this`.
***
##### ¶ `string::remove_if (Functor&&) -> string&` ![template](https://img.shields.io/badge/template-Functor-lightgrey) ![noexcept](https://img.shields.io/badge/noexcept-blueviolet)
Removes all characters satisfying specified criteria from the string.

**Template constraints:**
  * ![cpp17](https://img.shields.io/badge/c++-17-blue?style=social) `std::is_invocable<Functor, string::char_type>`;
  * ![cpp20](https://img.shields.io/badge/c++-20-blue?style=social) `std::predicate<Functor, string::char_type>`.

**Returns** `*this`.
***
##### ¶ `string::remove (string::char_type, Char...) -> string&` ![template](https://img.shields.io/badge/template-Char-lightgrey)
Removes all occurrences of the every character in the string.

**Template constraints:**
  * ![cpp17](https://img.shields.io/badge/c++-17-blue?style=social) `std::is_convertible<Char, string::char_type>...`;
  * ![cpp20](https://img.shields.io/badge/c++-20-blue?style=social) `std::convertible_to<Char, string::char_type>...`.

⚠ **Throws** `utf::unicode_error` in case of any character's invalid codepoint.

**Returns** `*this`.
***
##### ¶ `string::remove (string_view const&, View const&...) -> string&` ![template](https://img.shields.io/badge/template-View-lightgrey) ![noexcept](https://img.shields.io/badge/noexcept-blueviolet)
Removes all occurences of the every substring in the string.

**Template constraints:**
  * ![cpp17](https://img.shields.io/badge/c++-17-blue?style=social) `std::is_convertible<View, string_view>...`;
  * ![cpp20](https://img.shields.io/badge/c++-20-blue?style=social) `std::convertible_to<View, string_view>...`.

**Returns** `*this`.
***
##### ¶ `string::replace_all_if (Functor&&, string::char_type ucode) -> string&` ![template](https://img.shields.io/badge/template-Functor-lightgrey)
Replaces all characters satisfying specified criteria by another one.

**Template constraints:**
  * ![cpp17](https://img.shields.io/badge/c++-17-blue?style=social) `std::is_invocable<Functor, string::char_type>`;
  * ![cpp20](https://img.shields.io/badge/c++-20-blue?style=social) `std::predicate<Functor, string::char_type>`.

⚠ **Throws** `utf::unicode_error` in case of `ucode`s invalid codepoint.

**Returns** `*this`.