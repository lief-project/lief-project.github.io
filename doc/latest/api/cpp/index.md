---
documentID: "e1bf9750dd3d1fce566257b8893bb4844f89677b8d9bf4e0e73697b33407eb83"
docname: "api/cpp/index"
title: "C++ - LIEF Documentation"
description: "C++ reference documentation for LIEF, including APIs and examples for parsing, inspecting, modifying, and writing executable formats."
canonical: "https://lief.re/doc/latest/api/cpp/index.html"
markdownURL: "https://lief.re/doc/latest/api/cpp/index.md"
documentationVersion: "2.0.0"
documentationChannel: "latest"
language: "en"
contentHash: "6b201929ce684a3a5e8c0a06301ad66108c980423da64456ef915ce1066c6c68"
---

# [C++](<https://lief.re/doc/latest/api/cpp/index.html#cpp-api-ref>)

> **Note**
> 
> You can also find the Doxygen documentation [here](<https://lief.re/doc/latest/doxygen/>)

## [Iterators](<https://lief.re/doc/latest/api/cpp/index.html#iterators>)

### [` TUITERATOR_Tref_iterator `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE>)

template&lt;class T, typename U = typename decay\_t&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator::T")&gt;::value\_type, class ITERATOR\_T = typename decay\_t&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator::T")&gt;::iterator&gt;  
class ref\_iterator

Iterator which returns reference on container’s values.

This class is both an iterator and the range over the whole container: [begin()](<https://lief.re/doc/latest/api/cpp/index.html#classLIEF_1_1ref__iterator_1a25b6c7b2e439c6e565ad45efd0f0bf1e>) and [end()](<https://lief.re/doc/latest/api/cpp/index.html#classLIEF_1_1ref__iterator_1ab04440c41a7fb699078e3d827e0418b6>) return iterators on the first and past-the-end elements, whatever the current position of the iterator.

If `T` is not a reference, the iterator owns the container: copying the iterator copies the container.

IMPORTANT: An iterator that owns its container is not a view since it is not cheap to copy. It models `std::bidirectional_iterator` if the container holds pointers (`U` is a pointer) and `std::input_iterator` otherwise.

Public Types

#### [` iterator_category `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator17iterator_categoryE>)

using iterator\_category = std::bidirectional\_iterator\_tag

#### [` iterator_concept `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator16iterator_conceptE>)

using iterator\_concept = details::iterator\_concept\_t&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator::T"), [U](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator::U"), std::bidirectional\_iterator\_tag&gt;

#### [` value_type `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator10value_typeE>)

