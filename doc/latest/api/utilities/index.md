---
documentID: "6924d829b0dd6852baf34b6441ea5606133b947c530c38bd5c3238311b2a5b28"
docname: "api/utilities/index"
title: "Utilities - LIEF Documentation"
description: "Utilities. LIEF exposes a demangling API for the following formats:"
canonical: "https://lief.re/doc/latest/api/utilities/index.html"
markdownURL: "https://lief.re/doc/latest/api/utilities/index.md"
documentationVersion: "2.0.0"
documentationChannel: "latest"
language: "en"
contentHash: "5b1a8ecc584dc3d9b81b186cd8629503590e46d84dbaedc53ba92d17c3ffd96d"
---

# [Utilities](<https://lief.re/doc/latest/api/utilities/index.html#utilities>)

## [Demangling](<https://lief.re/doc/latest/api/utilities/index.html#demangling>)

LIEF exposes a demangling API for the following formats:

**MSVC**

**Input**

```python
lief.demangle("?h@@YAXH@Z")
```

**Result**

```text
void __cdecl h(int)
```

**Rust**

**Input**

```python
lief.demangle("_RNvCskwGfYPst2Cb_3foo16example_function")
```

**Result**

```text
foo::example_function
```

**Itanium C++**

**Input**

```python
lief.demangle("_ZTSN3lld13SpecificAllocINS_4coff9TpiSourceEEE")
```

**Result**

```text
typeinfo name for lld::SpecificAlloc<lld::coff::TpiSource>
```

**Swift/Obj-C**

**Input**

```python
lief.demangle("_$s10Foundation4DataV15_RepresentationON")
```

**Result**

```text
type metadata for Foundation.Data._Representation
```

### [` LIEF::demangle `](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF8demangleENSt11string_viewE>)

