# Library API

## The `utf::string` class

### Member types

### Public member functions

> **`auto back () const -> char_type`**

Getting the code point of the last character of the string.

⚠️ This is an **O(1)** operation.

**Throws:** `out_of_range` in case of an empty string


> **`auto bytes_end () const -> pointer`**

Returns the pointer to the ending of the string's data.


> **`auto bytes () const -> pointer`**

Returns the pointer to the beginning of the string's data.


> **`auto chars () const -> view`**

Creates an iterable span object and returns it.

⚠️ This is an **O(1)** operation as it uses a pre-known range.


## The `utf::string::view` class
**[a.k.a `utf:string_view`]**

### Member types

### Public member functions

## The `utf::string_view::iterator` class

### Member types

### Public member functions