using value\_type = std::remove\_cv\_t&lt;std::remove\_pointer\_t&lt;decay\_t&lt;[U](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator::U")&gt;&gt;&gt;

#### [` difference_type `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator15difference_typeE>)

using difference\_type = ptrdiff\_t

#### [` pointer `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator7pointerE>)

using pointer = std::remove\_pointer\_t&lt;[U](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator::U")&gt;\*

#### [` reference `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator9referenceE>)

using reference = std::remove\_pointer\_t&lt;[U](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator::U")&gt;&amp;

#### [` container_type `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator14container_typeE>)

using container\_type = [T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator::T")

#### [` DT_VAL `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator6DT_VALE>)

using DT\_VAL = [U](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator::U")

#### [` DT `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator2DTE>)

using DT = decay\_t&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator::T")&gt;

#### [` ref_t `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator5ref_tE>)

using ref\_t = typename [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator")::[reference](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator9referenceE> "LIEF::ref_iterator::reference")

#### [` pointer_t `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator9pointer_tE>)

using pointer\_t = typename [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator")::[pointer](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator7pointerE> "LIEF::ref_iterator::pointer")

Public Functions

#### [` ref_iterator `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator12ref_iteratorEv>)

ref\_iterator() = default

#### [` ref_iterator `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator12ref_iteratorERK12ref_iterator>)

inline ref\_iterator(const [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator12ref_iteratorERK12ref_iterator> "LIEF::ref_iterator::ref_iterator") &amp;other)

#### [` ref_iterator `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator12ref_iteratorERR12ref_iterator>)

inline ref\_iterator([ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator12ref_iteratorERR12ref_iterator> "LIEF::ref_iterator::ref_iterator") &amp;&amp;other) noexcept

#### [` operator= `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iteratoraSERK12ref_iterator>)

inline [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") &amp;operator=(const [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") &amp;other)

#### [` operator= `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iteratoraSERR12ref_iterator>)

inline [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") &amp;operator=([ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") &amp;&amp;other) noexcept

#### [` T2U2IT2ref_iterator `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0000EN4LIEF12ref_iterator12ref_iteratorERK12ref_iteratorI2T22U23IT2E>)

template&lt;class T2, typename U2, class IT2, typename = std::enable\_if\_t&lt;!std::is\_same\_v&lt;[ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0000EN4LIEF12ref_iterator12ref_iteratorERK12ref_iteratorI2T22U23IT2E> "LIEF::ref_iterator::ref_iterator"), [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0000EN4LIEF12ref_iterator12ref_iteratorERK12ref_iteratorI2T22U23IT2E> "LIEF::ref_iterator::ref_iterator")&lt;[T2](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0000EN4LIEF12ref_iterator12ref_iteratorERK12ref_iteratorI2T22U23IT2E> "LIEF::ref_iterator::ref_iterator::T2"), [U2](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0000EN4LIEF12ref_iterator12ref_iteratorERK12ref_iteratorI2T22U23IT2E> "LIEF::ref_iterator::ref_iterator::U2"), [IT2](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0000EN4LIEF12ref_iterator12ref_iteratorERK12ref_iteratorI2T22U23IT2E> "LIEF::ref_iterator::ref_iterator::IT2")&gt;&gt; &amp;&amp; std::is\_same\_v&lt;decay\_t&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator::T")&gt;, decay\_t&lt;[T2](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0000EN4LIEF12ref_iterator12ref_iteratorERK12ref_iteratorI2T22U23IT2E> "LIEF::ref_iterator::ref_iterator::T2")&gt;&gt;&gt;&gt;  
inline ref\_iterator(const [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0000EN4LIEF12ref_iterator12ref_iteratorERK12ref_iteratorI2T22U23IT2E> "LIEF::ref_iterator::ref_iterator")&lt;[T2](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0000EN4LIEF12ref_iterator12ref_iteratorERK12ref_iteratorI2T22U23IT2E> "LIEF::ref_iterator::ref_iterator::T2"), [U2](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0000EN4LIEF12ref_iterator12ref_iteratorERK12ref_iteratorI2T22U23IT2E> "LIEF::ref_iterator::ref_iterator::U2"), [IT2](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0000EN4LIEF12ref_iterator12ref_iteratorERK12ref_iteratorI2T22U23IT2E> "LIEF::ref_iterator::ref_iterator::IT2")&gt; &amp;other)

#### [` ~ref_iterator `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iteratorD0Ev>)

~ref\_iterator() = default

#### [` ref_iterator `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator12ref_iteratorEN7details15container_arg_tI1TEE>)

inline ref\_iterator(details::container\_arg\_t&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator::T")&gt; container)

#### [` swap `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator4swapER12ref_iterator>)

inline void swap([ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") &amp;other) noexcept

#### [` operator++ `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iteratorppEv>)

inline [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") &amp;operator++()

#### [` operator++ `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iteratorppEi>)

inline [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") operator++(int)

#### [` operator-- `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iteratormmEv>)

inline [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") &amp;operator--()

#### [` operator-- `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iteratormmEi>)

inline [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") operator--(int)

#### [` operator+= `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iteratorpLERKN12ref_iterator15difference_typeE>)

inline [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") &amp;operator+=(const typename [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator")::[difference\_type](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator15difference_typeE> "LIEF::ref_iterator::difference_type") &amp;movement)

#### [` operator-= `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iteratormIERKN12ref_iterator15difference_typeE>)

inline [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") &amp;operator-=(const typename [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator")::[difference\_type](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator15difference_typeE> "LIEF::ref_iterator::difference_type") &amp;movement)

#### [` operator[] `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iteratorixE6size_t>)

inline std::enable\_if\_t&lt;!std::is\_const\_v&lt;[ref\_t](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator5ref_tE> "LIEF::ref_iterator::ref_t")&gt;, remove\_const\_t&lt;[ref\_t](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator5ref_tE> "LIEF::ref_iterator::ref_t")&gt;&gt; operator[](size\_t n)

#### [` operator[] `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12ref_iteratorixE6size_t>)

inline add\_const\_t&lt;[ref\_t](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator5ref_tE> "LIEF::ref_iterator::ref_t")&gt; operator[](size\_t n) const

#### [` operator+ `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12ref_iteratorplEN12ref_iterator15difference_typeE>)

inline [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") operator+(typename [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator")::[difference\_type](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator15difference_typeE> "LIEF::ref_iterator::difference_type") n) const

#### [` operator- `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12ref_iteratormiEN12ref_iterator15difference_typeE>)

inline [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") operator-(typename [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator")::[difference\_type](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator15difference_typeE> "LIEF::ref_iterator::difference_type") n) const

#### [` operator- `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12ref_iteratormiERK12ref_iterator>)

inline [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator")::[difference\_type](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator15difference_typeE> "LIEF::ref_iterator::difference_type") operator-(const [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") &amp;rhs) const

#### [` operator< `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12ref_iteratorltERK12ref_iterator>)

inline bool operator&lt;(const [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") &amp;rhs) const

#### [` operator> `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12ref_iteratorgtERK12ref_iterator>)

inline bool operator&gt;(const [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") &amp;rhs) const

#### [` operator>= `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12ref_iteratorgeERK12ref_iterator>)

inline bool operator&gt;=(const [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") &amp;rhs) const

#### [` operator<= `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12ref_iteratorleERK12ref_iterator>)

inline bool operator&lt;=(const [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") &amp;rhs) const

#### [` begin `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12ref_iterator5beginEv>)

inline [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") begin() const

#### [` cbegin `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12ref_iterator6cbeginEv>)

inline [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") cbegin() const

#### [` end `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12ref_iterator3endEv>)

inline [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") end() const

#### [` cend `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12ref_iterator4cendEv>)

inline [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") cend() const

#### [` is_end `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12ref_iterator6is_endEv>)

inline bool is\_end() const

#### [` operator== `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12ref_iteratoreqERK12ref_iterator>)

inline bool operator==(const [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") &amp;other) const

#### [` operator!= `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12ref_iteratorneERK12ref_iterator>)

inline bool operator!=(const [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator") &amp;other) const

#### [` size `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12ref_iterator4sizeEv>)

inline size\_t size() const

#### [` empty `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12ref_iterator5emptyEv>)

inline bool empty() const

#### [` operator* `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iteratormlEv>)

inline std::enable\_if\_t&lt;!std::is\_const\_v&lt;[ref\_t](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator5ref_tE> "LIEF::ref_iterator::ref_t")&gt;, remove\_const\_t&lt;[ref\_t](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator5ref_tE> "LIEF::ref_iterator::ref_t")&gt;&gt; operator\*()

#### [` operator* `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12ref_iteratormlEv>)

inline add\_const\_t&lt;[ref\_t](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator5ref_tE> "LIEF::ref_iterator::ref_t")&gt; operator\*() const

#### [` operator-> `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iteratorptEv>)

inline std::enable\_if\_t&lt;!std::is\_const\_v&lt;[pointer\_t](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator9pointer_tE> "LIEF::ref_iterator::pointer_t")&gt;, [pointer\_t](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator9pointer_tE> "LIEF::ref_iterator::pointer_t")&gt; operator-&gt;()

#### [` operator-> `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12ref_iteratorptEv>)

inline add\_const\_t&lt;[pointer\_t](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12ref_iterator9pointer_tE> "LIEF::ref_iterator::pointer_t")&gt; operator-&gt;() const

### [` TUCTLIEF::const_ref_iterator `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF18const_ref_iteratorE>)

template&lt;class T, typename U = typename decay\_t&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF18const_ref_iteratorE> "LIEF::const_ref_iterator::T")&gt;::value\_type, class CT = std::add\_const\_t&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF18const_ref_iteratorE> "LIEF::const_ref_iterator::T")&gt;&gt;  
using LIEF::const\_ref\_iterator = [ref\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF12ref_iteratorE> "LIEF::ref_iterator")&lt;[CT](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF18const_ref_iteratorE> "LIEF::const_ref_iterator::CT"), [U](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF18const_ref_iteratorE> "LIEF::const_ref_iterator::U"), typename decay\_t&lt;[CT](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF18const_ref_iteratorE> "LIEF::const_ref_iterator::CT")&gt;::const\_iterator&gt;

Iterator which returns a const ref on container’s values.

### [` TUITERATOR_Tfilter_iterator `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE>)

template&lt;class T, typename U = typename decay\_t&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator::T")&gt;::value\_type, class ITERATOR\_T = typename decay\_t&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator::T")&gt;::iterator&gt;  
class filter\_iterator

Iterator which returns a ref on container’s values given predicates.

Public Types

#### [` iterator_category `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator17iterator_categoryE>)

using iterator\_category = std::forward\_iterator\_tag

#### [` iterator_concept `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator16iterator_conceptE>)

using iterator\_concept = details::iterator\_concept\_t&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator::T"), [U](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator::U"), std::forward\_iterator\_tag&gt;

#### [` value_type `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator10value_typeE>)

using value\_type = std::remove\_cv\_t&lt;std::remove\_pointer\_t&lt;decay\_t&lt;[U](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator::U")&gt;&gt;&gt;

#### [` difference_type `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator15difference_typeE>)

using difference\_type = ptrdiff\_t

#### [` pointer `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator7pointerE>)

using pointer = std::remove\_pointer\_t&lt;[U](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator::U")&gt;\*

#### [` reference `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator9referenceE>)

using reference = std::remove\_pointer\_t&lt;[U](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator::U")&gt;&amp;

#### [` container_type `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator14container_typeE>)

using container\_type = [T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator::T")

#### [` DT_VAL `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator6DT_VALE>)

using DT\_VAL = [U](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator::U")

#### [` DT `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator2DTE>)

using DT = decay\_t&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator::T")&gt;

#### [` ref_t `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator5ref_tE>)

using ref\_t = typename [filter\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator")::[reference](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator9referenceE> "LIEF::filter_iterator::reference")

#### [` pointer_t `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator9pointer_tE>)

using pointer\_t = typename [filter\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator")::[pointer](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator7pointerE> "LIEF::filter_iterator::pointer")

#### [` filter_t `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator8filter_tE>)

using filter\_t = std::function&lt;bool(const typename [DT](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator2DTE> "LIEF::filter_iterator::DT")::value\_type&amp;)&gt;

Public Functions

#### [` filter_iterator `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator15filter_iteratorEv>)

filter\_iterator() = default

Create an iterator that is not associated with a container. It behaves as an empty range.

#### [` filter_iterator `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator15filter_iteratorERK15filter_iterator>)

inline filter\_iterator(const [filter\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator15filter_iteratorERK15filter_iterator> "LIEF::filter_iterator::filter_iterator") &amp;other)

#### [` filter_iterator `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator15filter_iteratorERR15filter_iterator>)

inline filter\_iterator([filter\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator15filter_iteratorERR15filter_iterator> "LIEF::filter_iterator::filter_iterator") &amp;&amp;other) noexcept

#### [` operator= `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iteratoraSERK15filter_iterator>)

inline [filter\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator") &amp;operator=(const [filter\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator") &amp;other)

#### [` operator= `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iteratoraSERR15filter_iterator>)

inline [filter\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator") &amp;operator=([filter\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator") &amp;&amp;other) noexcept

#### [` ~filter_iterator `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iteratorD0Ev>)

~filter\_iterator() = default

#### [` filter_iterator `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator15filter_iteratorEN7details15container_arg_tI1TEE8filter_t>)

inline filter\_iterator(details::container\_arg\_t&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator::T")&gt; container, [filter\_t](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator8filter_tE> "LIEF::filter_iterator::filter_t") filter)

#### [` filter_iterator `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator15filter_iteratorEN7details15container_arg_tI1TEERKNSt6vectorI8filter_tEE>)

inline filter\_iterator(details::container\_arg\_t&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator::T")&gt; container, const std::vector&lt;[filter\_t](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator8filter_tE> "LIEF::filter_iterator::filter_t")&gt; &amp;filters)

#### [` filter_iterator `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator15filter_iteratorEN7details15container_arg_tI1TEE>)

inline filter\_iterator(details::container\_arg\_t&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator::T")&gt; container)

#### [` swap `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator4swapER15filter_iterator>)

inline void swap([filter\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator") &amp;other) noexcept

#### [` def `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator3defE8filter_t>)

inline [filter\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator") &amp;def([filter\_t](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator8filter_tE> "LIEF::filter_iterator::filter_t") func)

#### [` operator++ `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iteratorppEv>)

inline [filter\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator") &amp;operator++()

#### [` operator++ `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iteratorppEi>)

inline [filter\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator") operator++(int)

#### [` begin `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15filter_iterator5beginEv>)

inline [filter\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator") begin() const

#### [` cbegin `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15filter_iterator6cbeginEv>)

inline [filter\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator") cbegin() const

#### [` end `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15filter_iterator3endEv>)

inline [filter\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator") end() const

#### [` cend `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15filter_iterator4cendEv>)

inline [filter\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator") cend() const

#### [` is_end `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15filter_iterator6is_endEv>)

inline bool is\_end() const

#### [` operator* `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iteratormlEv>)

inline std::enable\_if\_t&lt;!std::is\_const\_v&lt;[ref\_t](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator5ref_tE> "LIEF::filter_iterator::ref_t")&gt;, remove\_const\_t&lt;[ref\_t](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator5ref_tE> "LIEF::filter_iterator::ref_t")&gt;&gt; operator\*()

#### [` operator* `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15filter_iteratormlEv>)

inline add\_const\_t&lt;[ref\_t](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator5ref_tE> "LIEF::filter_iterator::ref_t")&gt; operator\*() const

#### [` operator[] `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iteratorixE6size_t>)

inline std::enable\_if\_t&lt;!std::is\_const\_v&lt;[ref\_t](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator5ref_tE> "LIEF::filter_iterator::ref_t")&gt;, remove\_const\_t&lt;[ref\_t](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator5ref_tE> "LIEF::filter_iterator::ref_t")&gt;&gt; operator[](size\_t n)

#### [` operator[] `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15filter_iteratorixE6size_t>)

inline add\_const\_t&lt;[ref\_t](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator5ref_tE> "LIEF::filter_iterator::ref_t")&gt; operator[](size\_t n) const

#### [` operator-> `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iteratorptEv>)

inline std::enable\_if\_t&lt;!std::is\_const\_v&lt;[pointer\_t](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator9pointer_tE> "LIEF::filter_iterator::pointer_t")&gt;, [pointer\_t](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator9pointer_tE> "LIEF::filter_iterator::pointer_t")&gt; operator-&gt;()

#### [` operator-> `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15filter_iteratorptEv>)

inline add\_const\_t&lt;[pointer\_t](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15filter_iterator9pointer_tE> "LIEF::filter_iterator::pointer_t")&gt; operator-&gt;() const

#### [` size `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15filter_iterator4sizeEv>)

inline size\_t size() const

#### [` empty `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15filter_iterator5emptyEv>)

inline bool empty() const

#### [` operator== `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15filter_iteratoreqERK15filter_iterator>)

inline bool operator==(const [filter\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator") &amp;other) const

#### [` operator!= `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15filter_iteratorneERK15filter_iterator>)

inline bool operator!=(const [filter\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator") &amp;other) const

### [` TUCTLIEF::const_filter_iterator `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF21const_filter_iteratorE>)

template&lt;class T, typename U = typename decay\_t&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF21const_filter_iteratorE> "LIEF::const_filter_iterator::T")&gt;::value\_type, class CT = std::add\_const\_t&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF21const_filter_iteratorE> "LIEF::const_filter_iterator::T")&gt;&gt;  
using LIEF::const\_filter\_iterator = [filter\_iterator](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF15filter_iteratorE> "LIEF::filter_iterator")&lt;[CT](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF21const_filter_iteratorE> "LIEF::const_filter_iterator::CT"), [U](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF21const_filter_iteratorE> "LIEF::const_filter_iterator::U"), typename decay\_t&lt;[CT](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I000EN4LIEF21const_filter_iteratorE> "LIEF::const_filter_iterator::CT")&gt;::const\_iterator&gt;

Iterator which returns a const ref on container’s values given predicates.

### [` IteratorTiterator_range `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF14iterator_rangeE>)

template&lt;typename IteratorT&gt;  
class iterator\_range

Public Types

#### [` IteratorTy `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF14iterator_range10IteratorTyE>)

using IteratorTy = [IteratorT](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF14iterator_rangeE> "LIEF::iterator_range::IteratorT")

#### [` IteratorDecayTy `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF14iterator_range15IteratorDecayTyE>)

using IteratorDecayTy = std::decay\_t&lt;[IteratorT](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF14iterator_rangeE> "LIEF::iterator_range::IteratorT")&gt;

Public Functions

#### [` Titerator_range `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF14iterator_range14iterator_rangeERR1TRR1T>)

template&lt;class T&gt;  
inline iterator\_range([T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF14iterator_range14iterator_rangeERR1TRR1T> "LIEF::iterator_range::iterator_range::T") &amp;&amp;it\_begin, [T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF14iterator_range14iterator_rangeERR1TRR1T> "LIEF::iterator_range::iterator_range::T") &amp;&amp;it\_end)

#### [` begin `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF14iterator_range5beginEv>)

inline [IteratorT](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF14iterator_rangeE> "LIEF::iterator_range::IteratorT") begin() const

#### [` end `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF14iterator_range3endEv>)

inline [IteratorT](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF14iterator_rangeE> "LIEF::iterator_range::IteratorT") end() const

#### [` empty `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF14iterator_range5emptyEv>)

inline bool empty() const

#### [` at `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF14iterator_range2atEN15IteratorDecayTy15difference_typeE>)

inline [ReferenceProxy](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF14iterator_range14ReferenceProxyE> "LIEF::iterator_range::ReferenceProxy") at(typename [IteratorDecayTy](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF14iterator_range15IteratorDecayTyE> "LIEF::iterator_range::IteratorDecayTy")::difference\_type pos) const

#### [` operator[] `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF14iterator_rangeixEN15IteratorDecayTy15difference_typeE>)

inline [ReferenceProxy](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF14iterator_range14ReferenceProxyE> "LIEF::iterator_range::ReferenceProxy") operator[](typename [IteratorDecayTy](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF14iterator_range15IteratorDecayTyE> "LIEF::iterator_range::IteratorDecayTy")::difference\_type pos) const

#### [` size `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF14iterator_range4sizeEv>)

inline std::ptrdiff\_t size() const

#### [` ReferenceProxy `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF14iterator_range14ReferenceProxyE>)

class ReferenceProxy

Public Types

##### [` reference `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF14iterator_range14ReferenceProxy9referenceE>)

using reference = decltype(\*std::declval&lt;const [IteratorDecayTy](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF14iterator_range15IteratorDecayTyE> "LIEF::iterator_range::IteratorDecayTy")&amp;&gt;())

Public Functions

##### [` operator reference `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF14iterator_range14ReferenceProxycv9referenceEv>)

inline operator [reference](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF14iterator_range14ReferenceProxy9referenceE> "LIEF::iterator_range::ReferenceProxy::reference")() const

##### [` Itoperator-> `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0ENK4LIEF14iterator_range14ReferenceProxyptEDTaddeclNSt7declvalIRK2ItEEEEv>)

template&lt;class It = [IteratorDecayTy](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF14iterator_range15IteratorDecayTyE> "LIEF::iterator_range::IteratorDecayTy")&gt;  
inline decltype(&amp;\*std::declval&lt;const [It](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0ENK4LIEF14iterator_range14ReferenceProxyptEDTaddeclNSt7declvalIRK2ItEEEEv> "LIEF::iterator_range::ReferenceProxy::operator->::It")&amp;&gt;()) operator-&gt;() const

## [BinaryStream](<https://lief.re/doc/latest/api/cpp/index.html#binarystream>)

### [` BinaryStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStreamE>)

class BinaryStream

Class that is used to a read stream of data from different sources.

Subclassed by [LIEF::DumpStream](<https://lief.re/doc/latest/api/cpp/index.html#classLIEF_1_1DumpStream>), [LIEF::FileStream](<https://lief.re/doc/latest/api/cpp/index.html#classLIEF_1_1FileStream>), [LIEF::MemoryStream](<https://lief.re/doc/latest/api/cpp/index.html#classLIEF_1_1MemoryStream>), [LIEF::SpanStream](<https://lief.re/doc/latest/api/cpp/index.html#classLIEF_1_1SpanStream>), [LIEF::VectorStream](<https://lief.re/doc/latest/api/cpp/index.html#classLIEF_1_1VectorStream>)

Public Types

#### [` STREAM_TYPE `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStream11STREAM_TYPEE>)

enum class STREAM\_TYPE

*Values:*

##### [` UNKNOWN `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStream11STREAM_TYPE7UNKNOWNE>)

enumerator UNKNOWN = 0

##### [` VECTOR `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStream11STREAM_TYPE6VECTORE>)

enumerator VECTOR

##### [` MEMORY `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStream11STREAM_TYPE6MEMORYE>)

enumerator MEMORY

##### [` SPAN `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStream11STREAM_TYPE4SPANE>)

enumerator SPAN

##### [` FILE `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStream11STREAM_TYPE4FILEE>)

enumerator FILE

##### [` DUMP `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStream11STREAM_TYPE4DUMPE>)

enumerator DUMP

##### [` ELF_DATA_HANDLER `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStream11STREAM_TYPE16ELF_DATA_HANDLERE>)

enumerator ELF\_DATA\_HANDLER

Public Functions

#### [` BinaryStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStream12BinaryStreamE11STREAM_TYPE>)

inline BinaryStream([STREAM\_TYPE](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStream11STREAM_TYPEE> "LIEF::BinaryStream::STREAM_TYPE") type)

#### [` ~BinaryStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStreamD0Ev>)

virtual ~BinaryStream() = default

#### [` size `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream4sizeEv>)

virtual uint64\_t size() const = 0

#### [` type `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream4typeEv>)

inline [STREAM\_TYPE](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStream11STREAM_TYPEE> "LIEF::BinaryStream::STREAM_TYPE") type() const

#### [` is_memory_stream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream16is_memory_streamEv>)

inline bool is\_memory\_stream() const

#### [` is_dump_stream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream14is_dump_streamEv>)

inline bool is\_dump\_stream() const

#### [` is_memory_view `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream14is_memory_viewEv>)

inline bool is\_memory\_view() const

#### [` skip_uleb128 `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream12skip_uleb128Ev>)

inline const [BinaryStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStreamE> "LIEF::BinaryStream") &amp;skip\_uleb128() const

#### [` skip_sleb128 `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream12skip_sleb128Ev>)

inline const [BinaryStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStreamE> "LIEF::BinaryStream") &amp;skip\_sleb128() const

#### [` read_uleb128 `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream12read_uleb128EP6size_t>)

[result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;uint64\_t&gt; read\_uleb128(size\_t \*size = nullptr) const

#### [` read_sleb128 `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream12read_sleb128EP6size_t>)

[result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;uint64\_t&gt; read\_sleb128(size\_t \*size = nullptr) const

#### [` read_dwarf_encoded `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream18read_dwarf_encodedE7uint8_t>)

[result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;int64\_t&gt; read\_dwarf\_encoded(uint8\_t encoding) const

#### [` read_string `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream11read_stringE6size_t>)

[result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;std::string&gt; read\_string(size\_t maxsize = ~size\_t{0}) const

#### [` peek_string `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream11peek_stringE6size_t>)

[result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;std::string&gt; peek\_string(size\_t maxsize = ~size\_t{0}) const

#### [` peek_string_at `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream14peek_string_atE6size_t6size_t>)

[result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;std::string&gt; peek\_string\_at(size\_t offset, size\_t maxsize = ~size\_t{0}) const

#### [` read_u16string `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream14read_u16stringEv>)

[result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;std::u16string&gt; read\_u16string() const

#### [` peek_u16string `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream14peek_u16stringEv>)

[result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;std::u16string&gt; peek\_u16string() const

#### [` read_mutf8 `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream10read_mutf8E6size_t>)

[result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;std::string&gt; read\_mutf8(size\_t maxsize = ~size\_t{0}) const

#### [` read_u16string `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream14read_u16stringE6size_t>)

[result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;std::u16string&gt; read\_u16string(size\_t length) const

#### [` peek_u16string `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream14peek_u16stringE6size_t>)

[result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;std::u16string&gt; peek\_u16string(size\_t length) const

#### [` peek_u16string_at `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream17peek_u16string_atE6size_t6size_t>)

[result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;std::u16string&gt; peek\_u16string\_at(size\_t offset, size\_t length) const

#### [` peek_data `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStream9peek_dataERNSt6vectorI7uint8_tEE8uint64_t8uint64_t8uint64_t>)

inline virtual [ok\_error\_t](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4N4LIEF10ok_error_tE> "LIEF::ok_error_t") peek\_data(std::vector&lt;uint8\_t&gt; &amp;container, uint64\_t offset, uint64\_t size, uint64\_t virtual\_address = 0)

#### [` read_data `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStream9read_dataERNSt6vectorI7uint8_tEE8uint64_t>)

inline virtual [ok\_error\_t](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4N4LIEF10ok_error_tE> "LIEF::ok_error_t") read\_data(std::vector&lt;uint8\_t&gt; &amp;container, uint64\_t size)

#### [` read_data `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStream9read_dataERNSt6vectorI7uint8_tEE>)

inline [ok\_error\_t](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4N4LIEF10ok_error_tE> "LIEF::ok_error_t") read\_data(std::vector&lt;uint8\_t&gt; &amp;container)

#### [` Tread_objects `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF12BinaryStream12read_objectsE10ok_error_tRNSt6vectorI1TEE8uint64_t>)

template&lt;class T&gt;  
inline [ok\_error\_t](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4N4LIEF10ok_error_tE> "LIEF::ok_error_t") read\_objects(std::vector&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF12BinaryStream12read_objectsE10ok_error_tRNSt6vectorI1TEE8uint64_t> "LIEF::BinaryStream::read_objects::T")&gt; &amp;container, uint64\_t count)

#### [` Tpeek_objects `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF12BinaryStream12peek_objectsE10ok_error_tRNSt6vectorI1TEE8uint64_t>)

template&lt;class T&gt;  
inline [ok\_error\_t](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4N4LIEF10ok_error_tE> "LIEF::ok_error_t") peek\_objects(std::vector&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF12BinaryStream12peek_objectsE10ok_error_tRNSt6vectorI1TEE8uint64_t> "LIEF::BinaryStream::peek_objects::T")&gt; &amp;container, uint64\_t count)

#### [` Tpeek_objects_at `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF12BinaryStream15peek_objects_atE10ok_error_t8uint64_tRNSt6vectorI1TEE8uint64_t>)

template&lt;class T&gt;  
inline [ok\_error\_t](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4N4LIEF10ok_error_tE> "LIEF::ok_error_t") peek\_objects\_at(uint64\_t offset, std::vector&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF12BinaryStream15peek_objects_atE10ok_error_t8uint64_tRNSt6vectorI1TEE8uint64_t> "LIEF::BinaryStream::peek_objects_at::T")&gt; &amp;container, uint64\_t count)

#### [` setpos `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream6setposE6size_t>)

inline void setpos(size\_t pos) const

#### [` increment_pos `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream13increment_posE6size_t>)

inline const [BinaryStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStreamE> "LIEF::BinaryStream") &amp;increment\_pos(size\_t value) const

#### [` decrement_pos `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream13decrement_posE6size_t>)

inline void decrement\_pos(size\_t value) const

#### [` pos `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream3posEv>)

inline size\_t pos() const

#### [` is_valid `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream8is_validEv>)

inline bool is\_valid() const

#### [` operator bool `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStreamcvbEv>)

inline operator bool() const

#### [` Tread_array `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0ENK4LIEF12BinaryStream10read_arrayEPK1T6size_t>)

template&lt;class T&gt;  
const [T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0ENK4LIEF12BinaryStream10read_arrayEPK1T6size_t> "LIEF::BinaryStream::read_array::T") \*read\_array(size\_t size) const

#### [` TNpeek_array `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0_6size_tENK4LIEF12BinaryStream10peek_arrayE10ok_error_tRNSt5arrayI1T1NEE>)

template&lt;class T, size\_t N&gt;  
inline [ok\_error\_t](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4N4LIEF10ok_error_tE> "LIEF::ok_error_t") peek\_array(std::array&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0_6size_tENK4LIEF12BinaryStream10peek_arrayE10ok_error_tRNSt5arrayI1T1NEE> "LIEF::BinaryStream::peek_array::T"), [N](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0_6size_tENK4LIEF12BinaryStream10peek_arrayE10ok_error_tRNSt5arrayI1T1NEE> "LIEF::BinaryStream::peek_array::N")&gt; &amp;dst) const

#### [` TNread_array `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0_6size_tENK4LIEF12BinaryStream10read_arrayE10ok_error_tRNSt5arrayI1T1NEE>)

template&lt;class T, size\_t N&gt;  
inline [ok\_error\_t](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4N4LIEF10ok_error_tE> "LIEF::ok_error_t") read\_array(std::array&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0_6size_tENK4LIEF12BinaryStream10read_arrayE10ok_error_tRNSt5arrayI1T1NEE> "LIEF::BinaryStream::read_array::T"), [N](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0_6size_tENK4LIEF12BinaryStream10read_arrayE10ok_error_tRNSt5arrayI1T1NEE> "LIEF::BinaryStream::read_array::N")&gt; &amp;dst) const

#### [` Tpeek `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0ENK4LIEF12BinaryStream4peekE6resultI1TEv>)

template&lt;class T&gt;  
[result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0ENK4LIEF12BinaryStream4peekE6resultI1TEv> "LIEF::BinaryStream::peek::T")&gt; peek() const

#### [` Tpeek `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0ENK4LIEF12BinaryStream4peekE6resultI1TE6size_t>)

template&lt;class T&gt;  
[result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0ENK4LIEF12BinaryStream4peekE6resultI1TE6size_t> "LIEF::BinaryStream::peek::T")&gt; peek(size\_t offset) const

#### [` Tpeek_array `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0ENK4LIEF12BinaryStream10peek_arrayEPK1T6size_t>)

template&lt;class T&gt;  
const [T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0ENK4LIEF12BinaryStream10peek_arrayEPK1T6size_t> "LIEF::BinaryStream::peek_array::T") \*peek\_array(size\_t size) const

#### [` Tpeek_array `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0ENK4LIEF12BinaryStream10peek_arrayEPK1T6size_t6size_t>)

template&lt;class T&gt;  
const [T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0ENK4LIEF12BinaryStream10peek_arrayEPK1T6size_t6size_t> "LIEF::BinaryStream::peek_array::T") \*peek\_array(size\_t offset, size\_t size) const

#### [` Tread `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0ENK4LIEF12BinaryStream4readE6resultI1TEv>)

template&lt;class T&gt;  
[result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0ENK4LIEF12BinaryStream4readE6resultI1TEv> "LIEF::BinaryStream::read::T")&gt; read() const

#### [` Tskip `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0ENK4LIEF12BinaryStream4skipERK12BinaryStreamv>)

template&lt;class T&gt;  
inline const [BinaryStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStreamE> "LIEF::BinaryStream") &amp;skip() const

#### [` Tcan_read `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0ENK4LIEF12BinaryStream8can_readEbv>)

template&lt;typename T&gt;  
bool can\_read() const

#### [` Tcan_read `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0ENK4LIEF12BinaryStream8can_readEb6size_t>)

template&lt;typename T&gt;  
bool can\_read(size\_t offset) const

#### [` can_read `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream8can_readE7int64_t7int64_t>)

inline bool can\_read(int64\_t offset, int64\_t size) const

#### [` align `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream5alignE6size_t>)

size\_t align(size\_t align\_on) const

#### [` set_endian_swap `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStream15set_endian_swapEb>)

inline void set\_endian\_swap(bool swap)

#### [` should_swap `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream11should_swapEv>)

inline bool should\_swap() const

#### [` p `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream1pEv>)

inline virtual const uint8\_t \*p() const

#### [` start `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStream5startEv>)

inline virtual uint8\_t \*start()

#### [` p `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStream1pEv>)

inline virtual uint8\_t \*p()

#### [` end `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStream3endEv>)

inline virtual uint8\_t \*end()

#### [` start `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream5startEv>)

inline virtual const uint8\_t \*start() const

#### [` end `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream3endEv>)

inline virtual const uint8\_t \*end() const

#### [` read_at `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream7read_atE8uint64_t8uint64_t8uint64_t>)

virtual [result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;const void\*&gt; read\_at(uint64\_t offset, uint64\_t size, uint64\_t virtual\_address = 0) const = 0

#### [` peek_in `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12BinaryStream7peek_inEPv8uint64_t8uint64_t8uint64_t>)

inline virtual [ok\_error\_t](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4N4LIEF10ok_error_tE> "LIEF::ok_error_t") peek\_in(void \*dst, uint64\_t offset, uint64\_t size, uint64\_t virtual\_address = 0) const

#### [` Tcast `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0ENK4LIEF12BinaryStream4castEPK1Tv>)

template&lt;class T&gt;  
inline const [T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0ENK4LIEF12BinaryStream4castEPK1Tv> "LIEF::BinaryStream::cast::T") \*cast() const

#### [` Tcast `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF12BinaryStream4castEP1Tv>)

template&lt;class T&gt;  
inline [T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF12BinaryStream4castEP1Tv> "LIEF::BinaryStream::cast::T") \*cast()

#### [` bind_binary `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStream11bind_binaryER6Binary>)

inline virtual bool bind\_binary([Binary](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#_CPPv4N4LIEF6BinaryE> "LIEF::Binary")&amp;)

Public Static Functions

#### [` Tis_all_zero `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF12BinaryStream11is_all_zeroEbRK1T>)

template&lt;class T&gt;  
static inline bool is\_all\_zero(const [T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF12BinaryStream11is_all_zeroEbRK1T> "LIEF::BinaryStream::is_all_zero::T") &amp;buffer)

Friends

**friend class ASN1Reader**

### [` FileStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10FileStreamE>)

class FileStream : public LIEF::[BinaryStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStreamE> "LIEF::BinaryStream")

Stream interface over a `std::ifstream`.

Public Functions

#### [` FileStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10FileStream10FileStreamENSt8ifstreamE8uint64_t>)

inline FileStream(std::ifstream fs, uint64\_t size)

#### [` FileStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10FileStream10FileStreamEv>)

FileStream() = delete

#### [` FileStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10FileStream10FileStreamERK10FileStream>)

FileStream(const [FileStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10FileStream10FileStreamERK10FileStream> "LIEF::FileStream::FileStream")&amp;) = delete

#### [` operator= `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10FileStreamaSERK10FileStream>)

[FileStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10FileStreamE> "LIEF::FileStream") &amp;operator=(const [FileStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10FileStreamE> "LIEF::FileStream")&amp;) = delete

#### [` FileStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10FileStream10FileStreamERR10FileStream>)

FileStream([FileStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10FileStream10FileStreamERR10FileStream> "LIEF::FileStream::FileStream") &amp;&amp;other) noexcept = default

#### [` operator= `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10FileStreamaSERR10FileStream>)

[FileStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10FileStreamE> "LIEF::FileStream") &amp;operator=([FileStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10FileStreamE> "LIEF::FileStream") &amp;&amp;other) noexcept = default

#### [` size `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF10FileStream4sizeEv>)

inline virtual uint64\_t size() const override

#### [` content `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF10FileStream7contentEv>)

std::vector&lt;uint8\_t&gt; content() const

#### [` ~FileStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10FileStreamD0Ev>)

~FileStream() override = default

#### [` peek_in `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF10FileStream7peek_inEPv8uint64_t8uint64_t8uint64_t>)

inline virtual [ok\_error\_t](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4N4LIEF10ok_error_tE> "LIEF::ok_error_t") peek\_in(void \*dst, uint64\_t offset, uint64\_t size, uint64\_t = 0) const override

#### [` read_at `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF10FileStream7read_atE8uint64_t8uint64_t8uint64_t>)

inline virtual [result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;const void\*&gt; read\_at(uint64\_t, uint64\_t, uint64\_t) const override

Public Static Functions

#### [` from_file `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10FileStream9from_fileENSt11string_viewE>)

static [result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;[FileStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10FileStreamE> "LIEF::FileStream")&gt; from\_file(std::string\_view file)

#### [` classof `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10FileStream7classofERK12BinaryStream>)

static inline bool classof(const [BinaryStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStreamE> "LIEF::BinaryStream") &amp;stream)

### [` SpanStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStreamE>)

class SpanStream : public LIEF::[BinaryStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStreamE> "LIEF::BinaryStream")

Public Functions

#### [` SpanStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStream10SpanStreamE4spanIK7uint8_tE>)

inline SpanStream(span&lt;const uint8\_t&gt; data)

#### [` SpanStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStream10SpanStreamE4spanI7uint8_tE>)

inline SpanStream(span&lt;uint8\_t&gt; data)

#### [` SpanStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStream10SpanStreamEPK7uint8_t6size_t>)

inline SpanStream(const uint8\_t \*p, size\_t size)

#### [` SpanStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStream10SpanStreamERKNSt6vectorI7uint8_tEE>)

inline SpanStream(const std::vector&lt;uint8\_t&gt; &amp;data)

#### [` clone `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF10SpanStream5cloneEv>)

inline std::unique\_ptr&lt;[SpanStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStreamE> "LIEF::SpanStream")&gt; clone() const

#### [` SpanStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStream10SpanStreamEv>)

SpanStream() = delete

#### [` SpanStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStream10SpanStreamERK10SpanStream>)

SpanStream(const [SpanStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStream10SpanStreamERK10SpanStream> "LIEF::SpanStream::SpanStream") &amp;other) = default

#### [` operator= `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStreamaSERK10SpanStream>)

[SpanStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStreamE> "LIEF::SpanStream") &amp;operator=(const [SpanStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStreamE> "LIEF::SpanStream") &amp;other) = default

#### [` SpanStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStream10SpanStreamERR10SpanStream>)

SpanStream([SpanStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStream10SpanStreamERR10SpanStream> "LIEF::SpanStream::SpanStream") &amp;&amp;other) noexcept = default

#### [` operator= `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStreamaSERR10SpanStream>)

[SpanStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStreamE> "LIEF::SpanStream") &amp;operator=([SpanStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStreamE> "LIEF::SpanStream") &amp;&amp;other) noexcept = default

#### [` size `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF10SpanStream4sizeEv>)

inline virtual uint64\_t size() const override

#### [` p `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF10SpanStream1pEv>)

inline virtual const uint8\_t \*p() const override

#### [` start `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF10SpanStream5startEv>)

inline virtual const uint8\_t \*start() const override

#### [` end `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF10SpanStream3endEv>)

inline virtual const uint8\_t \*end() const override

#### [` content `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF10SpanStream7contentEv>)

inline std::vector&lt;uint8\_t&gt; content() const

#### [` slice `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF10SpanStream5sliceE6size_t6size_t>)

inline [result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;[SpanStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStreamE> "LIEF::SpanStream")&gt; slice(size\_t offset, size\_t size) const

#### [` slice `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF10SpanStream5sliceE6size_t>)

inline [result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;[SpanStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStreamE> "LIEF::SpanStream")&gt; slice(size\_t offset) const

#### [` read_slice `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF10SpanStream10read_sliceE6size_t>)

inline [SpanStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStreamE> "LIEF::SpanStream") read\_slice(size\_t maxsize) const

#### [` to_vector `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF10SpanStream9to_vectorEv>)

std::unique\_ptr&lt;[VectorStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12VectorStreamE> "LIEF::VectorStream")&gt; to\_vector() const

#### [` ~SpanStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStreamD0Ev>)

~SpanStream() override = default

#### [` end `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStream3endEv>)

inline virtual uint8\_t \*end()

#### [` p `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStream1pEv>)

inline virtual uint8\_t \*p()

#### [` start `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStream5startEv>)

inline virtual uint8\_t \*start()

Public Static Functions

#### [` from_vector `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStream11from_vectorERKNSt6vectorI7uint8_tEE>)

static inline [result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;[SpanStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStreamE> "LIEF::SpanStream")&gt; from\_vector(const std::vector&lt;uint8\_t&gt; &amp;data)

#### [` Nfrom_array `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I_6size_tEN4LIEF10SpanStream10from_arrayE6resultI10SpanStreamERKNSt5arrayI7uint8_t1NEE>)

template&lt;size\_t N&gt;  
static inline [result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;[SpanStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStreamE> "LIEF::SpanStream")&gt; from\_array(const std::array&lt;uint8\_t, [N](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I_6size_tEN4LIEF10SpanStream10from_arrayE6resultI10SpanStreamERKNSt5arrayI7uint8_t1NEE> "LIEF::SpanStream::from_array::N")&gt; &amp;data)

#### [` classof `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStream7classofERK12BinaryStream>)

static inline bool classof(const [BinaryStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStreamE> "LIEF::BinaryStream") &amp;stream)

### [` VectorStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12VectorStreamE>)

class VectorStream : public LIEF::[BinaryStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStreamE> "LIEF::BinaryStream")

Public Functions

#### [` VectorStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12VectorStream12VectorStreamENSt6vectorI7uint8_tEE>)

inline VectorStream(std::vector&lt;uint8\_t&gt; data)

#### [` VectorStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12VectorStream12VectorStreamEv>)

VectorStream() = delete

#### [` VectorStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12VectorStream12VectorStreamERK12VectorStream>)

VectorStream(const [VectorStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12VectorStream12VectorStreamERK12VectorStream> "LIEF::VectorStream::VectorStream")&amp;) = delete

#### [` operator= `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12VectorStreamaSERK12VectorStream>)

[VectorStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12VectorStreamE> "LIEF::VectorStream") &amp;operator=(const [VectorStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12VectorStreamE> "LIEF::VectorStream")&amp;) = delete

#### [` VectorStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12VectorStream12VectorStreamERR12VectorStream>)

VectorStream([VectorStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12VectorStream12VectorStreamERR12VectorStream> "LIEF::VectorStream::VectorStream") &amp;&amp;other) noexcept = default

#### [` operator= `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12VectorStreamaSERR12VectorStream>)

[VectorStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12VectorStreamE> "LIEF::VectorStream") &amp;operator=([VectorStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12VectorStreamE> "LIEF::VectorStream") &amp;&amp;other) noexcept = default

#### [` size `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12VectorStream4sizeEv>)

inline virtual uint64\_t size() const override

#### [` content `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12VectorStream7contentEv>)

inline const std::vector&lt;uint8\_t&gt; &amp;content() const

#### [` move_content `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12VectorStream12move_contentEv>)

inline std::vector&lt;uint8\_t&gt; &amp;&amp;move\_content()

#### [` p `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12VectorStream1pEv>)

inline virtual const uint8\_t \*p() const override

#### [` start `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12VectorStream5startEv>)

inline virtual const uint8\_t \*start() const override

#### [` end `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12VectorStream3endEv>)

inline virtual const uint8\_t \*end() const override

#### [` slice `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12VectorStream5sliceE8uint32_t6size_t>)

std::unique\_ptr&lt;[SpanStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStreamE> "LIEF::SpanStream")&gt; slice(uint32\_t offset, size\_t size) const

#### [` slice `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12VectorStream5sliceE8uint32_t>)

std::unique\_ptr&lt;[SpanStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10SpanStreamE> "LIEF::SpanStream")&gt; slice(uint32\_t offset) const

#### [` end `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12VectorStream3endEv>)

inline virtual uint8\_t \*end()

#### [` p `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12VectorStream1pEv>)

inline virtual uint8\_t \*p()

#### [` start `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12VectorStream5startEv>)

inline virtual uint8\_t \*start()

Public Static Functions

#### [` from_file `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12VectorStream9from_fileENSt11string_viewE>)

static [result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;[VectorStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12VectorStreamE> "LIEF::VectorStream")&gt; from\_file(std::string\_view file)

#### [` classof `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12VectorStream7classofERK12BinaryStream>)

static inline bool classof(const [BinaryStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStreamE> "LIEF::BinaryStream") &amp;stream)

### [` MemoryStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12MemoryStreamE>)

class MemoryStream : public LIEF::[BinaryStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStreamE> "LIEF::BinaryStream")

Public Functions

#### [` MemoryStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12MemoryStream12MemoryStreamEv>)

MemoryStream() = delete

#### [` MemoryStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12MemoryStream12MemoryStreamE9uintptr_t>)

MemoryStream(uintptr\_t base\_address)

#### [` MemoryStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12MemoryStream12MemoryStreamE9uintptr_t8uint64_t>)

inline MemoryStream(uintptr\_t base\_address, uint64\_t size)

#### [` MemoryStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12MemoryStream12MemoryStreamERK12MemoryStream>)

MemoryStream(const [MemoryStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12MemoryStream12MemoryStreamERK12MemoryStream> "LIEF::MemoryStream::MemoryStream")&amp;) = delete

#### [` operator= `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12MemoryStreamaSERK12MemoryStream>)

[MemoryStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12MemoryStreamE> "LIEF::MemoryStream") &amp;operator=(const [MemoryStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12MemoryStreamE> "LIEF::MemoryStream")&amp;) = delete

#### [` MemoryStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12MemoryStream12MemoryStreamERR12MemoryStream>)

MemoryStream([MemoryStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12MemoryStream12MemoryStreamERR12MemoryStream> "LIEF::MemoryStream::MemoryStream")&amp;&amp;) noexcept = default

#### [` operator= `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12MemoryStreamaSERR12MemoryStream>)

[MemoryStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12MemoryStreamE> "LIEF::MemoryStream") &amp;operator=([MemoryStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12MemoryStreamE> "LIEF::MemoryStream")&amp;&amp;) noexcept = default

#### [` base_address `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12MemoryStream12base_addressEv>)

inline uintptr\_t base\_address() const

#### [` p `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12MemoryStream1pEv>)

inline virtual const uint8\_t \*p() const override

#### [` start `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12MemoryStream5startEv>)

inline virtual const uint8\_t \*start() const override

#### [` end `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12MemoryStream3endEv>)

inline virtual const uint8\_t \*end() const override

#### [` binary `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12MemoryStream6binaryEv>)

inline [Binary](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#_CPPv4N4LIEF6BinaryE> "LIEF::Binary") \*binary()

#### [` size `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF12MemoryStream4sizeEv>)

inline virtual uint64\_t size() const override

#### [` bind_binary `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12MemoryStream11bind_binaryER6Binary>)

inline virtual bool bind\_binary([Binary](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#_CPPv4N4LIEF6BinaryE> "LIEF::Binary") &amp;bin) override

#### [` ~MemoryStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12MemoryStreamD0Ev>)

~MemoryStream() override = default

#### [` end `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12MemoryStream3endEv>)

inline virtual uint8\_t \*end()

#### [` p `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12MemoryStream1pEv>)

inline virtual uint8\_t \*p()

#### [` start `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12MemoryStream5startEv>)

inline virtual uint8\_t \*start()

Public Static Functions

#### [` classof `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12MemoryStream7classofERK12BinaryStream>)

static inline bool classof(const [BinaryStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStreamE> "LIEF::BinaryStream") &amp;stream)

### [` DumpStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10DumpStreamE>)

class DumpStream : public LIEF::[BinaryStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStreamE> "LIEF::BinaryStream")

This stream interface provides facilities to parse a dumped binary.

A dump is a contiguous capture of a process memory that starts at a given base address. This stream owns (or weakly references) another [BinaryStream](<https://lief.re/doc/latest/api/cpp/index.html#classLIEF_1_1BinaryStream>) that holds the raw dump and translates file offsets into dump offsets according to this base address and the binary layout.

Public Functions

#### [` DumpStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10DumpStream10DumpStreamEv>)

DumpStream() = delete

#### [` DumpStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10DumpStream10DumpStreamE9uintptr_tR12BinaryStream>)

inline DumpStream(uintptr\_t base\_address, [BinaryStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStreamE> "LIEF::BinaryStream") &amp;ref)

#### [` DumpStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10DumpStream10DumpStreamE9uintptr_tNSt10unique_ptrI12BinaryStreamEE>)

inline DumpStream(uintptr\_t base\_address, std::unique\_ptr&lt;[BinaryStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStreamE> "LIEF::BinaryStream")&gt; owned)

#### [` DumpStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10DumpStream10DumpStreamERK10DumpStream>)

DumpStream(const [DumpStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10DumpStream10DumpStreamERK10DumpStream> "LIEF::DumpStream::DumpStream")&amp;) = delete

#### [` operator= `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10DumpStreamaSERK10DumpStream>)

[DumpStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10DumpStreamE> "LIEF::DumpStream") &amp;operator=(const [DumpStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10DumpStreamE> "LIEF::DumpStream")&amp;) = delete

#### [` DumpStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10DumpStream10DumpStreamERR10DumpStream>)

DumpStream([DumpStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10DumpStream10DumpStreamERR10DumpStream> "LIEF::DumpStream::DumpStream")&amp;&amp;) noexcept = default

#### [` operator= `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10DumpStreamaSERR10DumpStream>)

[DumpStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10DumpStreamE> "LIEF::DumpStream") &amp;operator=([DumpStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10DumpStreamE> "LIEF::DumpStream")&amp;&amp;) noexcept = default

#### [` base_address `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF10DumpStream12base_addressEv>)

inline uintptr\_t base\_address() const

#### [` binary `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10DumpStream6binaryEv>)

inline [Binary](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#_CPPv4N4LIEF6BinaryE> "LIEF::Binary") \*binary()

#### [` size `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF10DumpStream4sizeEv>)

inline virtual uint64\_t size() const override

#### [` bind_binary `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10DumpStream11bind_binaryER6Binary>)

inline virtual bool bind\_binary([Binary](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#_CPPv4N4LIEF6BinaryE> "LIEF::Binary") &amp;bin) override

#### [` content `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF10DumpStream7contentEv>)

std::vector&lt;uint8\_t&gt; content() const

#### [` read_at `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF10DumpStream7read_atE8uint64_t8uint64_t8uint64_t>)

inline virtual [result](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4I0EN4LIEF6resultE> "LIEF::result")&lt;const void\*&gt; read\_at(uint64\_t, uint64\_t, uint64\_t = 0) const override

#### [` peek_in `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF10DumpStream7peek_inEPv8uint64_t8uint64_t8uint64_t>)

virtual [ok\_error\_t](<https://lief.re/doc/latest/api/error_handling/index.html#_CPPv4N4LIEF10ok_error_tE> "LIEF::ok_error_t") peek\_in(void \*dst, uint64\_t offset, uint64\_t size, uint64\_t virtual\_address = 0) const override

#### [` ~DumpStream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10DumpStreamD0Ev>)

~DumpStream() override = default

Public Static Functions

#### [` classof `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF10DumpStream7classofERK12BinaryStream>)

static inline bool classof(const [BinaryStream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF12BinaryStreamE> "LIEF::BinaryStream") &amp;stream)

## [Output Stream](<https://lief.re/doc/latest/api/cpp/index.html#output-stream>)

### [` vector_iostream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE>)

class vector\_iostream

Public Types

#### [` RELOC_OP `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream8RELOC_OPE>)

enum class RELOC\_OP

*Values:*

##### [` ADD `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream8RELOC_OP3ADDE>)

enumerator ADD

##### [` SUB `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream8RELOC_OP3SUBE>)

enumerator SUB

#### [` pos_type `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream8pos_typeE>)

using pos\_type = std::streampos

#### [` off_type `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream8off_typeE>)

using off\_type = std::streamoff

Public Functions

#### [` vector_iostream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream15vector_iostreamEv>)

vector\_iostream() = default

#### [` vector_iostream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream15vector_iostreamERNSt6vectorI7uint8_tEE>)

inline vector\_iostream(std::vector&lt;uint8\_t&gt; &amp;ref)

#### [` vector_iostream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream15vector_iostreamEb>)

inline vector\_iostream(bool endian\_swap)

#### [` vector_iostream `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream15vector_iostreamERK15vector_iostream>)

vector\_iostream(const [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream15vector_iostreamERK15vector_iostream> "LIEF::vector_iostream::vector_iostream")&amp;) = delete

#### [` operator= `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamaSERK15vector_iostream>)

[vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;operator=(const [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream")&amp;) = delete

#### [` reserve `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream7reserveE6size_t>)

inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;reserve(size\_t size)

#### [` increase_capacity `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream17increase_capacityE6size_t>)

inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;increase\_capacity(size\_t size)

#### [` put `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream3putE7uint8_t>)

[vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;put(uint8\_t c)

#### [` write `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream5writeEPK7uint8_tNSt10streamsizeE>)

[vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;write(const uint8\_t \*s, std::streamsize n)

#### [` write `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream5writeE4spanIK7uint8_tE>)

inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;write(span&lt;const uint8\_t&gt; sp)

#### [` write `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream5writeERKNSt6vectorI7uint8_tEE>)

inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;write(const std::vector&lt;uint8\_t&gt; &amp;s)

#### [` write `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream5writeENSt11string_viewE>)

inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;write(std::string\_view s)

#### [` empty `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15vector_iostream5emptyEv>)

inline bool empty() const

#### [` write `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream5writeERKNSt9u16stringEb>)

[vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;write(const std::u16string &amp;s, bool with\_null\_char)

#### [` write `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream5writeE6size_t7uint8_t>)

inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;write(size\_t count, uint8\_t value)

#### [` write_sized_int `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream15write_sized_intE8uint64_t6size_t>)

inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;write\_sized\_int(uint64\_t value, size\_t size)

#### [` write `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream5writeERK15vector_iostream>)

inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;write(const [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;other)

#### [` Twrite `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I00EN4LIEF15vector_iostream5writeER15vector_iostreamRK1T>)

template&lt;class T, typename = std::enable\_if\_t&lt;std::is\_standard\_layout\_v&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I00EN4LIEF15vector_iostream5writeER15vector_iostreamRK1T> "LIEF::vector_iostream::write::T")&gt; &amp;&amp; std::is\_trivial\_v&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I00EN4LIEF15vector_iostream5writeER15vector_iostreamRK1T> "LIEF::vector_iostream::write::T")&gt;&gt;&gt;  
inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;write(const [T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I00EN4LIEF15vector_iostream5writeER15vector_iostreamRK1T> "LIEF::vector_iostream::write::T") &amp;t)

#### [` align `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream5alignE6size_t7uint8_t>)

[vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;align(size\_t alignment, uint8\_t fill = 0)

#### [` Twrite `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF15vector_iostream5writeER15vector_iostreamRKNSt4pairI1T1TEE>)

template&lt;typename T&gt;  
inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;write(const std::pair&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF15vector_iostream5writeER15vector_iostreamRKNSt4pairI1T1TEE> "LIEF::vector_iostream::write::T"), [T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF15vector_iostream5writeER15vector_iostreamRKNSt4pairI1T1TEE> "LIEF::vector_iostream::write::T")&gt; &amp;p)

#### [` Tsizewrite `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0_6size_tEN4LIEF15vector_iostream5writeER15vector_iostreamRKNSt5arrayI1T4sizeEE>)

template&lt;typename T, size\_t size&gt;  
inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;write(const std::array&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0_6size_tEN4LIEF15vector_iostream5writeER15vector_iostreamRKNSt5arrayI1T4sizeEE> "LIEF::vector_iostream::write::T"), [size](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0_6size_tEN4LIEF15vector_iostream5writeER15vector_iostreamRKNSt5arrayI1T4sizeEE> "LIEF::vector_iostream::write::size")&gt; &amp;t)

#### [` Twrite `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF15vector_iostream5writeER15vector_iostreamRKNSt6vectorI1TEE>)

template&lt;typename T&gt;  
inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;write(const std::vector&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF15vector_iostream5writeER15vector_iostreamRKNSt6vectorI1TEE> "LIEF::vector_iostream::write::T")&gt; &amp;elements)

#### [` TUwrite `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I00EN4LIEF15vector_iostream5writeER15vector_iostreamRKNSt8optionalI1UEE>)

template&lt;typename T, class U&gt;  
inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;write(const std::optional&lt;[U](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I00EN4LIEF15vector_iostream5writeER15vector_iostreamRKNSt8optionalI1UEE> "LIEF::vector_iostream::write::U")&gt; &amp;opt)

#### [` write_uleb128 `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream13write_uleb128E8uint64_t>)

[vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;write\_uleb128(uint64\_t value)

#### [` write_sleb128 `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream13write_sleb128E7int64_t>)

[vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;write\_sleb128(int64\_t value)

#### [` get `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream3getERNSt6vectorI7uint8_tEE>)

inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;get(std::vector&lt;uint8\_t&gt; &amp;c)

#### [` move `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream4moveERNSt6vectorI7uint8_tEE>)

inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;move(std::vector&lt;uint8\_t&gt; &amp;c)

#### [` flush `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream5flushEv>)

inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;flush()

#### [` size `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15vector_iostream4sizeEv>)

inline size\_t size() const

#### [` size_since `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15vector_iostream10size_sinceE6size_t>)

inline size\_t size\_since(size\_t start) const

#### [` tellp `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15vector_iostream5tellpEv>)

inline [pos\_type](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream8pos_typeE> "LIEF::vector_iostream::pos_type") tellp() const

#### [` seekp `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream5seekpE8pos_type>)

inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;seekp([pos\_type](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream8pos_typeE> "LIEF::vector_iostream::pos_type") p)

#### [` seek_end `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream8seek_endEv>)

inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;seek\_end()

#### [` pad `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream3padE6size_t7uint8_t>)

inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;pad(size\_t size, uint8\_t value = 0)

#### [` seekp `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream5seekpEN15vector_iostream8off_typeENSt8ios_base7seekdirE>)

[vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;seekp([vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream")::[off\_type](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream8off_typeE> "LIEF::vector_iostream::off_type") p, std::ios\_base::seekdir dir)

#### [` raw `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15vector_iostream3rawEv>)

inline const std::vector&lt;uint8\_t&gt; &amp;raw() const

#### [` raw `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream3rawEv>)

inline std::vector&lt;uint8\_t&gt; &amp;raw()

#### [` set_endian_swap `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream15set_endian_swapEb>)

inline void set\_endian\_swap(bool swap)

#### [` endian_swap `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15vector_iostream11endian_swapEv>)

inline bool endian\_swap() const

#### [` Treloc `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF15vector_iostream5relocER15vector_iostream8uint64_t1T8RELOC_OP>)

template&lt;class T&gt;  
inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;reloc(uint64\_t offset, [T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF15vector_iostream5relocER15vector_iostream8uint64_t1T8RELOC_OP> "LIEF::vector_iostream::reloc::T") shift, [RELOC\_OP](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream8RELOC_OPE> "LIEF::vector_iostream::RELOC_OP") op = [RELOC\_OP](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream8RELOC_OPE> "LIEF::vector_iostream::RELOC_OP")::[ADD](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream8RELOC_OP3ADDE> "LIEF::vector_iostream::RELOC_OP::ADD"))

#### [` init_fixups `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream11init_fixupsE6size_t>)

inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;init\_fixups(size\_t count)

#### [` record_fixup `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream12record_fixupE6size_tb>)

inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;record\_fixup(size\_t id, bool cond)

#### [` record_fixup `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream12record_fixupE6size_t>)

inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;record\_fixup(size\_t id)

#### [` Tapply_fixup `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF15vector_iostream11apply_fixupER15vector_iostream6size_t1T>)

template&lt;class T&gt;  
inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;apply\_fixup(size\_t id, [T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF15vector_iostream11apply_fixupER15vector_iostream6size_t1T> "LIEF::vector_iostream::apply_fixup::T") value)

#### [` get_fixups `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15vector_iostream10get_fixupsE6size_t>)

inline const std::vector&lt;uint64\_t&gt; &amp;get\_fixups(size\_t id) const

#### [` Tedit_as `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF15vector_iostream7edit_asEP1Tv>)

template&lt;class T&gt;  
inline [T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF15vector_iostream7edit_asEP1Tv> "LIEF::vector_iostream::edit_as::T") \*edit\_as()

#### [` Tedit_as `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF15vector_iostream7edit_asEP1T6size_t>)

template&lt;class T&gt;  
inline [T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF15vector_iostream7edit_asEP1T6size_t> "LIEF::vector_iostream::edit_as::T") \*edit\_as(size\_t pos)

#### [` copy_into `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15vector_iostream9copy_intoERK4spanI7uint8_tE6size_t>)

inline const [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;copy\_into(const span&lt;uint8\_t&gt; &amp;sp, size\_t sz) const

#### [` copy_into `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15vector_iostream9copy_intoERK4spanI7uint8_tE>)

inline const [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;copy\_into(const span&lt;uint8\_t&gt; &amp;sp) const

#### [` data `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15vector_iostream4dataEv>)

inline span&lt;const uint8\_t&gt; data() const

#### [` clear `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream5clearEv>)

inline [vector\_iostream](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostreamE> "LIEF::vector_iostream") &amp;clear()

#### [` begin `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream5beginEv>)

inline std::vector&lt;uint8\_t&gt;::iterator begin()

#### [` end `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream3endEv>)

inline std::vector&lt;uint8\_t&gt;::iterator end()

#### [` begin `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15vector_iostream5beginEv>)

inline std::vector&lt;uint8\_t&gt;::const\_iterator begin() const

#### [` end `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF15vector_iostream3endEv>)

inline std::vector&lt;uint8\_t&gt;::const\_iterator end() const

Public Static Functions

#### [` uleb128_size `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream12uleb128_sizeE8uint64_t>)

static size\_t uleb128\_size(uint64\_t value)

#### [` sleb128_size `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF15vector_iostream12sleb128_sizeE7int64_t>)

static size\_t sleb128\_size(int64\_t value)

## [Visitors](<https://lief.re/doc/latest/api/cpp/index.html#visitors>)

### [` Visitor `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7VisitorE>)

class Visitor

Subclassed by [LIEF::Hash](<https://lief.re/doc/latest/api/cpp/index.html#classLIEF_1_1Hash>)

Public Functions

#### [` Visitor `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor7VisitorEv>)

Visitor()

#### [` ~Visitor `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7VisitorD0Ev>)

virtual ~Visitor()

#### [` operator() `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7VisitorclEv>)

virtual void operator()()

#### [` Arg1Argsoperator() `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0DpEN4LIEF7VisitorclEvRR4Arg1DpRR4Args>)

template&lt;typename Arg1, typename ...Args&gt;  
void operator()([Arg1](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0DpEN4LIEF7VisitorclEvRR4Arg1DpRR4Args> "LIEF::Visitor::operator()::Arg1") &amp;&amp;arg1, [Args](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0DpEN4LIEF7VisitorclEvRR4Arg1DpRR4Args> "LIEF::Visitor::operator()::Args")&amp;&amp;... args)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERK6Object>)

virtual void visit(const [Object](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#_CPPv4N4LIEF6ObjectE> "LIEF::Object")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERK6Binary>)

inline virtual void visit(const [Binary](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#_CPPv4N4LIEF6BinaryE> "LIEF::Binary")&amp;)

Method to visit a [LIEF::Binary](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#classLIEF_1_1Binary>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERK6Header>)

inline virtual void visit(const [Header](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#_CPPv4N4LIEF6HeaderE> "LIEF::Header")&amp;)

Method to visit a [LIEF::Header](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#classLIEF_1_1Header>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERK7Section>)

inline virtual void visit(const [Section](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#_CPPv4N4LIEF7SectionE> "LIEF::Section")&amp;)

Method to visit a [LIEF::Section](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#classLIEF_1_1Section>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERK6Symbol>)

inline virtual void visit(const [Symbol](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#_CPPv4N4LIEF6SymbolE> "LIEF::Symbol")&amp;)

Method to visit a [LIEF::Symbol](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#classLIEF_1_1Symbol>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERK10Relocation>)

inline virtual void visit(const [Relocation](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#_CPPv4N4LIEF10RelocationE> "LIEF::Relocation")&amp;)

Method to visit a [LIEF::Relocation](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#classLIEF_1_1Relocation>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERK8Function>)

inline virtual void visit(const [Function](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#_CPPv4N4LIEF8FunctionE> "LIEF::Function")&amp;)

Method to visit a [LIEF::Function](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#classLIEF_1_1Function>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF6BinaryE>)

inline virtual void visit(const ELF::[Binary](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF6BinaryE> "LIEF::ELF::Binary")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF6HeaderE>)

inline virtual void visit(const ELF::[Header](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF6HeaderE> "LIEF::ELF::Header")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF7SectionE>)

inline virtual void visit(const ELF::[Section](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF7SectionE> "LIEF::ELF::Section")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF7SegmentE>)

inline virtual void visit(const ELF::[Segment](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF7SegmentE> "LIEF::ELF::Segment")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF12DynamicEntryE>)

inline virtual void visit(const ELF::[DynamicEntry](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF12DynamicEntryE> "LIEF::ELF::DynamicEntry")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF17DynamicEntryArrayE>)

inline virtual void visit(const ELF::[DynamicEntryArray](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF17DynamicEntryArrayE> "LIEF::ELF::DynamicEntryArray")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF19DynamicEntryLibraryE>)

inline virtual void visit(const ELF::[DynamicEntryLibrary](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF19DynamicEntryLibraryE> "LIEF::ELF::DynamicEntryLibrary")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF19DynamicSharedObjectE>)

inline virtual void visit(const ELF::[DynamicSharedObject](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF19DynamicSharedObjectE> "LIEF::ELF::DynamicSharedObject")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF21DynamicEntryAuxiliaryE>)

inline virtual void visit(const ELF::[DynamicEntryAuxiliary](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF21DynamicEntryAuxiliaryE> "LIEF::ELF::DynamicEntryAuxiliary")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF18DynamicEntryFilterE>)

inline virtual void visit(const ELF::[DynamicEntryFilter](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF18DynamicEntryFilterE> "LIEF::ELF::DynamicEntryFilter")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF19DynamicEntryRunPathE>)

inline virtual void visit(const ELF::[DynamicEntryRunPath](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF19DynamicEntryRunPathE> "LIEF::ELF::DynamicEntryRunPath")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF17DynamicEntryRpathE>)

inline virtual void visit(const ELF::[DynamicEntryRpath](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF17DynamicEntryRpathE> "LIEF::ELF::DynamicEntryRpath")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF17DynamicEntryFlagsE>)

inline virtual void visit(const ELF::[DynamicEntryFlags](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF17DynamicEntryFlagsE> "LIEF::ELF::DynamicEntryFlags")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF6SymbolE>)

inline virtual void visit(const ELF::[Symbol](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF6SymbolE> "LIEF::ELF::Symbol")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF10RelocationE>)

inline virtual void visit(const ELF::[Relocation](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF10RelocationE> "LIEF::ELF::Relocation")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF13SymbolVersionE>)

inline virtual void visit(const ELF::[SymbolVersion](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF13SymbolVersionE> "LIEF::ELF::SymbolVersion")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF24SymbolVersionRequirementE>)

inline virtual void visit(const ELF::[SymbolVersionRequirement](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF24SymbolVersionRequirementE> "LIEF::ELF::SymbolVersionRequirement")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF23SymbolVersionDefinitionE>)

inline virtual void visit(const ELF::[SymbolVersionDefinition](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF23SymbolVersionDefinitionE> "LIEF::ELF::SymbolVersionDefinition")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF16SymbolVersionAuxE>)

inline virtual void visit(const ELF::[SymbolVersionAux](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF16SymbolVersionAuxE> "LIEF::ELF::SymbolVersionAux")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF27SymbolVersionAuxRequirementE>)

inline virtual void visit(const ELF::[SymbolVersionAuxRequirement](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF27SymbolVersionAuxRequirementE> "LIEF::ELF::SymbolVersionAuxRequirement")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF4NoteE>)

inline virtual void visit(const ELF::[Note](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF4NoteE> "LIEF::ELF::Note")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF12AndroidIdentE>)

inline virtual void visit(const ELF::[AndroidIdent](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF12AndroidIdentE> "LIEF::ELF::AndroidIdent")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF8QNXStackE>)

inline virtual void visit(const ELF::[QNXStack](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF8QNXStackE> "LIEF::ELF::QNXStack")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF7NoteAbiE>)

inline virtual void visit(const ELF::[NoteAbi](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF7NoteAbiE> "LIEF::ELF::NoteAbi")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF15NoteGnuPropertyE>)

inline virtual void visit(const ELF::[NoteGnuProperty](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF15NoteGnuPropertyE> "LIEF::ELF::NoteGnuProperty")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF12CorePrPsInfoE>)

inline virtual void visit(const ELF::[CorePrPsInfo](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF12CorePrPsInfoE> "LIEF::ELF::CorePrPsInfo")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF12CorePrStatusE>)

inline virtual void visit(const ELF::[CorePrStatus](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF12CorePrStatusE> "LIEF::ELF::CorePrStatus")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF8CoreAuxvE>)

inline virtual void visit(const ELF::[CoreAuxv](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF8CoreAuxvE> "LIEF::ELF::CoreAuxv")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF11CoreSigInfoE>)

inline virtual void visit(const ELF::[CoreSigInfo](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF11CoreSigInfoE> "LIEF::ELF::CoreSigInfo")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF8CoreFileE>)

inline virtual void visit(const ELF::[CoreFile](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF8CoreFileE> "LIEF::ELF::CoreFile")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF7GnuHashE>)

inline virtual void visit(const ELF::[GnuHash](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF7GnuHashE> "LIEF::ELF::GnuHash")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ELF8SysvHashE>)

inline virtual void visit(const ELF::[SysvHash](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF8SysvHashE> "LIEF::ELF::SysvHash")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE6BinaryE>)

inline virtual void visit(const PE::[Binary](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE6BinaryE> "LIEF::PE::Binary")&amp;)

Method to visit a [LIEF::PE::Binary](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1Binary>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE9DosHeaderE>)

inline virtual void visit(const PE::[DosHeader](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE9DosHeaderE> "LIEF::PE::DosHeader")&amp;)

Method to visit a [LIEF::PE::DosHeader](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1DosHeader>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE10RichHeaderE>)

inline virtual void visit(const PE::[RichHeader](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE10RichHeaderE> "LIEF::PE::RichHeader")&amp;)

Method to visit a [LIEF::PE::RichHeader](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1RichHeader>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE9RichEntryE>)

inline virtual void visit(const PE::[RichEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE9RichEntryE> "LIEF::PE::RichEntry")&amp;)

Method to visit a [LIEF::PE::RichEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1RichEntry>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE6HeaderE>)

inline virtual void visit(const PE::[Header](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE6HeaderE> "LIEF::PE::Header")&amp;)

Method to visit a [LIEF::PE::Header](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1Header>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE14OptionalHeaderE>)

inline virtual void visit(const PE::[OptionalHeader](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE14OptionalHeaderE> "LIEF::PE::OptionalHeader")&amp;)

Method to visit a [LIEF::PE::OptionalHeader](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1OptionalHeader>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE13DataDirectoryE>)

inline virtual void visit(const PE::[DataDirectory](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE13DataDirectoryE> "LIEF::PE::DataDirectory")&amp;)

Method to visit a [LIEF::PE::DataDirectory](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1DataDirectory>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE3TLSE>)

inline virtual void visit(const PE::[TLS](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE3TLSE> "LIEF::PE::TLS")&amp;)

Method to visit a [LIEF::PE::TLS](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1TLS>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE7SectionE>)

inline virtual void visit(const PE::[Section](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE7SectionE> "LIEF::PE::Section")&amp;)

Method to visit a [LIEF::PE::Section](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1Section>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE10RelocationE>)

inline virtual void visit(const PE::[Relocation](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE10RelocationE> "LIEF::PE::Relocation")&amp;)

Method to visit a [LIEF::PE::Relocation](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1Relocation>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE15RelocationEntryE>)

inline virtual void visit(const PE::[RelocationEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE15RelocationEntryE> "LIEF::PE::RelocationEntry")&amp;)

Method to visit a [LIEF::PE::RelocationEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1RelocationEntry>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE6ExportE>)

inline virtual void visit(const PE::[Export](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE6ExportE> "LIEF::PE::Export")&amp;)

Method to visit a [LIEF::PE::Export](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1Export>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE11ExportEntryE>)

inline virtual void visit(const PE::[ExportEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE11ExportEntryE> "LIEF::PE::ExportEntry")&amp;)

Method to visit a [LIEF::PE::ExportEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ExportEntry>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE5DebugE>)

inline virtual void visit(const PE::[Debug](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE5DebugE> "LIEF::PE::Debug")&amp;)

Method to visit a [LIEF::PE::Debug](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1Debug>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE8CodeViewE>)

inline virtual void visit(const PE::[CodeView](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE8CodeViewE> "LIEF::PE::CodeView")&amp;)

Method to visit a [LIEF::PE::CodeView](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1CodeView>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE11CodeViewPDBE>)

inline virtual void visit(const PE::[CodeViewPDB](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE11CodeViewPDBE> "LIEF::PE::CodeViewPDB")&amp;)

Method to visit a [LIEF::PE::CodeViewPDB](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1CodeViewPDB>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE6ImportE>)

inline virtual void visit(const PE::[Import](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE6ImportE> "LIEF::PE::Import")&amp;)

Method to visit a [LIEF::PE::Import](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1Import>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE11ImportEntryE>)

inline virtual void visit(const PE::[ImportEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE11ImportEntryE> "LIEF::PE::ImportEntry")&amp;)

Method to visit a [LIEF::PE::ImportEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ImportEntry>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE11DelayImportE>)

inline virtual void visit(const PE::[DelayImport](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE11DelayImportE> "LIEF::PE::DelayImport")&amp;)

Method to visit a [LIEF::PE::DelayImport](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1DelayImport>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE16DelayImportEntryE>)

inline virtual void visit(const PE::[DelayImportEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE16DelayImportEntryE> "LIEF::PE::DelayImportEntry")&amp;)

Method to visit a [LIEF::PE::DelayImportEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1DelayImportEntry>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE12ResourceNodeE>)

inline virtual void visit(const PE::[ResourceNode](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE12ResourceNodeE> "LIEF::PE::ResourceNode")&amp;)

Method to visit a [LIEF::PE::ResourceNode](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourceNode>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE12ResourceDataE>)

inline virtual void visit(const PE::[ResourceData](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE12ResourceDataE> "LIEF::PE::ResourceData")&amp;)

Method to visit a [LIEF::PE::ResourceData](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourceData>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE17ResourceDirectoryE>)

inline virtual void visit(const PE::[ResourceDirectory](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE17ResourceDirectoryE> "LIEF::PE::ResourceDirectory")&amp;)

Method to visit a [LIEF::PE::ResourceDirectory](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourceDirectory>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE16ResourcesManagerE>)

inline virtual void visit(const PE::[ResourcesManager](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE16ResourcesManagerE> "LIEF::PE::ResourcesManager")&amp;)

Method to visit a [LIEF::PE::ResourcesManager](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourcesManager>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE15ResourceVersionE>)

inline virtual void visit(const PE::[ResourceVersion](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE15ResourceVersionE> "LIEF::PE::ResourceVersion")&amp;)

Method to visit a [LIEF::PE::ResourceVersion](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourceVersion>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE22ResourceStringFileInfoE>)

inline virtual void visit(const PE::[ResourceStringFileInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE22ResourceStringFileInfoE> "LIEF::PE::ResourceStringFileInfo")&amp;)

Method to visit a [LIEF::PE::ResourceStringFileInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourceStringFileInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE19ResourceVarFileInfoE>)

inline virtual void visit(const PE::[ResourceVarFileInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE19ResourceVarFileInfoE> "LIEF::PE::ResourceVarFileInfo")&amp;)

Method to visit a [LIEF::PE::ResourceVarFileInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourceVarFileInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE19ResourceStringTableE>)

inline virtual void visit(const PE::[ResourceStringTable](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE19ResourceStringTableE> "LIEF::PE::ResourceStringTable")&amp;)

Method to visit a [LIEF::PE::ResourceStringTable](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourceStringTable>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE19ResourceAcceleratorE>)

inline virtual void visit(const PE::[ResourceAccelerator](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE19ResourceAcceleratorE> "LIEF::PE::ResourceAccelerator")&amp;)

Method to visit a [LIEF::PE::ResourceAccelerator](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourceAccelerator>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE12ResourceIconE>)

inline virtual void visit(const PE::[ResourceIcon](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE12ResourceIconE> "LIEF::PE::ResourceIcon")&amp;)

Method to visit a [LIEF::PE::ResourceIcon](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourceIcon>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE22ResourceDialogExtendedE>)

inline virtual void visit(const PE::[ResourceDialogExtended](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE22ResourceDialogExtendedE> "LIEF::PE::ResourceDialogExtended")&amp;)

Method to visit a [LIEF::PE::ResourceDialogExtended](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourceDialogExtended>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE21ResourceDialogRegularE>)

inline virtual void visit(const PE::[ResourceDialogRegular](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE21ResourceDialogRegularE> "LIEF::PE::ResourceDialogRegular")&amp;)

Method to visit a [LIEF::PE::ResourceDialogRegular](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourceDialogRegular>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE9SignatureE>)

inline virtual void visit(const PE::[Signature](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE9SignatureE> "LIEF::PE::Signature")&amp;)

Method to visit a [LIEF::PE::Signature](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1Signature>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE4x509E>)

inline virtual void visit(const PE::[x509](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE4x509E> "LIEF::PE::x509")&amp;)

Method to visit a [LIEF::PE::x509](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1x509>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE10SignerInfoE>)

inline virtual void visit(const PE::[SignerInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE10SignerInfoE> "LIEF::PE::SignerInfo")&amp;)

Method to visit a [LIEF::PE::SignerInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1SignerInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE11ContentInfoE>)

inline virtual void visit(const PE::[ContentInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE11ContentInfoE> "LIEF::PE::ContentInfo")&amp;)

Method to visit a [LIEF::PE::ContentInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ContentInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE9AttributeE>)

inline virtual void visit(const PE::[Attribute](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE9AttributeE> "LIEF::PE::Attribute")&amp;)

Method to visit a [LIEF::PE::Attribute](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1Attribute>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE11ContentTypeE>)

inline virtual void visit(const PE::[ContentType](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE11ContentTypeE> "LIEF::PE::ContentType")&amp;)

Method to visit a [LIEF::PE::ContentType](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ContentType>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE14GenericContentE>)

inline virtual void visit(const PE::[GenericContent](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE14GenericContentE> "LIEF::PE::GenericContent")&amp;)

Method to visit a [LIEF::PE::GenericContent](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1GenericContent>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE15SpcIndirectDataE>)

inline virtual void visit(const PE::[SpcIndirectData](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE15SpcIndirectDataE> "LIEF::PE::SpcIndirectData")&amp;)

Method to visit a [LIEF::PE::SpcIndirectData](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1SpcIndirectData>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE12PKCS9TSTInfoE>)

inline virtual void visit(const PE::[PKCS9TSTInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE12PKCS9TSTInfoE> "LIEF::PE::PKCS9TSTInfo")&amp;)

Method to visit a [LIEF::PE::PKCS9TSTInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1PKCS9TSTInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE11GenericTypeE>)

inline virtual void visit(const PE::[GenericType](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE11GenericTypeE> "LIEF::PE::GenericType")&amp;)

Method to visit a [LIEF::PE::GenericType](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1GenericType>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE13MsCounterSignE>)

inline virtual void visit(const PE::[MsCounterSign](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE13MsCounterSignE> "LIEF::PE::MsCounterSign")&amp;)

Method to visit a [LIEF::PE::MsCounterSign](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1MsCounterSign>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE18MsManifestBinaryIDE>)

inline virtual void visit(const PE::[MsManifestBinaryID](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE18MsManifestBinaryIDE> "LIEF::PE::MsManifestBinaryID")&amp;)

Method to visit a [LIEF::PE::MsManifestBinaryID](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1MsManifestBinaryID>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE20MsSpcNestedSignatureE>)

inline virtual void visit(const PE::[MsSpcNestedSignature](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE20MsSpcNestedSignatureE> "LIEF::PE::MsSpcNestedSignature")&amp;)

Method to visit a [LIEF::PE::MsSpcNestedSignature](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1MsSpcNestedSignature>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE18MsSpcStatementTypeE>)

inline virtual void visit(const PE::[MsSpcStatementType](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE18MsSpcStatementTypeE> "LIEF::PE::MsSpcStatementType")&amp;)

Method to visit a [LIEF::PE::MsSpcStatementType](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1MsSpcStatementType>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE21PKCS9AtSequenceNumberE>)

inline virtual void visit(const PE::[PKCS9AtSequenceNumber](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE21PKCS9AtSequenceNumberE> "LIEF::PE::PKCS9AtSequenceNumber")&amp;)

Method to visit a [LIEF::PE::PKCS9AtSequenceNumber](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1PKCS9AtSequenceNumber>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE21PKCS9CounterSignatureE>)

inline virtual void visit(const PE::[PKCS9CounterSignature](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE21PKCS9CounterSignatureE> "LIEF::PE::PKCS9CounterSignature")&amp;)

Method to visit a [LIEF::PE::PKCS9CounterSignature](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1PKCS9CounterSignature>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE18PKCS9MessageDigestE>)

inline virtual void visit(const PE::[PKCS9MessageDigest](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE18PKCS9MessageDigestE> "LIEF::PE::PKCS9MessageDigest")&amp;)

Method to visit a [LIEF::PE::PKCS9MessageDigest](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1PKCS9MessageDigest>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE16PKCS9SigningTimeE>)

inline virtual void visit(const PE::[PKCS9SigningTime](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE16PKCS9SigningTimeE> "LIEF::PE::PKCS9SigningTime")&amp;)

Method to visit a [LIEF::PE::PKCS9SigningTime](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1PKCS9SigningTime>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE13SpcSpOpusInfoE>)

inline virtual void visit(const PE::[SpcSpOpusInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE13SpcSpOpusInfoE> "LIEF::PE::SpcSpOpusInfo")&amp;)

Method to visit a [LIEF::PE::SpcSpOpusInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1SpcSpOpusInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE23SpcRelaxedPeMarkerCheckE>)

inline virtual void visit(const PE::[SpcRelaxedPeMarkerCheck](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE23SpcRelaxedPeMarkerCheckE> "LIEF::PE::SpcRelaxedPeMarkerCheck")&amp;)

Method to visit a [LIEF::PE::SpcRelaxedPeMarkerCheck](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1SpcRelaxedPeMarkerCheck>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE20SigningCertificateV2E>)

inline virtual void visit(const PE::[SigningCertificateV2](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE20SigningCertificateV2E> "LIEF::PE::SigningCertificateV2")&amp;)

Method to visit a [LIEF::PE::SigningCertificateV2](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1SigningCertificateV2>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE17LoadConfigurationE>)

inline virtual void visit(const PE::[LoadConfiguration](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE17LoadConfigurationE> "LIEF::PE::LoadConfiguration")&amp;)

Method to visit a [LIEF::PE::LoadConfiguration](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1LoadConfiguration>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE13CodeIntegrityE>)

inline virtual void visit(const PE::[CodeIntegrity](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE13CodeIntegrityE> "LIEF::PE::CodeIntegrity")&amp;)

Method to visit a [LIEF::PE::CodeIntegrity](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1CodeIntegrity>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE4PogoE>)

inline virtual void visit(const PE::[Pogo](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE4PogoE> "LIEF::PE::Pogo")&amp;)

Method to visit a [LIEF::PE::Pogo](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1Pogo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE9PogoEntryE>)

inline virtual void visit(const PE::[PogoEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE9PogoEntryE> "LIEF::PE::PogoEntry")&amp;)

Method to visit a [LIEF::PE::PogoEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1PogoEntry>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN2PE5ReproE>)

inline virtual void visit(const PE::[Repro](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE5ReproE> "LIEF::PE::Repro")&amp;)

Method to visit a [LIEF::PE::Repro](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1Repro>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO6BinaryE>)

inline virtual void visit(const MachO::[Binary](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO6BinaryE> "LIEF::MachO::Binary")&amp;)

Method to visit a [LIEF::MachO::Binary](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1Binary>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO6HeaderE>)

inline virtual void visit(const MachO::[Header](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO6HeaderE> "LIEF::MachO::Header")&amp;)

Method to visit a [LIEF::MachO::Header](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1Header>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO11LoadCommandE>)

inline virtual void visit(const MachO::[LoadCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO11LoadCommandE> "LIEF::MachO::LoadCommand")&amp;)

Method to visit a [LIEF::MachO::LoadCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1LoadCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO11UUIDCommandE>)

inline virtual void visit(const MachO::[UUIDCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO11UUIDCommandE> "LIEF::MachO::UUIDCommand")&amp;)

Method to visit a [LIEF::MachO::UUIDCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1UUIDCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO13SymbolCommandE>)

inline virtual void visit(const MachO::[SymbolCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO13SymbolCommandE> "LIEF::MachO::SymbolCommand")&amp;)

Method to visit a [LIEF::MachO::SymbolCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1SymbolCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO14SegmentCommandE>)

inline virtual void visit(const MachO::[SegmentCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO14SegmentCommandE> "LIEF::MachO::SegmentCommand")&amp;)

Method to visit a [LIEF::MachO::SegmentCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1SegmentCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO7SectionE>)

inline virtual void visit(const MachO::[Section](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO7SectionE> "LIEF::MachO::Section")&amp;)

Method to visit a [LIEF::MachO::Section](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1Section>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO11MainCommandE>)

inline virtual void visit(const MachO::[MainCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO11MainCommandE> "LIEF::MachO::MainCommand")&amp;)

Method to visit a [LIEF::MachO::MainCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1MainCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO11NoteCommandE>)

inline virtual void visit(const MachO::[NoteCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO11NoteCommandE> "LIEF::MachO::NoteCommand")&amp;)

Method to visit a [LIEF::MachO::NoteCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1NoteCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO20DynamicSymbolCommandE>)

inline virtual void visit(const MachO::[DynamicSymbolCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO20DynamicSymbolCommandE> "LIEF::MachO::DynamicSymbolCommand")&amp;)

Method to visit a [LIEF::MachO::DynamicSymbolCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1DynamicSymbolCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO15DylinkerCommandE>)

inline virtual void visit(const MachO::[DylinkerCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO15DylinkerCommandE> "LIEF::MachO::DylinkerCommand")&amp;)

Method to visit a [LIEF::MachO::DylinkerCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1DylinkerCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO12DylibCommandE>)

inline virtual void visit(const MachO::[DylibCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO12DylibCommandE> "LIEF::MachO::DylibCommand")&amp;)

Method to visit a [LIEF::MachO::DylibCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1DylibCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO13ThreadCommandE>)

inline virtual void visit(const MachO::[ThreadCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO13ThreadCommandE> "LIEF::MachO::ThreadCommand")&amp;)

Method to visit a [LIEF::MachO::ThreadCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1ThreadCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO12RPathCommandE>)

inline virtual void visit(const MachO::[RPathCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO12RPathCommandE> "LIEF::MachO::RPathCommand")&amp;)

Method to visit a [LIEF::MachO::RPathCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1RPathCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO6SymbolE>)

inline virtual void visit(const MachO::[Symbol](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO6SymbolE> "LIEF::MachO::Symbol")&amp;)

Method to visit a [LIEF::MachO::Symbol](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1Symbol>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO10RelocationE>)

inline virtual void visit(const MachO::[Relocation](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO10RelocationE> "LIEF::MachO::Relocation")&amp;)

Method to visit a [LIEF::MachO::Relocation](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1Relocation>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO16RelocationObjectE>)

inline virtual void visit(const MachO::[RelocationObject](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO16RelocationObjectE> "LIEF::MachO::RelocationObject")&amp;)

Method to visit a [LIEF::MachO::RelocationObject](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1RelocationObject>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO14RelocationDyldE>)

inline virtual void visit(const MachO::[RelocationDyld](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO14RelocationDyldE> "LIEF::MachO::RelocationDyld")&amp;)

Method to visit a [LIEF::MachO::RelocationDyld](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1RelocationDyld>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO15RelocationFixupE>)

inline virtual void visit(const MachO::[RelocationFixup](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO15RelocationFixupE> "LIEF::MachO::RelocationFixup")&amp;)

Method to visit a [LIEF::MachO::RelocationFixup](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1RelocationFixup>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO11BindingInfoE>)

inline virtual void visit(const MachO::[BindingInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO11BindingInfoE> "LIEF::MachO::BindingInfo")&amp;)

Method to visit a [LIEF::MachO::BindingInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1BindingInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO15DyldBindingInfoE>)

inline virtual void visit(const MachO::[DyldBindingInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO15DyldBindingInfoE> "LIEF::MachO::DyldBindingInfo")&amp;)

Method to visit a [LIEF::MachO::DyldBindingInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1DyldBindingInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO18ChainedBindingInfoE>)

inline virtual void visit(const MachO::[ChainedBindingInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO18ChainedBindingInfoE> "LIEF::MachO::ChainedBindingInfo")&amp;)

Method to visit a [LIEF::MachO::ChainedBindingInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1ChainedBindingInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO15DyldExportsTrieE>)

inline virtual void visit(const MachO::[DyldExportsTrie](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO15DyldExportsTrieE> "LIEF::MachO::DyldExportsTrie")&amp;)

Method to visit a [LIEF::MachO::DyldExportsTrie](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1DyldExportsTrie>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO10ExportInfoE>)

inline virtual void visit(const MachO::[ExportInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO10ExportInfoE> "LIEF::MachO::ExportInfo")&amp;)

Method to visit a [LIEF::MachO::ExportInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1ExportInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO14FunctionStartsE>)

inline virtual void visit(const MachO::[FunctionStarts](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO14FunctionStartsE> "LIEF::MachO::FunctionStarts")&amp;)

Method to visit a [LIEF::MachO::FunctionStarts](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1FunctionStarts>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO13CodeSignatureE>)

inline virtual void visit(const MachO::[CodeSignature](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO13CodeSignatureE> "LIEF::MachO::CodeSignature")&amp;)

Method to visit a [LIEF::MachO::CodeSignature](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1CodeSignature>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO10DataInCodeE>)

inline virtual void visit(const MachO::[DataInCode](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO10DataInCodeE> "LIEF::MachO::DataInCode")&amp;)

Method to visit a [LIEF::MachO::DataInCode](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1DataInCode>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO13DataCodeEntryE>)

inline virtual void visit(const MachO::[DataCodeEntry](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO13DataCodeEntryE> "LIEF::MachO::DataCodeEntry")&amp;)

Method to visit a [LIEF::MachO::DataCodeEntry](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1DataCodeEntry>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO13SourceVersionE>)

inline virtual void visit(const MachO::[SourceVersion](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO13SourceVersionE> "LIEF::MachO::SourceVersion")&amp;)

Method to visit a [LIEF::MachO::SourceVersion](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1SourceVersion>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO10VersionMinE>)

inline virtual void visit(const MachO::[VersionMin](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO10VersionMinE> "LIEF::MachO::VersionMin")&amp;)

Method to visit a [LIEF::MachO::VersionMin](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1VersionMin>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO16SegmentSplitInfoE>)

inline virtual void visit(const MachO::[SegmentSplitInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO16SegmentSplitInfoE> "LIEF::MachO::SegmentSplitInfo")&amp;)

Method to visit a [LIEF::MachO::SegmentSplitInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1SegmentSplitInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO12SubFrameworkE>)

inline virtual void visit(const MachO::[SubFramework](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO12SubFrameworkE> "LIEF::MachO::SubFramework")&amp;)

Method to visit a [LIEF::MachO::SubFramework](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1SubFramework>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO7RoutineE>)

inline virtual void visit(const MachO::[Routine](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO7RoutineE> "LIEF::MachO::Routine")&amp;)

Method to visit a [LIEF::MachO::Routine](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1Routine>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO15DyldEnvironmentE>)

inline virtual void visit(const MachO::[DyldEnvironment](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO15DyldEnvironmentE> "LIEF::MachO::DyldEnvironment")&amp;)

Method to visit a [LIEF::MachO::DyldEnvironment](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1DyldEnvironment>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO14EncryptionInfoE>)

inline virtual void visit(const MachO::[EncryptionInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO14EncryptionInfoE> "LIEF::MachO::EncryptionInfo")&amp;)

Method to visit a [LIEF::MachO::EncryptionInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1EncryptionInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO12BuildVersionE>)

inline virtual void visit(const MachO::[BuildVersion](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO12BuildVersionE> "LIEF::MachO::BuildVersion")&amp;)

Method to visit a [LIEF::MachO::BuildVersion](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1BuildVersion>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO16BuildToolVersionE>)

inline virtual void visit(const MachO::[BuildToolVersion](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO16BuildToolVersionE> "LIEF::MachO::BuildToolVersion")&amp;)

Method to visit a [LIEF::MachO::BuildToolVersion](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1BuildToolVersion>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO14FilesetCommandE>)

inline virtual void visit(const MachO::[FilesetCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO14FilesetCommandE> "LIEF::MachO::FilesetCommand")&amp;)

Method to visit a [LIEF::MachO::FilesetCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1FilesetCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO16CodeSignatureDirE>)

inline virtual void visit(const MachO::[CodeSignatureDir](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO16CodeSignatureDirE> "LIEF::MachO::CodeSignatureDir")&amp;)

Method to visit a [LIEF::MachO::CodeSignatureDir](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1CodeSignatureDir>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO13TwoLevelHintsE>)

inline virtual void visit(const MachO::[TwoLevelHints](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO13TwoLevelHintsE> "LIEF::MachO::TwoLevelHints")&amp;)

Method to visit a [LIEF::MachO::TwoLevelHints](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1TwoLevelHints>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO13LinkerOptHintE>)

inline virtual void visit(const MachO::[LinkerOptHint](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO13LinkerOptHintE> "LIEF::MachO::LinkerOptHint")&amp;)

Method to visit a [LIEF::MachO::LinkerOptHint](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1LinkerOptHint>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN5MachO14UnknownCommandE>)

inline virtual void visit(const MachO::[UnknownCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO14UnknownCommandE> "LIEF::MachO::UnknownCommand")&amp;)

Method to visit a [LIEF::MachO::UnknownCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1UnknownCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3OAT6BinaryE>)

inline virtual void visit(const OAT::[Binary](<https://lief.re/doc/latest/formats/android/oat/cpp.html#_CPPv4N4LIEF3OAT6BinaryE> "LIEF::OAT::Binary")&amp;)

Method to visit a [LIEF::OAT::Binary](<https://lief.re/doc/latest/formats/android/oat/cpp.html#classLIEF_1_1OAT_1_1Binary>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3OAT6HeaderE>)

inline virtual void visit(const OAT::[Header](<https://lief.re/doc/latest/formats/android/oat/cpp.html#_CPPv4N4LIEF3OAT6HeaderE> "LIEF::OAT::Header")&amp;)

Method to visit a [LIEF::OAT::Header](<https://lief.re/doc/latest/formats/android/oat/cpp.html#classLIEF_1_1OAT_1_1Header>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3OAT7DexFileE>)

inline virtual void visit(const OAT::[DexFile](<https://lief.re/doc/latest/formats/android/oat/cpp.html#_CPPv4N4LIEF3OAT7DexFileE> "LIEF::OAT::DexFile")&amp;)

Method to visit a [LIEF::OAT::DexFile](<https://lief.re/doc/latest/formats/android/oat/cpp.html#classLIEF_1_1OAT_1_1DexFile>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3OAT5ClassE>)

inline virtual void visit(const OAT::[Class](<https://lief.re/doc/latest/formats/android/oat/cpp.html#_CPPv4N4LIEF3OAT5ClassE> "LIEF::OAT::Class")&amp;)

Method to visit a [LIEF::OAT::Class](<https://lief.re/doc/latest/formats/android/oat/cpp.html#classLIEF_1_1OAT_1_1Class>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3OAT6MethodE>)

inline virtual void visit(const OAT::[Method](<https://lief.re/doc/latest/formats/android/oat/cpp.html#_CPPv4N4LIEF3OAT6MethodE> "LIEF::OAT::Method")&amp;)

Method to visit a [LIEF::OAT::Method](<https://lief.re/doc/latest/formats/android/oat/cpp.html#classLIEF_1_1OAT_1_1Method>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3DEX4FileE>)

inline virtual void visit(const DEX::[File](<https://lief.re/doc/latest/formats/android/dex/cpp.html#_CPPv4N4LIEF3DEX4FileE> "LIEF::DEX::File")&amp;)

Method to visit a [LIEF::DEX::File](<https://lief.re/doc/latest/formats/android/dex/cpp.html#classLIEF_1_1DEX_1_1File>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3DEX5FieldE>)

inline virtual void visit(const DEX::[Field](<https://lief.re/doc/latest/formats/android/dex/cpp.html#_CPPv4N4LIEF3DEX5FieldE> "LIEF::DEX::Field")&amp;)

Method to visit a [LIEF::DEX::Field](<https://lief.re/doc/latest/formats/android/dex/cpp.html#classLIEF_1_1DEX_1_1Field>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3DEX6MethodE>)

inline virtual void visit(const DEX::[Method](<https://lief.re/doc/latest/formats/android/dex/cpp.html#_CPPv4N4LIEF3DEX6MethodE> "LIEF::DEX::Method")&amp;)

Method to visit a [LIEF::DEX::Method](<https://lief.re/doc/latest/formats/android/dex/cpp.html#classLIEF_1_1DEX_1_1Method>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3DEX6HeaderE>)

inline virtual void visit(const DEX::[Header](<https://lief.re/doc/latest/formats/android/dex/cpp.html#_CPPv4N4LIEF3DEX6HeaderE> "LIEF::DEX::Header")&amp;)

Method to visit a [LIEF::DEX::Header](<https://lief.re/doc/latest/formats/android/dex/cpp.html#classLIEF_1_1DEX_1_1Header>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3DEX5ClassE>)

inline virtual void visit(const DEX::[Class](<https://lief.re/doc/latest/formats/android/dex/cpp.html#_CPPv4N4LIEF3DEX5ClassE> "LIEF::DEX::Class")&amp;)

Method to visit a [LIEF::DEX::Class](<https://lief.re/doc/latest/formats/android/dex/cpp.html#classLIEF_1_1DEX_1_1Class>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3DEX8CodeInfoE>)

inline virtual void visit(const DEX::[CodeInfo](<https://lief.re/doc/latest/formats/android/dex/cpp.html#_CPPv4N4LIEF3DEX8CodeInfoE> "LIEF::DEX::CodeInfo")&amp;)

Method to visit a [LIEF::DEX::CodeInfo](<https://lief.re/doc/latest/formats/android/dex/cpp.html#classLIEF_1_1DEX_1_1CodeInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3DEX4TypeE>)

inline virtual void visit(const DEX::[Type](<https://lief.re/doc/latest/formats/android/dex/cpp.html#_CPPv4N4LIEF3DEX4TypeE> "LIEF::DEX::Type")&amp;)

Method to visit a [LIEF::DEX::Type](<https://lief.re/doc/latest/formats/android/dex/cpp.html#classLIEF_1_1DEX_1_1Type>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3DEX9PrototypeE>)

inline virtual void visit(const DEX::[Prototype](<https://lief.re/doc/latest/formats/android/dex/cpp.html#_CPPv4N4LIEF3DEX9PrototypeE> "LIEF::DEX::Prototype")&amp;)

Method to visit a [LIEF::DEX::Prototype](<https://lief.re/doc/latest/formats/android/dex/cpp.html#classLIEF_1_1DEX_1_1Prototype>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3DEX7MapListE>)

inline virtual void visit(const DEX::[MapList](<https://lief.re/doc/latest/formats/android/dex/cpp.html#_CPPv4N4LIEF3DEX7MapListE> "LIEF::DEX::MapList")&amp;)

Method to visit a [LIEF::DEX::MapList](<https://lief.re/doc/latest/formats/android/dex/cpp.html#classLIEF_1_1DEX_1_1MapList>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3DEX7MapItemE>)

inline virtual void visit(const DEX::[MapItem](<https://lief.re/doc/latest/formats/android/dex/cpp.html#_CPPv4N4LIEF3DEX7MapItemE> "LIEF::DEX::MapItem")&amp;)

Method to visit a [LIEF::DEX::MapItem](<https://lief.re/doc/latest/formats/android/dex/cpp.html#classLIEF_1_1DEX_1_1MapItem>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN4VDEX4FileE>)

inline virtual void visit(const VDEX::[File](<https://lief.re/doc/latest/formats/android/vdex/cpp.html#_CPPv4N4LIEF4VDEX4FileE> "LIEF::VDEX::File")&amp;)

Method to visit a [LIEF::VDEX::File](<https://lief.re/doc/latest/formats/android/vdex/cpp.html#classLIEF_1_1VDEX_1_1File>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN4VDEX6HeaderE>)

inline virtual void visit(const VDEX::[Header](<https://lief.re/doc/latest/formats/android/vdex/cpp.html#_CPPv4N4LIEF4VDEX6HeaderE> "LIEF::VDEX::Header")&amp;)

Method to visit a [LIEF::VDEX::Header](<https://lief.re/doc/latest/formats/android/vdex/cpp.html#classLIEF_1_1VDEX_1_1Header>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ART4FileE>)

inline virtual void visit(const ART::[File](<https://lief.re/doc/latest/formats/android/art/cpp.html#_CPPv4N4LIEF3ART4FileE> "LIEF::ART::File")&amp;)

Method to visit a [LIEF::ART::File](<https://lief.re/doc/latest/formats/android/art/cpp.html#classLIEF_1_1ART_1_1File>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7Visitor5visitERKN3ART6HeaderE>)

inline virtual void visit(const ART::[Header](<https://lief.re/doc/latest/formats/android/art/cpp.html#_CPPv4N4LIEF3ART6HeaderE> "LIEF::ART::Header")&amp;)

Method to visit a [LIEF::ART::Header](<https://lief.re/doc/latest/formats/android/art/cpp.html#classLIEF_1_1ART_1_1Header>).

#### [` Tdispatch `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF7Visitor8dispatchEvRK1T>)

template&lt;class T&gt;  
void dispatch(const [T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF7Visitor8dispatchEvRK1T> "LIEF::Visitor::dispatch::T") &amp;obj)

### [` Hash `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4HashE>)

class Hash : public LIEF::[Visitor](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF7VisitorE> "LIEF::Visitor")

Subclassed by LIEF::ART::Hash, LIEF::AbstractHash, LIEF::DEX::Hash, LIEF::ELF::Hash, LIEF::MachO::Hash, LIEF::OAT::Hash, LIEF::PE::Hash, LIEF::VDEX::Hash

Public Types

#### [` value_type `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash10value_typeE>)

using value\_type = size\_t

Public Functions

#### [` Hash `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash4HashEv>)

Hash()

#### [` Hash `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash4HashE10value_type>)

Hash([value\_type](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash10value_typeE> "LIEF::Hash::value_type") init\_value)

#### [` process `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash7processERK6Object>)

virtual [Hash](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4HashE> "LIEF::Hash") &amp;process(const [Object](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#_CPPv4N4LIEF6ObjectE> "LIEF::Object") &amp;obj)

#### [` process `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash7processE6size_t>)

virtual [Hash](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4HashE> "LIEF::Hash") &amp;process(size\_t integer)

#### [` process `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash7processENSt11string_viewE>)

virtual [Hash](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4HashE> "LIEF::Hash") &amp;process(std::string\_view str)

#### [` process `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash7processERKNSt9u16stringE>)

virtual [Hash](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4HashE> "LIEF::Hash") &amp;process(const std::u16string &amp;str)

#### [` process `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash7processERKNSt6vectorI7uint8_tEE>)

virtual [Hash](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4HashE> "LIEF::Hash") &amp;process(const std::vector&lt;uint8\_t&gt; &amp;raw)

#### [` process `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash7processE4spanIK7uint8_tE>)

virtual [Hash](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4HashE> "LIEF::Hash") &amp;process(span&lt;const uint8\_t&gt; raw)

#### [` Nprocess `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I_6size_tEN4LIEF4Hash7processER4HashRA1N_Kc>)

template&lt;size\_t N&gt;  
inline [Hash](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4HashE> "LIEF::Hash") &amp;process(const char (&amp;str)[[N](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I_6size_tEN4LIEF4Hash7processER4HashRA1N_Kc> "LIEF::Hash::process::N")])

#### [` Tprocess `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I00EN4LIEF4Hash7processER4Hash1T>)

template&lt;class T, typename = std::enable\_if\_t&lt;std::is\_enum\_v&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I00EN4LIEF4Hash7processER4Hash1T> "LIEF::Hash::process::T")&gt;&gt;&gt;  
inline [Hash](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4HashE> "LIEF::Hash") &amp;process([T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I00EN4LIEF4Hash7processER4Hash1T> "LIEF::Hash::process::T") v)

#### [` Itprocess `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF4Hash7processER4HashN2It8iteratorE>)

template&lt;class It&gt;  
inline [Hash](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4HashE> "LIEF::Hash") &amp;process(typename [It](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF4Hash7processER4HashN2It8iteratorE> "LIEF::Hash::process::It")::iterator v)

#### [` TNprocess `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0_6size_tEN4LIEF4Hash7processER4HashRKNSt5arrayI1T1NEE>)

template&lt;class T, size\_t N&gt;  
inline [Hash](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4HashE> "LIEF::Hash") &amp;process(const std::array&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0_6size_tEN4LIEF4Hash7processER4HashRKNSt5arrayI1T1NEE> "LIEF::Hash::process::T"), [N](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0_6size_tEN4LIEF4Hash7processER4HashRKNSt5arrayI1T1NEE> "LIEF::Hash::process::N")&gt; &amp;array)

#### [` Tprocess `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF4Hash7processER4HashRKNSt6vectorI1TEE>)

template&lt;class T&gt;  
inline [Hash](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4HashE> "LIEF::Hash") &amp;process(const std::vector&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF4Hash7processER4HashRKNSt6vectorI1TEE> "LIEF::Hash::process::T")&gt; &amp;vector)

#### [` Tprocess `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF4Hash7processER4HashRKNSt3setI1TEE>)

template&lt;class T&gt;  
inline [Hash](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4HashE> "LIEF::Hash") &amp;process(const std::set&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF4Hash7processER4HashRKNSt3setI1TEE> "LIEF::Hash::process::T")&gt; &amp;set)

#### [` Tprocess `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF4Hash7processER4HashRKNSt8optionalI1TEE>)

template&lt;class T&gt;  
inline [Hash](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4HashE> "LIEF::Hash") &amp;process(const std::optional&lt;[T](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF4Hash7processER4HashRKNSt8optionalI1TEE> "LIEF::Hash::process::T")&gt; &amp;opt)

#### [` UVprocess `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I00EN4LIEF4Hash7processER4HashRKNSt4pairI1U1VEE>)

template&lt;class U, class V&gt;  
inline [Hash](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4HashE> "LIEF::Hash") &amp;process(const std::pair&lt;[U](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I00EN4LIEF4Hash7processER4HashRKNSt4pairI1U1VEE> "LIEF::Hash::process::U"), [V](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I00EN4LIEF4Hash7processER4HashRKNSt4pairI1U1VEE> "LIEF::Hash::process::V")&gt; &amp;p)

#### [` InputItprocess `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF4Hash7processER4Hash7InputIt7InputIt>)

template&lt;class InputIt&gt;  
inline [Hash](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4HashE> "LIEF::Hash") &amp;process([InputIt](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF4Hash7processER4Hash7InputIt7InputIt> "LIEF::Hash::process::InputIt") begin, [InputIt](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF4Hash7processER4Hash7InputIt7InputIt> "LIEF::Hash::process::InputIt") end)

#### [` value `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4NK4LIEF4Hash5valueEv>)

inline [value\_type](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash10value_typeE> "LIEF::Hash::value_type") value() const

#### [` ~Hash `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4HashD0Ev>)

~Hash() override

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERK6Object>)

virtual void visit(const [Object](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#_CPPv4N4LIEF6ObjectE> "LIEF::Object")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERK6Binary>)

inline virtual void visit(const [Binary](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#_CPPv4N4LIEF6BinaryE> "LIEF::Binary")&amp;)

Method to visit a [LIEF::Binary](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#classLIEF_1_1Binary>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERK6Header>)

inline virtual void visit(const [Header](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#_CPPv4N4LIEF6HeaderE> "LIEF::Header")&amp;)

Method to visit a [LIEF::Header](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#classLIEF_1_1Header>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERK7Section>)

inline virtual void visit(const [Section](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#_CPPv4N4LIEF7SectionE> "LIEF::Section")&amp;)

Method to visit a [LIEF::Section](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#classLIEF_1_1Section>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERK6Symbol>)

inline virtual void visit(const [Symbol](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#_CPPv4N4LIEF6SymbolE> "LIEF::Symbol")&amp;)

Method to visit a [LIEF::Symbol](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#classLIEF_1_1Symbol>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERK10Relocation>)

inline virtual void visit(const [Relocation](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#_CPPv4N4LIEF10RelocationE> "LIEF::Relocation")&amp;)

Method to visit a [LIEF::Relocation](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#classLIEF_1_1Relocation>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERK8Function>)

inline virtual void visit(const [Function](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#_CPPv4N4LIEF8FunctionE> "LIEF::Function")&amp;)

Method to visit a [LIEF::Function](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#classLIEF_1_1Function>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF6BinaryE>)

inline virtual void visit(const ELF::[Binary](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF6BinaryE> "LIEF::ELF::Binary")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF6HeaderE>)

inline virtual void visit(const ELF::[Header](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF6HeaderE> "LIEF::ELF::Header")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF7SectionE>)

inline virtual void visit(const ELF::[Section](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF7SectionE> "LIEF::ELF::Section")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF7SegmentE>)

inline virtual void visit(const ELF::[Segment](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF7SegmentE> "LIEF::ELF::Segment")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF12DynamicEntryE>)

inline virtual void visit(const ELF::[DynamicEntry](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF12DynamicEntryE> "LIEF::ELF::DynamicEntry")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF17DynamicEntryArrayE>)

inline virtual void visit(const ELF::[DynamicEntryArray](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF17DynamicEntryArrayE> "LIEF::ELF::DynamicEntryArray")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF19DynamicEntryLibraryE>)

inline virtual void visit(const ELF::[DynamicEntryLibrary](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF19DynamicEntryLibraryE> "LIEF::ELF::DynamicEntryLibrary")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF19DynamicSharedObjectE>)

inline virtual void visit(const ELF::[DynamicSharedObject](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF19DynamicSharedObjectE> "LIEF::ELF::DynamicSharedObject")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF21DynamicEntryAuxiliaryE>)

inline virtual void visit(const ELF::[DynamicEntryAuxiliary](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF21DynamicEntryAuxiliaryE> "LIEF::ELF::DynamicEntryAuxiliary")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF18DynamicEntryFilterE>)

inline virtual void visit(const ELF::[DynamicEntryFilter](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF18DynamicEntryFilterE> "LIEF::ELF::DynamicEntryFilter")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF19DynamicEntryRunPathE>)

inline virtual void visit(const ELF::[DynamicEntryRunPath](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF19DynamicEntryRunPathE> "LIEF::ELF::DynamicEntryRunPath")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF17DynamicEntryRpathE>)

inline virtual void visit(const ELF::[DynamicEntryRpath](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF17DynamicEntryRpathE> "LIEF::ELF::DynamicEntryRpath")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF17DynamicEntryFlagsE>)

inline virtual void visit(const ELF::[DynamicEntryFlags](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF17DynamicEntryFlagsE> "LIEF::ELF::DynamicEntryFlags")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF6SymbolE>)

inline virtual void visit(const ELF::[Symbol](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF6SymbolE> "LIEF::ELF::Symbol")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF10RelocationE>)

inline virtual void visit(const ELF::[Relocation](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF10RelocationE> "LIEF::ELF::Relocation")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF13SymbolVersionE>)

inline virtual void visit(const ELF::[SymbolVersion](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF13SymbolVersionE> "LIEF::ELF::SymbolVersion")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF24SymbolVersionRequirementE>)

inline virtual void visit(const ELF::[SymbolVersionRequirement](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF24SymbolVersionRequirementE> "LIEF::ELF::SymbolVersionRequirement")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF23SymbolVersionDefinitionE>)

inline virtual void visit(const ELF::[SymbolVersionDefinition](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF23SymbolVersionDefinitionE> "LIEF::ELF::SymbolVersionDefinition")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF16SymbolVersionAuxE>)

inline virtual void visit(const ELF::[SymbolVersionAux](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF16SymbolVersionAuxE> "LIEF::ELF::SymbolVersionAux")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF27SymbolVersionAuxRequirementE>)

inline virtual void visit(const ELF::[SymbolVersionAuxRequirement](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF27SymbolVersionAuxRequirementE> "LIEF::ELF::SymbolVersionAuxRequirement")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF4NoteE>)

inline virtual void visit(const ELF::[Note](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF4NoteE> "LIEF::ELF::Note")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF12AndroidIdentE>)

inline virtual void visit(const ELF::[AndroidIdent](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF12AndroidIdentE> "LIEF::ELF::AndroidIdent")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF8QNXStackE>)

inline virtual void visit(const ELF::[QNXStack](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF8QNXStackE> "LIEF::ELF::QNXStack")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF7NoteAbiE>)

inline virtual void visit(const ELF::[NoteAbi](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF7NoteAbiE> "LIEF::ELF::NoteAbi")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF15NoteGnuPropertyE>)

inline virtual void visit(const ELF::[NoteGnuProperty](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF15NoteGnuPropertyE> "LIEF::ELF::NoteGnuProperty")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF12CorePrPsInfoE>)

inline virtual void visit(const ELF::[CorePrPsInfo](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF12CorePrPsInfoE> "LIEF::ELF::CorePrPsInfo")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF12CorePrStatusE>)

inline virtual void visit(const ELF::[CorePrStatus](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF12CorePrStatusE> "LIEF::ELF::CorePrStatus")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF8CoreAuxvE>)

inline virtual void visit(const ELF::[CoreAuxv](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF8CoreAuxvE> "LIEF::ELF::CoreAuxv")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF11CoreSigInfoE>)

inline virtual void visit(const ELF::[CoreSigInfo](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF11CoreSigInfoE> "LIEF::ELF::CoreSigInfo")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF8CoreFileE>)

inline virtual void visit(const ELF::[CoreFile](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF8CoreFileE> "LIEF::ELF::CoreFile")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF7GnuHashE>)

inline virtual void visit(const ELF::[GnuHash](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF7GnuHashE> "LIEF::ELF::GnuHash")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ELF8SysvHashE>)

inline virtual void visit(const ELF::[SysvHash](<https://lief.re/doc/latest/formats/elf/cpp.html#_CPPv4N4LIEF3ELF8SysvHashE> "LIEF::ELF::SysvHash")&amp;)

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE6BinaryE>)

inline virtual void visit(const PE::[Binary](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE6BinaryE> "LIEF::PE::Binary")&amp;)

Method to visit a [LIEF::PE::Binary](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1Binary>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE9DosHeaderE>)

inline virtual void visit(const PE::[DosHeader](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE9DosHeaderE> "LIEF::PE::DosHeader")&amp;)

Method to visit a [LIEF::PE::DosHeader](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1DosHeader>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE10RichHeaderE>)

inline virtual void visit(const PE::[RichHeader](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE10RichHeaderE> "LIEF::PE::RichHeader")&amp;)

Method to visit a [LIEF::PE::RichHeader](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1RichHeader>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE9RichEntryE>)

inline virtual void visit(const PE::[RichEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE9RichEntryE> "LIEF::PE::RichEntry")&amp;)

Method to visit a [LIEF::PE::RichEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1RichEntry>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE6HeaderE>)

inline virtual void visit(const PE::[Header](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE6HeaderE> "LIEF::PE::Header")&amp;)

Method to visit a [LIEF::PE::Header](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1Header>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE14OptionalHeaderE>)

inline virtual void visit(const PE::[OptionalHeader](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE14OptionalHeaderE> "LIEF::PE::OptionalHeader")&amp;)

Method to visit a [LIEF::PE::OptionalHeader](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1OptionalHeader>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE13DataDirectoryE>)

inline virtual void visit(const PE::[DataDirectory](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE13DataDirectoryE> "LIEF::PE::DataDirectory")&amp;)

Method to visit a [LIEF::PE::DataDirectory](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1DataDirectory>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE3TLSE>)

inline virtual void visit(const PE::[TLS](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE3TLSE> "LIEF::PE::TLS")&amp;)

Method to visit a [LIEF::PE::TLS](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1TLS>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE7SectionE>)

inline virtual void visit(const PE::[Section](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE7SectionE> "LIEF::PE::Section")&amp;)

Method to visit a [LIEF::PE::Section](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1Section>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE10RelocationE>)

inline virtual void visit(const PE::[Relocation](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE10RelocationE> "LIEF::PE::Relocation")&amp;)

Method to visit a [LIEF::PE::Relocation](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1Relocation>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE15RelocationEntryE>)

inline virtual void visit(const PE::[RelocationEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE15RelocationEntryE> "LIEF::PE::RelocationEntry")&amp;)

Method to visit a [LIEF::PE::RelocationEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1RelocationEntry>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE6ExportE>)

inline virtual void visit(const PE::[Export](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE6ExportE> "LIEF::PE::Export")&amp;)

Method to visit a [LIEF::PE::Export](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1Export>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE11ExportEntryE>)

inline virtual void visit(const PE::[ExportEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE11ExportEntryE> "LIEF::PE::ExportEntry")&amp;)

Method to visit a [LIEF::PE::ExportEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ExportEntry>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE5DebugE>)

inline virtual void visit(const PE::[Debug](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE5DebugE> "LIEF::PE::Debug")&amp;)

Method to visit a [LIEF::PE::Debug](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1Debug>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE8CodeViewE>)

inline virtual void visit(const PE::[CodeView](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE8CodeViewE> "LIEF::PE::CodeView")&amp;)

Method to visit a [LIEF::PE::CodeView](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1CodeView>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE11CodeViewPDBE>)

inline virtual void visit(const PE::[CodeViewPDB](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE11CodeViewPDBE> "LIEF::PE::CodeViewPDB")&amp;)

Method to visit a [LIEF::PE::CodeViewPDB](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1CodeViewPDB>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE6ImportE>)

inline virtual void visit(const PE::[Import](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE6ImportE> "LIEF::PE::Import")&amp;)

Method to visit a [LIEF::PE::Import](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1Import>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE11ImportEntryE>)

inline virtual void visit(const PE::[ImportEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE11ImportEntryE> "LIEF::PE::ImportEntry")&amp;)

Method to visit a [LIEF::PE::ImportEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ImportEntry>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE11DelayImportE>)

inline virtual void visit(const PE::[DelayImport](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE11DelayImportE> "LIEF::PE::DelayImport")&amp;)

Method to visit a [LIEF::PE::DelayImport](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1DelayImport>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE16DelayImportEntryE>)

inline virtual void visit(const PE::[DelayImportEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE16DelayImportEntryE> "LIEF::PE::DelayImportEntry")&amp;)

Method to visit a [LIEF::PE::DelayImportEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1DelayImportEntry>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE12ResourceNodeE>)

inline virtual void visit(const PE::[ResourceNode](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE12ResourceNodeE> "LIEF::PE::ResourceNode")&amp;)

Method to visit a [LIEF::PE::ResourceNode](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourceNode>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE12ResourceDataE>)

inline virtual void visit(const PE::[ResourceData](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE12ResourceDataE> "LIEF::PE::ResourceData")&amp;)

Method to visit a [LIEF::PE::ResourceData](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourceData>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE17ResourceDirectoryE>)

inline virtual void visit(const PE::[ResourceDirectory](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE17ResourceDirectoryE> "LIEF::PE::ResourceDirectory")&amp;)

Method to visit a [LIEF::PE::ResourceDirectory](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourceDirectory>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE16ResourcesManagerE>)

inline virtual void visit(const PE::[ResourcesManager](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE16ResourcesManagerE> "LIEF::PE::ResourcesManager")&amp;)

Method to visit a [LIEF::PE::ResourcesManager](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourcesManager>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE15ResourceVersionE>)

inline virtual void visit(const PE::[ResourceVersion](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE15ResourceVersionE> "LIEF::PE::ResourceVersion")&amp;)

Method to visit a [LIEF::PE::ResourceVersion](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourceVersion>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE22ResourceStringFileInfoE>)

inline virtual void visit(const PE::[ResourceStringFileInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE22ResourceStringFileInfoE> "LIEF::PE::ResourceStringFileInfo")&amp;)

Method to visit a [LIEF::PE::ResourceStringFileInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourceStringFileInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE19ResourceVarFileInfoE>)

inline virtual void visit(const PE::[ResourceVarFileInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE19ResourceVarFileInfoE> "LIEF::PE::ResourceVarFileInfo")&amp;)

Method to visit a [LIEF::PE::ResourceVarFileInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourceVarFileInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE19ResourceStringTableE>)

inline virtual void visit(const PE::[ResourceStringTable](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE19ResourceStringTableE> "LIEF::PE::ResourceStringTable")&amp;)

Method to visit a [LIEF::PE::ResourceStringTable](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourceStringTable>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE19ResourceAcceleratorE>)

inline virtual void visit(const PE::[ResourceAccelerator](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE19ResourceAcceleratorE> "LIEF::PE::ResourceAccelerator")&amp;)

Method to visit a [LIEF::PE::ResourceAccelerator](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourceAccelerator>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE12ResourceIconE>)

inline virtual void visit(const PE::[ResourceIcon](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE12ResourceIconE> "LIEF::PE::ResourceIcon")&amp;)

Method to visit a [LIEF::PE::ResourceIcon](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourceIcon>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE22ResourceDialogExtendedE>)

inline virtual void visit(const PE::[ResourceDialogExtended](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE22ResourceDialogExtendedE> "LIEF::PE::ResourceDialogExtended")&amp;)

Method to visit a [LIEF::PE::ResourceDialogExtended](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourceDialogExtended>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE21ResourceDialogRegularE>)

inline virtual void visit(const PE::[ResourceDialogRegular](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE21ResourceDialogRegularE> "LIEF::PE::ResourceDialogRegular")&amp;)

Method to visit a [LIEF::PE::ResourceDialogRegular](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ResourceDialogRegular>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE9SignatureE>)

inline virtual void visit(const PE::[Signature](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE9SignatureE> "LIEF::PE::Signature")&amp;)

Method to visit a [LIEF::PE::Signature](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1Signature>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE4x509E>)

inline virtual void visit(const PE::[x509](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE4x509E> "LIEF::PE::x509")&amp;)

Method to visit a [LIEF::PE::x509](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1x509>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE10SignerInfoE>)

inline virtual void visit(const PE::[SignerInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE10SignerInfoE> "LIEF::PE::SignerInfo")&amp;)

Method to visit a [LIEF::PE::SignerInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1SignerInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE11ContentInfoE>)

inline virtual void visit(const PE::[ContentInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE11ContentInfoE> "LIEF::PE::ContentInfo")&amp;)

Method to visit a [LIEF::PE::ContentInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ContentInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE9AttributeE>)

inline virtual void visit(const PE::[Attribute](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE9AttributeE> "LIEF::PE::Attribute")&amp;)

Method to visit a [LIEF::PE::Attribute](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1Attribute>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE11ContentTypeE>)

inline virtual void visit(const PE::[ContentType](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE11ContentTypeE> "LIEF::PE::ContentType")&amp;)

Method to visit a [LIEF::PE::ContentType](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1ContentType>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE14GenericContentE>)

inline virtual void visit(const PE::[GenericContent](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE14GenericContentE> "LIEF::PE::GenericContent")&amp;)

Method to visit a [LIEF::PE::GenericContent](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1GenericContent>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE15SpcIndirectDataE>)

inline virtual void visit(const PE::[SpcIndirectData](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE15SpcIndirectDataE> "LIEF::PE::SpcIndirectData")&amp;)

Method to visit a [LIEF::PE::SpcIndirectData](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1SpcIndirectData>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE12PKCS9TSTInfoE>)

inline virtual void visit(const PE::[PKCS9TSTInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE12PKCS9TSTInfoE> "LIEF::PE::PKCS9TSTInfo")&amp;)

Method to visit a [LIEF::PE::PKCS9TSTInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1PKCS9TSTInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE11GenericTypeE>)

inline virtual void visit(const PE::[GenericType](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE11GenericTypeE> "LIEF::PE::GenericType")&amp;)

Method to visit a [LIEF::PE::GenericType](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1GenericType>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE13MsCounterSignE>)

inline virtual void visit(const PE::[MsCounterSign](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE13MsCounterSignE> "LIEF::PE::MsCounterSign")&amp;)

Method to visit a [LIEF::PE::MsCounterSign](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1MsCounterSign>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE18MsManifestBinaryIDE>)

inline virtual void visit(const PE::[MsManifestBinaryID](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE18MsManifestBinaryIDE> "LIEF::PE::MsManifestBinaryID")&amp;)

Method to visit a [LIEF::PE::MsManifestBinaryID](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1MsManifestBinaryID>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE20MsSpcNestedSignatureE>)

inline virtual void visit(const PE::[MsSpcNestedSignature](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE20MsSpcNestedSignatureE> "LIEF::PE::MsSpcNestedSignature")&amp;)

Method to visit a [LIEF::PE::MsSpcNestedSignature](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1MsSpcNestedSignature>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE18MsSpcStatementTypeE>)

inline virtual void visit(const PE::[MsSpcStatementType](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE18MsSpcStatementTypeE> "LIEF::PE::MsSpcStatementType")&amp;)

Method to visit a [LIEF::PE::MsSpcStatementType](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1MsSpcStatementType>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE21PKCS9AtSequenceNumberE>)

inline virtual void visit(const PE::[PKCS9AtSequenceNumber](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE21PKCS9AtSequenceNumberE> "LIEF::PE::PKCS9AtSequenceNumber")&amp;)

Method to visit a [LIEF::PE::PKCS9AtSequenceNumber](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1PKCS9AtSequenceNumber>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE21PKCS9CounterSignatureE>)

inline virtual void visit(const PE::[PKCS9CounterSignature](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE21PKCS9CounterSignatureE> "LIEF::PE::PKCS9CounterSignature")&amp;)

Method to visit a [LIEF::PE::PKCS9CounterSignature](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1PKCS9CounterSignature>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE18PKCS9MessageDigestE>)

inline virtual void visit(const PE::[PKCS9MessageDigest](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE18PKCS9MessageDigestE> "LIEF::PE::PKCS9MessageDigest")&amp;)

Method to visit a [LIEF::PE::PKCS9MessageDigest](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1PKCS9MessageDigest>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE16PKCS9SigningTimeE>)

inline virtual void visit(const PE::[PKCS9SigningTime](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE16PKCS9SigningTimeE> "LIEF::PE::PKCS9SigningTime")&amp;)

Method to visit a [LIEF::PE::PKCS9SigningTime](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1PKCS9SigningTime>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE13SpcSpOpusInfoE>)

inline virtual void visit(const PE::[SpcSpOpusInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE13SpcSpOpusInfoE> "LIEF::PE::SpcSpOpusInfo")&amp;)

Method to visit a [LIEF::PE::SpcSpOpusInfo](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1SpcSpOpusInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE23SpcRelaxedPeMarkerCheckE>)

inline virtual void visit(const PE::[SpcRelaxedPeMarkerCheck](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE23SpcRelaxedPeMarkerCheckE> "LIEF::PE::SpcRelaxedPeMarkerCheck")&amp;)

Method to visit a [LIEF::PE::SpcRelaxedPeMarkerCheck](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1SpcRelaxedPeMarkerCheck>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE20SigningCertificateV2E>)

inline virtual void visit(const PE::[SigningCertificateV2](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE20SigningCertificateV2E> "LIEF::PE::SigningCertificateV2")&amp;)

Method to visit a [LIEF::PE::SigningCertificateV2](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1SigningCertificateV2>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE17LoadConfigurationE>)

inline virtual void visit(const PE::[LoadConfiguration](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE17LoadConfigurationE> "LIEF::PE::LoadConfiguration")&amp;)

Method to visit a [LIEF::PE::LoadConfiguration](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1LoadConfiguration>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE13CodeIntegrityE>)

inline virtual void visit(const PE::[CodeIntegrity](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE13CodeIntegrityE> "LIEF::PE::CodeIntegrity")&amp;)

Method to visit a [LIEF::PE::CodeIntegrity](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1CodeIntegrity>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE4PogoE>)

inline virtual void visit(const PE::[Pogo](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE4PogoE> "LIEF::PE::Pogo")&amp;)

Method to visit a [LIEF::PE::Pogo](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1Pogo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE9PogoEntryE>)

inline virtual void visit(const PE::[PogoEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE9PogoEntryE> "LIEF::PE::PogoEntry")&amp;)

Method to visit a [LIEF::PE::PogoEntry](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1PogoEntry>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN2PE5ReproE>)

inline virtual void visit(const PE::[Repro](<https://lief.re/doc/latest/formats/pe/cpp.html#_CPPv4N4LIEF2PE5ReproE> "LIEF::PE::Repro")&amp;)

Method to visit a [LIEF::PE::Repro](<https://lief.re/doc/latest/formats/pe/cpp.html#classLIEF_1_1PE_1_1Repro>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO6BinaryE>)

inline virtual void visit(const MachO::[Binary](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO6BinaryE> "LIEF::MachO::Binary")&amp;)

Method to visit a [LIEF::MachO::Binary](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1Binary>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO6HeaderE>)

inline virtual void visit(const MachO::[Header](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO6HeaderE> "LIEF::MachO::Header")&amp;)

Method to visit a [LIEF::MachO::Header](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1Header>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO11LoadCommandE>)

inline virtual void visit(const MachO::[LoadCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO11LoadCommandE> "LIEF::MachO::LoadCommand")&amp;)

Method to visit a [LIEF::MachO::LoadCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1LoadCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO11UUIDCommandE>)

inline virtual void visit(const MachO::[UUIDCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO11UUIDCommandE> "LIEF::MachO::UUIDCommand")&amp;)

Method to visit a [LIEF::MachO::UUIDCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1UUIDCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO13SymbolCommandE>)

inline virtual void visit(const MachO::[SymbolCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO13SymbolCommandE> "LIEF::MachO::SymbolCommand")&amp;)

Method to visit a [LIEF::MachO::SymbolCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1SymbolCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO14SegmentCommandE>)

inline virtual void visit(const MachO::[SegmentCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO14SegmentCommandE> "LIEF::MachO::SegmentCommand")&amp;)

Method to visit a [LIEF::MachO::SegmentCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1SegmentCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO7SectionE>)

inline virtual void visit(const MachO::[Section](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO7SectionE> "LIEF::MachO::Section")&amp;)

Method to visit a [LIEF::MachO::Section](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1Section>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO11MainCommandE>)

inline virtual void visit(const MachO::[MainCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO11MainCommandE> "LIEF::MachO::MainCommand")&amp;)

Method to visit a [LIEF::MachO::MainCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1MainCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO11NoteCommandE>)

inline virtual void visit(const MachO::[NoteCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO11NoteCommandE> "LIEF::MachO::NoteCommand")&amp;)

Method to visit a [LIEF::MachO::NoteCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1NoteCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO20DynamicSymbolCommandE>)

inline virtual void visit(const MachO::[DynamicSymbolCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO20DynamicSymbolCommandE> "LIEF::MachO::DynamicSymbolCommand")&amp;)

Method to visit a [LIEF::MachO::DynamicSymbolCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1DynamicSymbolCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO15DylinkerCommandE>)

inline virtual void visit(const MachO::[DylinkerCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO15DylinkerCommandE> "LIEF::MachO::DylinkerCommand")&amp;)

Method to visit a [LIEF::MachO::DylinkerCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1DylinkerCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO12DylibCommandE>)

inline virtual void visit(const MachO::[DylibCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO12DylibCommandE> "LIEF::MachO::DylibCommand")&amp;)

Method to visit a [LIEF::MachO::DylibCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1DylibCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO13ThreadCommandE>)

inline virtual void visit(const MachO::[ThreadCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO13ThreadCommandE> "LIEF::MachO::ThreadCommand")&amp;)

Method to visit a [LIEF::MachO::ThreadCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1ThreadCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO12RPathCommandE>)

inline virtual void visit(const MachO::[RPathCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO12RPathCommandE> "LIEF::MachO::RPathCommand")&amp;)

Method to visit a [LIEF::MachO::RPathCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1RPathCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO6SymbolE>)

inline virtual void visit(const MachO::[Symbol](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO6SymbolE> "LIEF::MachO::Symbol")&amp;)

Method to visit a [LIEF::MachO::Symbol](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1Symbol>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO10RelocationE>)

inline virtual void visit(const MachO::[Relocation](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO10RelocationE> "LIEF::MachO::Relocation")&amp;)

Method to visit a [LIEF::MachO::Relocation](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1Relocation>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO16RelocationObjectE>)

inline virtual void visit(const MachO::[RelocationObject](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO16RelocationObjectE> "LIEF::MachO::RelocationObject")&amp;)

Method to visit a [LIEF::MachO::RelocationObject](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1RelocationObject>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO14RelocationDyldE>)

inline virtual void visit(const MachO::[RelocationDyld](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO14RelocationDyldE> "LIEF::MachO::RelocationDyld")&amp;)

Method to visit a [LIEF::MachO::RelocationDyld](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1RelocationDyld>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO15RelocationFixupE>)

inline virtual void visit(const MachO::[RelocationFixup](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO15RelocationFixupE> "LIEF::MachO::RelocationFixup")&amp;)

Method to visit a [LIEF::MachO::RelocationFixup](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1RelocationFixup>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO11BindingInfoE>)

inline virtual void visit(const MachO::[BindingInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO11BindingInfoE> "LIEF::MachO::BindingInfo")&amp;)

Method to visit a [LIEF::MachO::BindingInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1BindingInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO15DyldBindingInfoE>)

inline virtual void visit(const MachO::[DyldBindingInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO15DyldBindingInfoE> "LIEF::MachO::DyldBindingInfo")&amp;)

Method to visit a [LIEF::MachO::DyldBindingInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1DyldBindingInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO18ChainedBindingInfoE>)

inline virtual void visit(const MachO::[ChainedBindingInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO18ChainedBindingInfoE> "LIEF::MachO::ChainedBindingInfo")&amp;)

Method to visit a [LIEF::MachO::ChainedBindingInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1ChainedBindingInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO15DyldExportsTrieE>)

inline virtual void visit(const MachO::[DyldExportsTrie](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO15DyldExportsTrieE> "LIEF::MachO::DyldExportsTrie")&amp;)

Method to visit a [LIEF::MachO::DyldExportsTrie](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1DyldExportsTrie>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO10ExportInfoE>)

inline virtual void visit(const MachO::[ExportInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO10ExportInfoE> "LIEF::MachO::ExportInfo")&amp;)

Method to visit a [LIEF::MachO::ExportInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1ExportInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO14FunctionStartsE>)

inline virtual void visit(const MachO::[FunctionStarts](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO14FunctionStartsE> "LIEF::MachO::FunctionStarts")&amp;)

Method to visit a [LIEF::MachO::FunctionStarts](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1FunctionStarts>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO13CodeSignatureE>)

inline virtual void visit(const MachO::[CodeSignature](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO13CodeSignatureE> "LIEF::MachO::CodeSignature")&amp;)

Method to visit a [LIEF::MachO::CodeSignature](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1CodeSignature>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO10DataInCodeE>)

inline virtual void visit(const MachO::[DataInCode](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO10DataInCodeE> "LIEF::MachO::DataInCode")&amp;)

Method to visit a [LIEF::MachO::DataInCode](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1DataInCode>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO13DataCodeEntryE>)

inline virtual void visit(const MachO::[DataCodeEntry](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO13DataCodeEntryE> "LIEF::MachO::DataCodeEntry")&amp;)

Method to visit a [LIEF::MachO::DataCodeEntry](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1DataCodeEntry>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO13SourceVersionE>)

inline virtual void visit(const MachO::[SourceVersion](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO13SourceVersionE> "LIEF::MachO::SourceVersion")&amp;)

Method to visit a [LIEF::MachO::SourceVersion](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1SourceVersion>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO10VersionMinE>)

inline virtual void visit(const MachO::[VersionMin](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO10VersionMinE> "LIEF::MachO::VersionMin")&amp;)

Method to visit a [LIEF::MachO::VersionMin](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1VersionMin>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO16SegmentSplitInfoE>)

inline virtual void visit(const MachO::[SegmentSplitInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO16SegmentSplitInfoE> "LIEF::MachO::SegmentSplitInfo")&amp;)

Method to visit a [LIEF::MachO::SegmentSplitInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1SegmentSplitInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO12SubFrameworkE>)

inline virtual void visit(const MachO::[SubFramework](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO12SubFrameworkE> "LIEF::MachO::SubFramework")&amp;)

Method to visit a [LIEF::MachO::SubFramework](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1SubFramework>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO7RoutineE>)

inline virtual void visit(const MachO::[Routine](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO7RoutineE> "LIEF::MachO::Routine")&amp;)

Method to visit a [LIEF::MachO::Routine](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1Routine>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO15DyldEnvironmentE>)

inline virtual void visit(const MachO::[DyldEnvironment](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO15DyldEnvironmentE> "LIEF::MachO::DyldEnvironment")&amp;)

Method to visit a [LIEF::MachO::DyldEnvironment](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1DyldEnvironment>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO14EncryptionInfoE>)

inline virtual void visit(const MachO::[EncryptionInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO14EncryptionInfoE> "LIEF::MachO::EncryptionInfo")&amp;)

Method to visit a [LIEF::MachO::EncryptionInfo](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1EncryptionInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO12BuildVersionE>)

inline virtual void visit(const MachO::[BuildVersion](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO12BuildVersionE> "LIEF::MachO::BuildVersion")&amp;)

Method to visit a [LIEF::MachO::BuildVersion](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1BuildVersion>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO16BuildToolVersionE>)

inline virtual void visit(const MachO::[BuildToolVersion](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO16BuildToolVersionE> "LIEF::MachO::BuildToolVersion")&amp;)

Method to visit a [LIEF::MachO::BuildToolVersion](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1BuildToolVersion>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO14FilesetCommandE>)

inline virtual void visit(const MachO::[FilesetCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO14FilesetCommandE> "LIEF::MachO::FilesetCommand")&amp;)

Method to visit a [LIEF::MachO::FilesetCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1FilesetCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO16CodeSignatureDirE>)

inline virtual void visit(const MachO::[CodeSignatureDir](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO16CodeSignatureDirE> "LIEF::MachO::CodeSignatureDir")&amp;)

Method to visit a [LIEF::MachO::CodeSignatureDir](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1CodeSignatureDir>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO13TwoLevelHintsE>)

inline virtual void visit(const MachO::[TwoLevelHints](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO13TwoLevelHintsE> "LIEF::MachO::TwoLevelHints")&amp;)

Method to visit a [LIEF::MachO::TwoLevelHints](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1TwoLevelHints>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO13LinkerOptHintE>)

inline virtual void visit(const MachO::[LinkerOptHint](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO13LinkerOptHintE> "LIEF::MachO::LinkerOptHint")&amp;)

Method to visit a [LIEF::MachO::LinkerOptHint](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1LinkerOptHint>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN5MachO14UnknownCommandE>)

inline virtual void visit(const MachO::[UnknownCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#_CPPv4N4LIEF5MachO14UnknownCommandE> "LIEF::MachO::UnknownCommand")&amp;)

Method to visit a [LIEF::MachO::UnknownCommand](<https://lief.re/doc/latest/formats/macho/cpp.html#classLIEF_1_1MachO_1_1UnknownCommand>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3OAT6BinaryE>)

inline virtual void visit(const OAT::[Binary](<https://lief.re/doc/latest/formats/android/oat/cpp.html#_CPPv4N4LIEF3OAT6BinaryE> "LIEF::OAT::Binary")&amp;)

Method to visit a [LIEF::OAT::Binary](<https://lief.re/doc/latest/formats/android/oat/cpp.html#classLIEF_1_1OAT_1_1Binary>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3OAT6HeaderE>)

inline virtual void visit(const OAT::[Header](<https://lief.re/doc/latest/formats/android/oat/cpp.html#_CPPv4N4LIEF3OAT6HeaderE> "LIEF::OAT::Header")&amp;)

Method to visit a [LIEF::OAT::Header](<https://lief.re/doc/latest/formats/android/oat/cpp.html#classLIEF_1_1OAT_1_1Header>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3OAT7DexFileE>)

inline virtual void visit(const OAT::[DexFile](<https://lief.re/doc/latest/formats/android/oat/cpp.html#_CPPv4N4LIEF3OAT7DexFileE> "LIEF::OAT::DexFile")&amp;)

Method to visit a [LIEF::OAT::DexFile](<https://lief.re/doc/latest/formats/android/oat/cpp.html#classLIEF_1_1OAT_1_1DexFile>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3OAT5ClassE>)

inline virtual void visit(const OAT::[Class](<https://lief.re/doc/latest/formats/android/oat/cpp.html#_CPPv4N4LIEF3OAT5ClassE> "LIEF::OAT::Class")&amp;)

Method to visit a [LIEF::OAT::Class](<https://lief.re/doc/latest/formats/android/oat/cpp.html#classLIEF_1_1OAT_1_1Class>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3OAT6MethodE>)

inline virtual void visit(const OAT::[Method](<https://lief.re/doc/latest/formats/android/oat/cpp.html#_CPPv4N4LIEF3OAT6MethodE> "LIEF::OAT::Method")&amp;)

Method to visit a [LIEF::OAT::Method](<https://lief.re/doc/latest/formats/android/oat/cpp.html#classLIEF_1_1OAT_1_1Method>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3DEX4FileE>)

inline virtual void visit(const DEX::[File](<https://lief.re/doc/latest/formats/android/dex/cpp.html#_CPPv4N4LIEF3DEX4FileE> "LIEF::DEX::File")&amp;)

Method to visit a [LIEF::DEX::File](<https://lief.re/doc/latest/formats/android/dex/cpp.html#classLIEF_1_1DEX_1_1File>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3DEX5FieldE>)

inline virtual void visit(const DEX::[Field](<https://lief.re/doc/latest/formats/android/dex/cpp.html#_CPPv4N4LIEF3DEX5FieldE> "LIEF::DEX::Field")&amp;)

Method to visit a [LIEF::DEX::Field](<https://lief.re/doc/latest/formats/android/dex/cpp.html#classLIEF_1_1DEX_1_1Field>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3DEX6MethodE>)

inline virtual void visit(const DEX::[Method](<https://lief.re/doc/latest/formats/android/dex/cpp.html#_CPPv4N4LIEF3DEX6MethodE> "LIEF::DEX::Method")&amp;)

Method to visit a [LIEF::DEX::Method](<https://lief.re/doc/latest/formats/android/dex/cpp.html#classLIEF_1_1DEX_1_1Method>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3DEX6HeaderE>)

inline virtual void visit(const DEX::[Header](<https://lief.re/doc/latest/formats/android/dex/cpp.html#_CPPv4N4LIEF3DEX6HeaderE> "LIEF::DEX::Header")&amp;)

Method to visit a [LIEF::DEX::Header](<https://lief.re/doc/latest/formats/android/dex/cpp.html#classLIEF_1_1DEX_1_1Header>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3DEX5ClassE>)

inline virtual void visit(const DEX::[Class](<https://lief.re/doc/latest/formats/android/dex/cpp.html#_CPPv4N4LIEF3DEX5ClassE> "LIEF::DEX::Class")&amp;)

Method to visit a [LIEF::DEX::Class](<https://lief.re/doc/latest/formats/android/dex/cpp.html#classLIEF_1_1DEX_1_1Class>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3DEX8CodeInfoE>)

inline virtual void visit(const DEX::[CodeInfo](<https://lief.re/doc/latest/formats/android/dex/cpp.html#_CPPv4N4LIEF3DEX8CodeInfoE> "LIEF::DEX::CodeInfo")&amp;)

Method to visit a [LIEF::DEX::CodeInfo](<https://lief.re/doc/latest/formats/android/dex/cpp.html#classLIEF_1_1DEX_1_1CodeInfo>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3DEX4TypeE>)

inline virtual void visit(const DEX::[Type](<https://lief.re/doc/latest/formats/android/dex/cpp.html#_CPPv4N4LIEF3DEX4TypeE> "LIEF::DEX::Type")&amp;)

Method to visit a [LIEF::DEX::Type](<https://lief.re/doc/latest/formats/android/dex/cpp.html#classLIEF_1_1DEX_1_1Type>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3DEX9PrototypeE>)

inline virtual void visit(const DEX::[Prototype](<https://lief.re/doc/latest/formats/android/dex/cpp.html#_CPPv4N4LIEF3DEX9PrototypeE> "LIEF::DEX::Prototype")&amp;)

Method to visit a [LIEF::DEX::Prototype](<https://lief.re/doc/latest/formats/android/dex/cpp.html#classLIEF_1_1DEX_1_1Prototype>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3DEX7MapListE>)

inline virtual void visit(const DEX::[MapList](<https://lief.re/doc/latest/formats/android/dex/cpp.html#_CPPv4N4LIEF3DEX7MapListE> "LIEF::DEX::MapList")&amp;)

Method to visit a [LIEF::DEX::MapList](<https://lief.re/doc/latest/formats/android/dex/cpp.html#classLIEF_1_1DEX_1_1MapList>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3DEX7MapItemE>)

inline virtual void visit(const DEX::[MapItem](<https://lief.re/doc/latest/formats/android/dex/cpp.html#_CPPv4N4LIEF3DEX7MapItemE> "LIEF::DEX::MapItem")&amp;)

Method to visit a [LIEF::DEX::MapItem](<https://lief.re/doc/latest/formats/android/dex/cpp.html#classLIEF_1_1DEX_1_1MapItem>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN4VDEX4FileE>)

inline virtual void visit(const VDEX::[File](<https://lief.re/doc/latest/formats/android/vdex/cpp.html#_CPPv4N4LIEF4VDEX4FileE> "LIEF::VDEX::File")&amp;)

Method to visit a [LIEF::VDEX::File](<https://lief.re/doc/latest/formats/android/vdex/cpp.html#classLIEF_1_1VDEX_1_1File>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN4VDEX6HeaderE>)

inline virtual void visit(const VDEX::[Header](<https://lief.re/doc/latest/formats/android/vdex/cpp.html#_CPPv4N4LIEF4VDEX6HeaderE> "LIEF::VDEX::Header")&amp;)

Method to visit a [LIEF::VDEX::Header](<https://lief.re/doc/latest/formats/android/vdex/cpp.html#classLIEF_1_1VDEX_1_1Header>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ART4FileE>)

inline virtual void visit(const ART::[File](<https://lief.re/doc/latest/formats/android/art/cpp.html#_CPPv4N4LIEF3ART4FileE> "LIEF::ART::File")&amp;)

Method to visit a [LIEF::ART::File](<https://lief.re/doc/latest/formats/android/art/cpp.html#classLIEF_1_1ART_1_1File>).

#### [` visit `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash5visitERKN3ART6HeaderE>)

inline virtual void visit(const ART::[Header](<https://lief.re/doc/latest/formats/android/art/cpp.html#_CPPv4N4LIEF3ART6HeaderE> "LIEF::ART::Header")&amp;)

Method to visit a [LIEF::ART::Header](<https://lief.re/doc/latest/formats/android/art/cpp.html#classLIEF_1_1ART_1_1Header>).

Public Static Functions

#### [` Hhash `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF4Hash4hashE10value_typeRK6Object>)

template&lt;class H = [Hash](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4HashE> "LIEF::Hash")&gt;  
static [value\_type](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash10value_typeE> "LIEF::Hash::value_type") hash(const [Object](<https://lief.re/doc/latest/api/binary_abstraction/cpp.html#_CPPv4N4LIEF6ObjectE> "LIEF::Object") &amp;obj)

#### [` hash `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash4hashERKNSt6vectorI7uint8_tEE>)

static [value\_type](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash10value_typeE> "LIEF::Hash::value_type") hash(const std::vector&lt;uint8\_t&gt; &amp;raw)

#### [` hash `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash4hashE4spanIK7uint8_tE>)

static [value\_type](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash10value_typeE> "LIEF::Hash::value_type") hash(span&lt;const uint8\_t&gt; raw)

#### [` hash `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash4hashEPKv6size_t>)

static [value\_type](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash10value_typeE> "LIEF::Hash::value_type") hash(const void \*raw, size\_t size)

#### [` Ucombine `](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF4Hash7combineE10value_type10value_type1U>)

template&lt;typename U = [value\_type](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash10value_typeE> "LIEF::Hash::value_type")&gt;  
static inline [value\_type](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash10value_typeE> "LIEF::Hash::value_type") combine([value\_type](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4N4LIEF4Hash10value_typeE> "LIEF::Hash::value_type") lhs, [U](<https://lief.re/doc/latest/api/cpp/index.html#_CPPv4I0EN4LIEF4Hash7combineE10value_type10value_type1U> "LIEF::Hash::combine::U") rhs)