[result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;std::string&gt; LIEF::demangle(std::string\_view mangled)

Demangle the given input.

This function only works with the extended version of LIEF

### [` lief.demangle `](<https://lief.re/doc/latest/api/utilities/index.html#lief.demangle>)

lief.demangle(*mangled: str*) → str | None

Demangle the given input.

> **Warning**
> 
> This function only works with the extended version of LIEF

[`lief::demangle`](<https://lief-rs.s3.fr-par.scw.cloud/doc/latest/lief/fn.demangle.html>)

## [Extended Version](<https://lief.re/doc/latest/api/utilities/index.html#extended-version>)

To check if the current build is an [extended](<https://lief.re/doc/latest/extended/intro.html#extended-intro>) version, you can use:

### [` LIEF::is_extended `](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF11is_extendedEv>)

bool LIEF::is\_extended()

Whether this version of LIEF includes extended features.

### [` lief._lief.__extended__ `](<https://lief.re/doc/latest/api/utilities/index.html#lief._lief.__extended__>)

lief.\_lief.\_\_extended\_\_ = False

Returns True when the argument is true, False otherwise. The builtins True and False are the only two instances of the class bool. The class bool is a subclass of the class int, and cannot be subclassed.

[`lief::is_extended`](<https://lief-rs.s3.fr-par.scw.cloud/doc/latest/lief/fn.is_extended.html>)

In C++, you can also check if `LIEF_EXTENDED` is defined:

```cpp
#include <LIEF/config.hpp>

#if defined(LIEF_EXTENDED)
// Extended version
#else
// Regular version
#endif
```

To get details about the version of the current extended build:

### [` LIEF::extended_version_info `](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF21extended_version_infoEv>)

std::string LIEF::extended\_version\_info()

Details about the extended version.

### [` lief.lief_version_t `](<https://lief.re/doc/latest/api/utilities/index.html#lief.lief_version_t>)

class lief.lief\_version\_t

Bases: `object`

#### [` id `](<https://lief.re/doc/latest/api/utilities/index.html#lief.lief_version_t.id>)

property id → int

#### [` major `](<https://lief.re/doc/latest/api/utilities/index.html#lief.lief_version_t.major>)

property major → int

#### [` minor `](<https://lief.re/doc/latest/api/utilities/index.html#lief.lief_version_t.minor>)

property minor → int

#### [` patch `](<https://lief.re/doc/latest/api/utilities/index.html#lief.lief_version_t.patch>)

property patch → int

## [Platform](<https://lief.re/doc/latest/api/utilities/index.html#platform>)

### [` lief.PLATFORMS `](<https://lief.re/doc/latest/api/utilities/index.html#lief.PLATFORMS>)

class lief.PLATFORMS(*\*values*)

Bases: `Enum`

#### [` ANDROID `](<https://lief.re/doc/latest/api/utilities/index.html#lief.PLATFORMS.ANDROID>)

ANDROID = 2

#### [` IOS `](<https://lief.re/doc/latest/api/utilities/index.html#lief.PLATFORMS.IOS>)

IOS = 4

#### [` LINUX `](<https://lief.re/doc/latest/api/utilities/index.html#lief.PLATFORMS.LINUX>)

LINUX = 1

#### [` OSX `](<https://lief.re/doc/latest/api/utilities/index.html#lief.PLATFORMS.OSX>)

OSX = 5

#### [` UNKNOWN `](<https://lief.re/doc/latest/api/utilities/index.html#lief.PLATFORMS.UNKNOWN>)

UNKNOWN = 3

#### [` WINDOWS `](<https://lief.re/doc/latest/api/utilities/index.html#lief.PLATFORMS.WINDOWS>)

WINDOWS = 3

#### [` from_value `](<https://lief.re/doc/latest/api/utilities/index.html#lief.PLATFORMS.from_value>)

from\_value(*arg: int*) → [lief.PLATFORMS](<https://lief.re/doc/latest/api/utilities/index.html#lief.PLATFORMS> "lief.PLATFORMS") = &lt;nanobind.nb\_func object&gt;

## [Android Platform](<https://lief.re/doc/latest/api/utilities/index.html#android-platform>)

### [` lief.Android.code_name `](<https://lief.re/doc/latest/api/utilities/index.html#lief.Android.code_name>)

lief.Android.code\_name(*version: [lief.Android.ANDROID\_VERSIONS](<https://lief.re/doc/latest/api/utilities/index.html#lief.Android.ANDROID_VERSIONS> "lief.Android.ANDROID_VERSIONS")*) → str

Return the Android code associated with a [`ANDROID_VERSIONS`](<https://lief.re/doc/latest/api/utilities/index.html#lief.Android.ANDROID_VERSIONS> "lief.Android.ANDROID_VERSIONS").

For example: `Nougat`

### [` lief.Android.version_string `](<https://lief.re/doc/latest/api/utilities/index.html#lief.Android.version_string>)

lief.Android.version\_string(*version: [lief.Android.ANDROID\_VERSIONS](<https://lief.re/doc/latest/api/utilities/index.html#lief.Android.ANDROID_VERSIONS> "lief.Android.ANDROID_VERSIONS")*) → str

Return the [`ANDROID_VERSIONS`](<https://lief.re/doc/latest/api/utilities/index.html#lief.Android.ANDROID_VERSIONS> "lief.Android.ANDROID_VERSIONS") as a string.

For example: `7.0.1`

### [` lief.Android.ANDROID_VERSIONS `](<https://lief.re/doc/latest/api/utilities/index.html#lief.Android.ANDROID_VERSIONS>)

class lief.Android.ANDROID\_VERSIONS(*\*values*)

Bases: `Enum`

#### [` UNKNOWN `](<https://lief.re/doc/latest/api/utilities/index.html#lief.Android.ANDROID_VERSIONS.UNKNOWN>)

UNKNOWN = 0

#### [` VERSION_601 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.Android.ANDROID_VERSIONS.VERSION_601>)

VERSION\_601 = 1

#### [` VERSION_700 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.Android.ANDROID_VERSIONS.VERSION_700>)

VERSION\_700 = 2

#### [` VERSION_710 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.Android.ANDROID_VERSIONS.VERSION_710>)

VERSION\_710 = 3

#### [` VERSION_712 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.Android.ANDROID_VERSIONS.VERSION_712>)

VERSION\_712 = 4

#### [` VERSION_800 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.Android.ANDROID_VERSIONS.VERSION_800>)

VERSION\_800 = 5

#### [` VERSION_810 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.Android.ANDROID_VERSIONS.VERSION_810>)

VERSION\_810 = 6

#### [` VERSION_900 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.Android.ANDROID_VERSIONS.VERSION_900>)

VERSION\_900 = 7

#### [` from_value `](<https://lief.re/doc/latest/api/utilities/index.html#lief.Android.ANDROID_VERSIONS.from_value>)

from\_value(*arg: int*) → [lief.Android.ANDROID\_VERSIONS](<https://lief.re/doc/latest/api/utilities/index.html#lief.Android.ANDROID_VERSIONS> "lief.Android.ANDROID_VERSIONS") = &lt;nanobind.nb\_func object&gt;

### [` LIEF::Android::code_name `](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF7Android9code_nameE16ANDROID_VERSIONS>)

const char \*LIEF::Android::code\_name([ANDROID\_VERSIONS](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF7Android16ANDROID_VERSIONSE> "LIEF::Android::ANDROID_VERSIONS") version)

### [` LIEF::Android::version_string `](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF7Android14version_stringE16ANDROID_VERSIONS>)

const char \*LIEF::Android::version\_string([ANDROID\_VERSIONS](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF7Android16ANDROID_VERSIONSE> "LIEF::Android::ANDROID_VERSIONS") version)

### [` LIEF::Android::ANDROID_VERSIONS `](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF7Android16ANDROID_VERSIONSE>)

enum class LIEF::Android::ANDROID\_VERSIONS

*Values:*

#### [` VERSION_UNKNOWN `](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF7Android16ANDROID_VERSIONS15VERSION_UNKNOWNE>)

enumerator VERSION\_UNKNOWN = 0

#### [` VERSION_601 `](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF7Android16ANDROID_VERSIONS11VERSION_601E>)

enumerator VERSION\_601 = 1

#### [` VERSION_700 `](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF7Android16ANDROID_VERSIONS11VERSION_700E>)

enumerator VERSION\_700 = 2

#### [` VERSION_710 `](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF7Android16ANDROID_VERSIONS11VERSION_710E>)

enumerator VERSION\_710 = 3

#### [` VERSION_712 `](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF7Android16ANDROID_VERSIONS11VERSION_712E>)

enumerator VERSION\_712 = 4

#### [` VERSION_800 `](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF7Android16ANDROID_VERSIONS11VERSION_800E>)

enumerator VERSION\_800 = 5

#### [` VERSION_810 `](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF7Android16ANDROID_VERSIONS11VERSION_810E>)

enumerator VERSION\_810 = 6

#### [` VERSION_900 `](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF7Android16ANDROID_VERSIONS11VERSION_900E>)

enumerator VERSION\_900 = 7

## [Python Streams](<https://lief.re/doc/latest/api/utilities/index.html#python-streams>)

### [` lief.BinaryStream `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream>)

class lief.BinaryStream

Bases: `object`

#### [` align `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.align>)

align(*self*, *align\_on: int*) → int

#### [` decrement_pos `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.decrement_pos>)

decrement\_pos(*self*, *value: int*) → None

#### [` end `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.end>)

property end → int

#### [` end_addr `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.end_addr>)

property end\_addr → int

#### [` increment_pos `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.increment_pos>)

increment\_pos(*self*, *value: int*) → [lief.\_lief.BinaryStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream> "lief._lief.BinaryStream")

#### [` is_memory_stream `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.is_memory_stream>)

property is\_memory\_stream → bool

#### [` p `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.p>)

property p → int

#### [` p_addr `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.p_addr>)

property p\_addr → int

#### [` peek_data `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.peek_data>)

peek\_data(*self*, *offset: int*, *size: int*, *virtual\_address: int = 0*) → bytes | None

#### [` peek_i16peek_i16 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.peek_i16>)

peek\_i16(*self*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

**peek\_i16(*self*, *offset: int*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")**

#### [` peek_i32peek_i32 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.peek_i32>)

peek\_i32(*self*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

**peek\_i32(*self*, *offset: int*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")**

#### [` peek_i64peek_i64 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.peek_i64>)

peek\_i64(*self*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

**peek\_i64(*self*, *offset: int*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")**

#### [` peek_i8peek_i8 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.peek_i8>)

peek\_i8(*self*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

**peek\_i8(*self*, *offset: int*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")**

#### [` peek_string `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.peek_string>)

peek\_string(*self*, *maxsize: int = 18446744073709551615*) → str | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

#### [` peek_string_at `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.peek_string_at>)

peek\_string\_at(*self*, *offset: int*, *maxsize: int = 18446744073709551615*) → str | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

#### [` peek_u16peek_u16 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.peek_u16>)

peek\_u16(*self*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

**peek\_u16(*self*, *offset: int*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")**

#### [` peek_u16stringpeek_u16stringpeek_u16string `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.peek_u16string>)

peek\_u16string(*self*) → str | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

**peek\_u16string(*self*, *length: int*) → str | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

**peek\_u16string(*self*, *offset: int*, *length: int*) → str | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")****

#### [` peek_u32peek_u32 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.peek_u32>)

peek\_u32(*self*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

**peek\_u32(*self*, *offset: int*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")**

#### [` peek_u64peek_u64 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.peek_u64>)

peek\_u64(*self*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

**peek\_u64(*self*, *offset: int*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")**

#### [` peek_u8peek_u8 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.peek_u8>)

peek\_u8(*self*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

**peek\_u8(*self*, *offset: int*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")**

#### [` pos `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.pos>)

property pos → int

#### [` read_dataread_data `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.read_data>)

read\_data(*self*, *size: int*) → bytes | None

**read\_data(*self*) → bytes | None**

#### [` read_dwarf_encoded `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.read_dwarf_encoded>)

read\_dwarf\_encoded(*self*, *encoding: int*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

#### [` read_i16 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.read_i16>)

read\_i16(*self*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

#### [` read_i32 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.read_i32>)

read\_i32(*self*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

#### [` read_i64 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.read_i64>)

read\_i64(*self*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

#### [` read_i8 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.read_i8>)

read\_i8(*self*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

#### [` read_mutf8 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.read_mutf8>)

read\_mutf8(*self*, *maxsize: int = 18446744073709551615*) → str | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

#### [` read_sleb128 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.read_sleb128>)

read\_sleb128(*self*) → tuple[int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors"), int]

#### [` read_string `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.read_string>)

read\_string(*self*, *maxsize: int = 18446744073709551615*) → str | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

#### [` read_u16 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.read_u16>)

read\_u16(*self*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

#### [` read_u16stringread_u16string `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.read_u16string>)

read\_u16string(*self*) → str | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

**read\_u16string(*self*, *length: int*) → str | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")**

#### [` read_u32 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.read_u32>)

read\_u32(*self*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

#### [` read_u64 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.read_u64>)

read\_u64(*self*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

#### [` read_u8 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.read_u8>)

read\_u8(*self*) → int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

#### [` read_uleb128 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.read_uleb128>)

read\_uleb128(*self*) → tuple[int | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors"), int]

#### [` set_endian_swap `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.set_endian_swap>)

set\_endian\_swap(*self*, *swap: bool*) → None

#### [` setpos `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.setpos>)

setpos(*self*, *value: int*) → None

#### [` size `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.size>)

property size → int

#### [` start `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.start>)

property start → int

#### [` start_addr `](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream.start_addr>)

property start\_addr → int

### [` lief.FileStream `](<https://lief.re/doc/latest/api/utilities/index.html#lief.FileStream>)

class lief.FileStream

Bases: [`BinaryStream`](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream> "lief._lief.BinaryStream")

#### [` content `](<https://lief.re/doc/latest/api/utilities/index.html#lief.FileStream.content>)

property content → bytes

#### [` from_file `](<https://lief.re/doc/latest/api/utilities/index.html#lief.FileStream.from_file>)

from\_file(*arg: str | os.PathLike*) → [lief.FileStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.FileStream> "lief.FileStream") | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors") = &lt;nanobind.nb\_func object&gt;

### [` lief.SpanStream `](<https://lief.re/doc/latest/api/utilities/index.html#lief.SpanStream>)

class lief.SpanStream

Bases: [`BinaryStream`](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream> "lief._lief.BinaryStream")

#### [` content `](<https://lief.re/doc/latest/api/utilities/index.html#lief.SpanStream.content>)

property content → bytes

#### [` sliceslice `](<https://lief.re/doc/latest/api/utilities/index.html#lief.SpanStream.slice>)

slice(*self*, *offset: int*, *size: int*) → [lief.\_lief.SpanStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.SpanStream> "lief._lief.SpanStream") | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")

**slice(*self*, *offset: int*) → [lief.\_lief.SpanStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.SpanStream> "lief._lief.SpanStream") | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors")**

#### [` to_vector `](<https://lief.re/doc/latest/api/utilities/index.html#lief.SpanStream.to_vector>)

to\_vector(*self*) → [lief.\_lief.VectorStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.VectorStream> "lief._lief.VectorStream") | None

### [` lief.VectorStream `](<https://lief.re/doc/latest/api/utilities/index.html#lief.VectorStream>)

class lief.VectorStream

Bases: [`BinaryStream`](<https://lief.re/doc/latest/api/utilities/index.html#lief.BinaryStream> "lief._lief.BinaryStream")

#### [` content `](<https://lief.re/doc/latest/api/utilities/index.html#lief.VectorStream.content>)

property content → memoryview

#### [` from_bytes `](<https://lief.re/doc/latest/api/utilities/index.html#lief.VectorStream.from_bytes>)

from\_bytes(*buffer: bytes*) → [lief.VectorStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.VectorStream> "lief.VectorStream") | None = &lt;nanobind.nb\_func object&gt;

#### [` from_file `](<https://lief.re/doc/latest/api/utilities/index.html#lief.VectorStream.from_file>)

from\_file(*path: str | os.PathLike*) → [lief.VectorStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.VectorStream> "lief.VectorStream") | [lief.lief\_errors](<https://lief.re/doc/latest/api/error_handling/index.html#lief.lief_errors> "lief.lief_errors") = &lt;nanobind.nb\_func object&gt;

#### [` sliceslice `](<https://lief.re/doc/latest/api/utilities/index.html#lief.VectorStream.slice>)

slice(*self*, *arg0: int*, *arg1: int*, */*) → [lief.\_lief.SpanStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.SpanStream> "lief._lief.SpanStream") | None

**slice(*self*, *arg: int*, */*) → [lief.\_lief.SpanStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.SpanStream> "lief._lief.SpanStream") | None**

Overloaded function.

1. `slice(self, arg0: int, arg1: int, /) -> Optional[lief._lief.SpanStream]`

size

2. `slice(self, arg: int, /) -> Optional[lief._lief.SpanStream]`

offset

### [` lief.WriteStreamlief.WriteStream `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream>)

class lief.WriteStream(*self*)

**class lief.WriteStream(*self*, *endian\_swap: bool*)**

Bases: `object`

#### [` align `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.align>)

align(*self*, *alignment: int*, *fill: int = 0*) → [lief.\_lief.WriteStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream> "lief._lief.WriteStream")

#### [` endian_swap `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.endian_swap>)

property endian\_swap → bool

#### [` increase_capacity `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.increase_capacity>)

increase\_capacity(*self*, *size: int*) → [lief.\_lief.WriteStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream> "lief._lief.WriteStream")

#### [` pad `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.pad>)

pad(*self*, *size: int*, *value: int = 0*) → [lief.\_lief.WriteStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream> "lief._lief.WriteStream")

#### [` put `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.put>)

put(*self*, *c: int*) → [lief.\_lief.WriteStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream> "lief._lief.WriteStream")

#### [` raw `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.raw>)

property raw → memoryview

#### [` reserve `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.reserve>)

reserve(*self*, *size: int*) → [lief.\_lief.WriteStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream> "lief._lief.WriteStream")

#### [` seek_end `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.seek_end>)

seek\_end(*self*) → [lief.\_lief.WriteStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream> "lief._lief.WriteStream")

#### [` seekp `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.seekp>)

seekp(*self*, *pos: int*) → [lief.\_lief.WriteStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream> "lief._lief.WriteStream")

#### [` set_endian_swap `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.set_endian_swap>)

set\_endian\_swap(*self*, *swap: bool*) → None

#### [` size `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.size>)

property size → int

#### [` tellp `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.tellp>)

property tellp → int

#### [` writewritewritewrite `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.write>)

write(*self*, *buffer: bytes*) → [lief.\_lief.WriteStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream> "lief._lief.WriteStream")

**write(*self*, *s: str*) → [lief.\_lief.WriteStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream> "lief._lief.WriteStream")

**write(*self*, *buffer: collections.abc.Sequence[int]*) → [lief.\_lief.WriteStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream> "lief._lief.WriteStream")

**write(*self*, *other: [lief.\_lief.WriteStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream> "lief._lief.WriteStream")*) → [lief.\_lief.WriteStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream> "lief._lief.WriteStream")******

#### [` write_i16 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.write_i16>)

write\_i16(*self*, *arg: int*, */*) → [lief.\_lief.WriteStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream> "lief._lief.WriteStream")

#### [` write_i32 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.write_i32>)

write\_i32(*self*, *arg: int*, */*) → [lief.\_lief.WriteStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream> "lief._lief.WriteStream")

#### [` write_i64 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.write_i64>)

write\_i64(*self*, *arg: int*, */*) → [lief.\_lief.WriteStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream> "lief._lief.WriteStream")

#### [` write_i8 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.write_i8>)

write\_i8(*self*, *arg: int*, */*) → [lief.\_lief.WriteStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream> "lief._lief.WriteStream")

#### [` write_sleb128 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.write_sleb128>)

write\_sleb128(*self*, *value: int*) → [lief.\_lief.WriteStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream> "lief._lief.WriteStream")

#### [` write_u16 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.write_u16>)

write\_u16(*self*, *arg: int*, */*) → [lief.\_lief.WriteStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream> "lief._lief.WriteStream")

#### [` write_u32 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.write_u32>)

write\_u32(*self*, *arg: int*, */*) → [lief.\_lief.WriteStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream> "lief._lief.WriteStream")

#### [` write_u64 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.write_u64>)

write\_u64(*self*, *arg: int*, */*) → [lief.\_lief.WriteStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream> "lief._lief.WriteStream")

#### [` write_u8 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.write_u8>)

write\_u8(*self*, *arg: int*, */*) → [lief.\_lief.WriteStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream> "lief._lief.WriteStream")

#### [` write_uleb128 `](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream.write_uleb128>)

write\_uleb128(*self*, *value: int*) → [lief.\_lief.WriteStream](<https://lief.re/doc/latest/api/utilities/index.html#lief.WriteStream> "lief._lief.WriteStream")

## [Address Range](<https://lief.re/doc/latest/api/utilities/index.html#address-range>)

### [` lief.range_t `](<https://lief.re/doc/latest/api/utilities/index.html#lief.range_t>)

class lief.range\_t

Bases: `object`

#### [` high `](<https://lief.re/doc/latest/api/utilities/index.html#lief.range_t.high>)

property high → int

#### [` low `](<https://lief.re/doc/latest/api/utilities/index.html#lief.range_t.low>)

property low → int

#### [` size `](<https://lief.re/doc/latest/api/utilities/index.html#lief.range_t.size>)

property size → int

## [Python Leaks](<https://lief.re/doc/latest/api/utilities/index.html#python-leaks>)

### [` lief.disable_leak_warning `](<https://lief.re/doc/latest/api/utilities/index.html#lief.disable_leak_warning>)

lief.disable\_leak\_warning() → None

Disable nanobind warnings about leaked objects. For instance:

```text
nanobind: leaked 45 instances!
nanobind: leaked 25 types!
 - leaked type "lief._lief.FORMATS"
 - ... skipped remainder
nanobind: leaked 201 functions!
 - leaked function ""
 - leaked function "export_symbol"
 - ... skipped remainder
nanobind: this is likely caused by a reference counting issue in the binding code.
```

## [Helpers](<https://lief.re/doc/latest/api/utilities/index.html#helpers>)

The `lief.dump()` utility can be used to pretty-print a buffer.

For example:

```python
pe = lief.PE.parse("some.exe")
assert isinstance(pe, lief.PE.Binary)

text = pe.get_section(".text")
assert isinstance(pe, lief.PE.Section)

print(lief.dump(text.content))
```

### [` lief.dumplief.dump `](<https://lief.re/doc/latest/api/utilities/index.html#lief.dump>)

lief.dump(*\*args*) → str

**lief.dump(*buffer: bytes*, *title: str = ''*, *prefix: str = ''*, *limit: int = 0*) → str**

Hexdump the provided buffer:

```text
+---------------------------------------------------------------------+
| 88 56 05 00 00 00 00 00 00 00 00 00 22 58 05 00  | .V.........."X.. |
| 10 71 02 00 78 55 05 00 00 00 00 00 00 00 00 00  | .q..xU.......... |
| 68 5c 05 00 00 70 02 00 00 00 00 00 00 00 00 00  | h\...p.......... |
| 00 00 00 00 00 00 00 00 00 00 00 00              | ............     |
+---------------------------------------------------------------------+
```

### [` LIEF::dump `](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF4dumpERKNSt6vectorI7uint8_tEENSt11string_viewENSt11string_viewE6size_t>)

inline std::string LIEF::dump(const std::vector&lt;uint8\_t&gt; &amp;data, std::string\_view title = "", std::string\_view prefix = "", size\_t limit = 0)

### [` LIEF::dump `](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF4dumpEPK7uint8_t6size_tNSt11string_viewENSt11string_viewE6size_t>)

std::string LIEF::dump(const uint8\_t \*buffer, size\_t size, std::string\_view title = "", std::string\_view prefix = "", size\_t limit = 0)

Hexdump the provided buffer.

For instance:

```text
+---------------------------------------------------------------------+
| 88 56 05 00 00 00 00 00 00 00 00 00 22 58 05 00  | .V.........."X.. |
| 10 71 02 00 78 55 05 00 00 00 00 00 00 00 00 00  | .q..xU.......... |
| 68 5c 05 00 00 70 02 00 00 00 00 00 00 00 00 00  | h\...p.......... |
| 00 00 00 00 00 00 00 00 00 00 00 00              | ............     |
+---------------------------------------------------------------------+
```

### [` LIEF::dump `](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF4dumpE4spanIK7uint8_tENSt11string_viewENSt11string_viewE6size_t>)

inline std::string LIEF::dump(span&lt;const uint8\_t&gt; data, std::string\_view title = "", std::string\_view prefix = "", size\_t limit = 0)

- [`lief::dump`](<https://lief-rs.s3.fr-par.scw.cloud/doc/latest/lief/fn.dump.html>)
- [`lief::dump_with_limit`](<https://lief-rs.s3.fr-par.scw.cloud/doc/latest/lief/fn.dump_with_limit.html>)

In C++, UTF-16 strings (e.g. PE resource names) can be converted to UTF-8 with:

### [` LIEF::u16tou8 `](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF7u16tou8EPKDs6size_tb>)

[result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;std::string&gt; LIEF::u16tou8(const char16\_t \*buffer, size\_t size, bool remove\_null\_char = false)

Convert a UTF-16 buffer to a UTF-8 string.

If `remove_null_char` is set, the conversion stops at the first null character.

### [` LIEF::u16tou8 `](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF7u16tou8ERKNSt9u16stringEb>)

inline [result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;std::string&gt; LIEF::u16tou8(const std::u16string &amp;string, bool remove\_null\_char = false)

Convert a UTF-16 string to a UTF-8 one (see the `char16_t*` overload).

These functions fail on an unpaired surrogate, while the lossy versions replace it with `U+FFFD`:

### [` LIEF::u16tou8_lossy `](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF13u16tou8_lossyEPKDs6size_tb>)

std::string LIEF::u16tou8\_lossy(const char16\_t \*buffer, size\_t size, bool remove\_null\_char = false)

Convert a UTF-16 buffer to a UTF-8 string, replacing each unpaired surrogate with the replacement character (`U+FFFD`).

### [` LIEF::u16tou8_lossy `](<https://lief.re/doc/latest/api/utilities/index.html#_CPPv4N4LIEF13u16tou8_lossyERKNSt9u16stringEb>)

inline std::string LIEF::u16tou8\_lossy(const std::u16string &amp;string, bool remove\_null\_char = false)

Convert a UTF-16 string to a UTF-8 one, replacing each unpaired surrogate with `U+FFFD`.
