# RLP Encoding

RLP (Recursive-Length Prefix) is a widely used encoding tool in the Ethereum system.

For humans, data is typically represented in highly descriptive structured forms, such as the following:

```json
{
  "to": "abcdefg",
  "value": 100
}
```

But for the Ethereum system, what gets stored on disk and transmitted over the network are binary sequences of 0s and 1s. Therefore, highly descriptive data structure representations need to be converted into binary sequences — this is what encoding does.

In the early stages of Ethereum's design, there were already many mature encoding schemes available, but these schemes included numerous features that Ethereum did not need, making them rather "bloated." What Ethereum needed was:

- **Determinism**. The blockchain relies on data hashes to uniquely identify and verify data. For the same data, its descriptive structural representation may vary, but the encoded result must be completely identical.
- **Compactness**. The blockchain needs to store the entire history of data, and data also needs to be propagated across the network. The more compact the data, the more system resources are conserved.
- **Simplicity**. The simpler the design, the easier the encoding rules are to understand and implement, and the less prone they are to errors. In a system with extremely high security requirements like a blockchain, simplicity is beauty — the simpler the code, the fewer the vulnerabilities, and the easier the audit.

> **Reading Tip**
> If you are not interested in encoding details, you can treat RLP as a "black-box tool": just understand that it can encode data into a sequence of binary digits, and that through decoding, this binary sequence can be restored to human-readable descriptive data. You can skip the subsequent details and return to study the specific principles when there is a practical need (for example, when you need to manually decode transaction data in certain scenarios).

## Overview of Encoding Rules

The core idea of RLP encoding is to use "length prefixes" to mark the type and length of data. It divides data into three categories: single byte, string, and list, with each category using different encoding rules.
### Single Byte Encoding

For a single byte with a value in the range `[0x00, 0x7f]`, the encoding is the byte itself (without any prefix).

**Examples:**

- `0x00` → `0x00`
- `0x7f` → `0x7f`

### String Encoding

String encoding is divided into three cases:

#### Empty String

An empty string is encoded as `0x80`.

#### Short String (0-55 bytes)

When the string length is 0-55 bytes:

- Prefix = `0x80` + string length
- Followed by the string content

**Example:**

- `"dog"` (length 3) → `0x83` + `0x64` + `0x6F` + `0x67`

Where: `0x83` is the RLP prefix, and `0x64`/`0x6F`/`0x67` are the hexadecimal values of the characters d/o/g respectively.

#### Long String (56 bytes or more)

When the string length is ≥ 56 bytes:

- Prefix = `0xb7` + number of bytes needed to represent the length
- Followed by the encoding of the length (big-endian)
- Followed by the string content

**Example:**

- String length is 1024 (requires 2 bytes to represent)
- Prefix = `0xb7` + 2 = `0xb9`
- Followed by the encoding of length 1024: `0x04` + `0x00`
- Followed by 1024 bytes of string content

### List Encoding

List encoding recursively encodes all elements in the list, concatenates them, and then adds a prefix based on the total length.

#### Empty List

An empty list is encoded as `0xc0`.

#### Short List (total payload 0-55 bytes)

When the total length of all encoded elements in the list is 0-55 bytes:

- Prefix = `0xc0` + total length
- Followed by the encoding of each element

**Example:**

- `["cat", "dog"]` → total encoded length is 8 (both "cat" and "dog" are short strings, each occupying 4 bytes after RLP encoding)
- `"cat"` → `0x83` + `0x63` + `0x61`+ `0x74`
- `"dog"` → `0x83` + `0x64` + `0x6f` + `0x67`
- List encoding → `0xc8` + `0x83636174` + `0x83646f67`

#### Long List (total payload 56 bytes or more)

When the total length of all encoded elements in the list is ≥ 56 bytes:

- Prefix = `0xf7` + number of bytes needed to represent the length
- Followed by the encoding of the length (big-endian)
- Followed by the encoding of each element

### Key Boundary Cases

- **Length exactly 55**: Uses the short encoding rule (prefix `0x80 + 55 = 0xb7`, at which point the prefix equals the starting value for long string prefixes, but since the length itself does not occupy additional bytes, it still falls under short encoding)
- **Length exactly 56**: Uses the long encoding rule (prefix `0xb7 + 1 = 0xb8`, followed by 1 byte of length `0x38`)
- **Empty string vs. single byte 0x00**: An empty string is encoded as `0x80`, while the single byte `0x00` is encoded as `0x00`

### Handling Integer Types

Integers in Ethereum need to be converted to byte strings before RLP encoding:

- Use big-endian encoding
- Remove leading zeros (except that the number 0 itself is encoded as an empty string). Note that the leading zeros referred to here are zeros beyond the significant bits. For example, 0x000418 becomes 0x0418 after removing leading zeros, not 0x418, because 04 is a complete significant byte occupying 1 byte.

**Examples:**

- Integer `0` → empty string → `0x80`
- Integer `1024` → byte string `[0x04, 0x00]` → `0x82` + `0x04` + `0x00`
- Integer `0x80` (128) → byte string `[0x80]` → `0x81` + `0x80`
### Encoding Rules Summary Table

| Data Type | Length Range | Prefix Calculation | Prefix Range |
| ---- | ------------ | ------------ | ------------ |
| Single byte | [0x00, 0x7f] | No prefix | N/A |
| Empty string | 0 | 0x80 | 0x80 |
| Short string | 1-55 | 0x80 + length | [0x81, 0xb7] |
| Long string | ≥56 | 0xb7 + length byte count | [0xb8, 0xbf] |
| Empty list | 0 | 0xc0 | 0xc0 |
| Short list | Total payload 0-55 | 0xc0 + total length | [0xc1, 0xf7] |
| Long list | Total payload ≥56 | 0xf7 + length byte count | [0xf8, 0xff] |
## Encoding Example

We will demonstrate the RLP encoding process through a complete Ethereum transaction example. At this point, we do not need to know the specific meaning of each Ethereum transaction field; subsequent articles in this series will explain them in detail.

### Transaction Structure

The simplest transaction structure contains the following fields:

```
[nonce, gasPrice, gasLimit, to, value, v, r, s]
```

### Example Transaction

Suppose Alice transfers 1 ETH to Bob, with the following transaction data:

- **nonce**: `0` (transaction sequence number)
- **gasPrice**: `0x4a817c800` (20 Gwei, i.e., 20 × 10^9 wei, an integer represented in hexadecimal)
- **gasLimit**: `0x5208` (21000, an integer represented in hexadecimal, the standard gas limit for ETH transfers)
- **to**: `0x3535353535353535353535353535353535353535` (Bob's address, 20 bytes)
- **value**: `0xde0b6b3a7640000` (10^18 wei, i.e., 1 ETH, an integer represented in hexadecimal)
- **v**: `0x1c` (signature recovery identifier, an integer represented in hexadecimal)
- **r**: `0x1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef` (signature r value, 32 bytes)
- **s**: `0x9876543210fedcba9876543210fedcba9876543210fedcba9876543210fedcba` (signature s value, 32 bytes)

### Encoding Steps

> **Note**: The encoded results are all represented in hexadecimal, but for brevity, the `0x` prefix is omitted.

#### Step 1: RLP Encode Each Field

**1. nonce = 0**

- Integer 0 converted to byte string, with leading zeros removed → empty string
- Encoding → `80`

**2. gasPrice = 0x4a817c800**

- Integer, converted to big-endian byte string: `04 a8 17 c8 00` (5 bytes)
- Encoding → `85` + `04a817c800` = `8504a817c800`

**3. gasLimit = 0x5208**

- Integer, converted to big-endian byte string: `52 08` (2 bytes)
- Encoding → `82` + `5208` = `825208`

**4. to = 0x353535...3535 (20 bytes)**

- Byte string: `3535353535353535353535353535353535353535`
- Encoding → `94` + address byte string = `943535353535353535353535353535353535353535`

**5. value = 0xde0b6b3a7640000**

- Integer, converted to byte string: `0d e0 b6 b3 a7 64 00 00]` (8 bytes)
- Encoding → `88` + `0de0b6b3a7640000` = `880de0b6b3a7640000`

**6. v = 0x1c**

- Single byte `0x1c` is in the `[0x00, 0x7f]` range
- Encoding → `0x1c`

**7. r = 0x1234567890abcdef... (32 bytes)**

- Byte string: `1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef`
- Encoding → `a0` + 32-byte r value = `a01234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef`

**8. s = 0x9876543210fedcba... (32 bytes)**

- Byte string: `9876543210fedcba9876543210fedcba9876543210fedcba9876543210fedcba`
- Encoding → `a0` + 32-byte s value = `a09876543210fedcba9876543210fedcba9876543210fedcba9876543210fedcba`

#### Step 2: Calculate Total Length

The total length of all encoded fields = 1 + 6 + 3 + 21 + 9 + 1 + 33 + 33 = 107 bytes

#### Step 3: Encode the List as a Whole

Total length of 107 bytes ≥ 56, use long list encoding:

- Length 107 requires 1 byte to represent (`6b`)
- Prefix = `f7` + 1 = `f8`
- Followed by length encoding: `6b`
- Finally, concatenate the encoding of all fields

### Final Encoding Result

> **Note**: Spaces are added between each element for readability; the actual result contains no spaces!

```text
f86b 80 8504a817c800 825208 943535353535353535353535353535353535353535 880de0b6b3a7640000 1c a01234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef a09876543210fedcba9876543210fedcba9876543210fedcba9876543210fedcba
```
### Before and After Encoding Comparison

| Field | Original Value | RLP Encoding |
| -------- | ------------------------- | ------------------ |
| nonce | 0 | 80 |
| gasPrice | 0x4a817c800 (20 Gwei) | 8504a817c800 |
| gasLimit | 0x5208 (21000) | 825208 |
| to | 0x3535...3535 (20 bytes) | 943535...3535 |
| value | 0xde0b6b3a7640000 (1 ETH) | 880de0b6b3a7640000 |
| v | 0x1c | 1c |
| r | 0x1234...cdef (32 bytes) | a01234...cdef |
| s | 0x9876...dcba (32 bytes) | a09876...dcba |

Through this example, we can see that RLP encodes complex transaction structures into a compact byte sequence, where each part can be correctly decoded by parsing the prefix length.

## Implementation in go-ethereum

The RLP encoding in go-ethereum is located in the rlp package. This section provides an in-depth analysis of its core encoding implementation logic.

The implementation approach for encoding logic is straightforward: for simple data types such as integers or strings, the encoding rules described earlier are applied directly; for composite data types, they are decomposed into simple types one by one and then encoded according to the rules.

### Encoding Entry Point

The entry function for encoding is `EncodeToBytes`, which encodes any value into an RLP byte sequence:

```go
// rlp/encode.go

func EncodeToBytes(val interface{}) ([]byte, error) {
    buf := getEncBuffer()
    defer encBufferPool.Put(buf)

    if err := buf.encode(val); err != nil {
        return nil, err
    }
    return buf.makeBytes(), nil
}
```

The entry function is quite simple because all the encoding logic is encapsulated within `buf.encode`. The type of `buf` is `encBuffer`, which is responsible for storing intermediate results throughout the entire encoding process and converting them into the final encoded result at the end.

### Core Data Structure: encBuffer

`encBuffer` is defined as follows:

```go
// rlp/encbuffer.go

type encBuffer struct {
    str     []byte     // string data, contains everything except list headers
    lheads  []listhead // all list headers
    lhsize  int        // sum of sizes of all encoded list headers
    sizebuf [9]byte    // auxiliary buffer for uint encoding
}
```

The purpose of each field:

- `str`: Stores the encoded results of all simple types (excluding list structure prefixes, but including elements within lists)
- `lheads`: Stores information about all list structures, used for handling nested lists (the explanation below and the example that follows will help you better understand its purpose)
- `lhsize`: The total size of all encoded list structure **prefixes**
- `sizebuf`: Auxiliary buffer for temporarily storing length encodings

The `listhead` struct is defined as:

```go
// rlp/encode.go

type listhead struct {
    offset int // index of this header in string data
    size   int // total size of encoded data (including list headers)
}
```

The existence of `lheads` is to handle list nesting. According to the list encoding rules described earlier: after encoding all elements of a list, a prefix is generated based on the resulting length, and the prefix + all element encoding results form the list's encoding result. If nested lists are involved, this becomes a recursive process. When encountering a list, the prefix value cannot be determined immediately; it can only be calculated after all internal elements have been fully encoded. `lheads` is used to temporarily store the current list's position in `str` and the total length of its internal elements after encoding (updated when all internal elements have been fully encoded). When generating the final result, the list's prefix value can be inserted at the correct position based on this information.

This may sound a bit complicated, but don't worry — the example that follows will help you better understand its purpose.

### String Encoding

`encBuffer` defines the `encodeStringHeader` method, which implements the prefix calculation logic for string encoding, corresponding to the string encoding rules described earlier:

```go
// rlp/encbuffer.go

func (buf *encBuffer) encodeStringHeader(size int) {
    if size < 56 {
        // Short string: prefix = 0x80 + size
        buf.str = append(buf.str, 0x80+byte(size))
    } else {
        // Long string: prefix = 0xB7 + length byte count
        sizesize := putint(buf.sizebuf[1:], uint64(size))
        buf.sizebuf[0] = 0xB7 + byte(sizesize)
        buf.str = append(buf.str, buf.sizebuf[:sizesize+1]...)
    }
}
```

This function precisely implements the rules described earlier:

- Length < 56: Use `0x80` + size as a single-byte prefix
- Length ≥ 56: Use `0xB7` + length byte count, followed by the length encoding

### Integer Encoding

The `writeUint64` method is responsible for encoding integers into RLP format. Integer encoding first converts the integer to a byte string, then invokes the string encoding logic:

```go
// rlp/encbuffer.go

func (buf *encBuffer) writeUint64(i uint64) {
    if i == 0 {
        // After removing leading zeros, equivalent to an empty string
        buf.str = append(buf.str, 0x80)
    } else if i < 128 {
        // fits single byte, no string header
        buf.str = append(buf.str, byte(i))
    } else {
        s := putint(buf.sizebuf[1:], i)
        buf.sizebuf[0] = 0x80 + byte(s)
        buf.str = append(buf.str, buf.sizebuf[:s+1]...)
    }
}
```

Key points:

- Integer 0 is encoded as an empty string → `0x80`
- Integers < 128 (0x80) are encoded as the single byte itself, following the single byte rule
- Integers ≥ 128: First encode the length, then add the prefix `0x80` + length byte count

For large integers, the `writeBigInt` method uses similar logic:

```go
// rlp/encbuffer.go

func (buf *encBuffer) writeBigInt(i *big.Int) {
    bitlen := i.BitLen()
    if bitlen <= 64 {
        buf.writeUint64(i.Uint64())
        return
    }
    // Calculate minimum byte length
    length := ((bitlen + 7) & -8) >> 3
    buf.encodeStringHeader(length)
    buf.str = append(buf.str, make([]byte, length)...)
    bytesBuf := buf.str[len(buf.str)-length:]
    math.ReadBits(i, bytesBuf)
}
```

It uses `(bitlen + 7) & -8) >> 3` to calculate the minimum byte length, and `math.ReadBits` writes the large integer into the byte slice in big-endian order.

### List Encoding

List encoding is accomplished through the `list` and `listEnd` methods working together:

```go
// rlp/encbuffer.go

// list adds a new list header to the header stack. It returns the index of the header.
func (buf *encBuffer) list() int {
    buf.lheads = append(buf.lheads, listhead{offset: len(buf.str), size: buf.lhsize})
    return len(buf.lheads) - 1
}

func (buf *encBuffer) listEnd(index int) {
    lh := &buf.lheads[index]
    lh.size = buf.size() - lh.offset - lh.size
    if lh.size < 56 {
        // Short list rule, RLP prefix occupies only 1 byte
        buf.lhsize++ // length encoded into kind tag
    } else {
        // RLP prefix occupies 1 + intsize(lh.size) bytes
        buf.lhsize += 1 + intsize(uint64(lh.size))
    }
}
```

The `list()` method creates a new list header and adds it to the `lheads` stack, returning the index of that list header. The `listEnd(index)` method is called after all elements of the list have been encoded, calculating the total size (`size`) of the list and updating `lhsize`.

### Encoding Example

Combining the data structures and methods described above, we will use the following `Person` struct as an example to trace the code calling logic throughout the entire encoding process in detail, helping you understand the practical roles of these data structures and methods. Initial data:

```go
Person{
    Name:    "hello",
    Age:     33,
    Hobbies: []string{"basketball", "fishing"},
}
```

#### Step 1: Initialize Encoding Buffer

```go
buf := getEncBuffer()
// buf.str = []
// buf.lheads = []
// buf.lhsize = 0
```

#### Step 2: Encode the Struct (Treated as a List)

Through reflection, we know that `Person` is a `struct`, which is encoded as a list in RLP. First, the `list()` method is called to indicate the start of list structure encoding:

```go
lh := buf.list()  // returns 0
// buf.lheads = [{offset: 0, size: 0}]
// buf.lhsize = 0
```

Since the list is at the starting position, its offset is 0, and the size is currently unknown.
#### Step 3: Encode the Name Field

The `Name` field has a value of `"hello"` with a length of 5, which is a short string. Call `encodeStringHeader` and `writeString`:

```go
buf.writeString("hello")
// buf.str = [0x85, 'h', 'e', 'l', 'l', 'o']
```

Encoding result: `0x85` (prefix 0x80 + 5) + `"hello"` = `8568656c6c6f`

#### Step 4: Encode the Age Field

The `Age` field has a value of `33`, which is a single-byte integer and < 128. Call `writeUint64(33)`:

```go
buf.writeUint64(33)
// buf.str = [0x85, 'h', 'e', 'l', 'l', 'o', 0x21]
```

Encoding result: `0x21` (hexadecimal for 33)

#### Step 5: Encode the Hobbies Field (Nested List)

`Hobbies` is of type `[]string` and needs to be encoded as a list.

**Step 5.1: Start Inner List**

```go
lh_inner := buf.list()  // returns 1
// buf.lheads = [{offset: 0, size: 0}, {offset: 7, size: 0}]
```

`buf.str` has already stored the encoded values for Name and Age, with a current length of 7, so offset = 7, indicating that the inner list starts at position 7. The size is currently unknown.

**Step 5.2: Encode "basketball"**

```go
buf.writeString("basketball")
// buf.str = [..., 0x8a, 'b', 'a', 's', 'k', 'e', 't', 'b', 'a', 'l', 'l']
```

"basketball" has a length of 10, prefix = `0x80 + 10 = 0x8a`

**Step 5.3: Encode "fishing"**

```go
buf.writeString("fishing")
// buf.str = [..., 0x87, 'f', 'i', 's', 'h', 'i', 'n', 'g']
```

"fishing" has a length of 7, prefix = `0x80 + 7 = 0x87`

At this point, the complete contents of `buf.str`:

```
[0x85, 'h', 'e', 'l', 'l', 'o', 0x21, 0x8a, 'b', 'a', 's', 'k', 'e', 't', 'b', 'a', 'l', 'l', 0x87, 'f', 'i', 's', 'h', 'i', 'n', 'g']
```

Total length is 25 bytes.

**Step 5.4: End Inner List**

```go
buf.listEnd(1)
// lh_inner.size = buf.size() - lh_inner.offset - lh_inner.size
//               = 25 - 7 - 0 = 18
// buf.lheads = [{offset: 0, size: 0}, {offset: 7, size: 18}]
// buf.lhsize = 1 (because 18 < 56, the list header occupies only 1 byte)
```

The total length of the inner list (including all elements) is 18 bytes, using short list encoding: prefix = `0xC0 + 18 = 0xD2`

#### Step 6: End Outer List

```go
buf.listEnd(0)
// lh.size = buf.size() - lh.offset - lh.size
//        = 25 - 0 - 1 = 24
// buf.lheads = [{offset: 0, size: 24}, {offset: 7, size: 18}]
// buf.lhsize = 2 (two list headers each occupying 1 byte)
```

The total length of the outer list is 24 bytes, using short list encoding: prefix = `0xC0 + 24 = 0xD8`

#### Step 7: Generate Final Result

Call `buf.makeBytes()` to generate the final encoding result:

```go
// rlp/encbuffer.go

func (buf *encBuffer) makeBytes() []byte {
    out := make([]byte, buf.size())
    buf.copyTo(out)
    return out
}

func (buf *encBuffer) copyTo(dst []byte) {
    strpos := 0
    pos := 0
    for _, head := range buf.lheads {
        // write string data before header
        n := copy(dst[pos:], buf.str[strpos:head.offset])
        pos += n
        strpos += n
        // write the header
        enc := head.encode(dst[pos:])
        pos += len(enc)
    }
    // copy string data after the last list header
    copy(dst[pos:], buf.str[strpos:])
}
```

The logic of the `copyTo` method is to iterate through all list headers, writing string data and list headers into the output buffer in the correct order. For each list header:

1. Copy the string data before this list header to the output
2. Encode and write this list header
3. Update position pointers

The `listhead.encode` method:

```go
// rlp/encode.go

func (head *listhead) encode(buf []byte) []byte {
    return buf[:puthead(buf, 0xC0, 0xF7, uint64(head.size))]
}

func puthead(buf []byte, smalltag, largetag byte, size uint64) int {
    if size < 56 {
        buf[0] = smalltag + byte(size)
        return 1
    }
    sizesize := putint(buf[1:], size)
    buf[0] = largetag + byte(sizesize)
    return sizesize + 1
}
```

For the outer list, `head.size = 24`, and `puthead` generates the prefix `0xC0 + 24 = 0xD8`.

For the inner list, `head.size = 18`, and `puthead` generates the prefix `0xC0 + 18 = 0xD2`.

#### Final Encoding Result

```
D8                    → Outer list prefix (0xC0 + 24)
────────────────────────────────────────
85                    → "hello" prefix (0x80 + 5)
68 65 6C 6C 6F        → "hello"
21                    → 33 (Age)
D2                    → Inner list prefix (0xC0 + 18)
────────────────────────────────────────
8A                    → "basketball" prefix (0x80 + 10)
62 61 73 6B 65 74 62 61 6C 6C → "basketball"
87                    → "fishing" prefix (0x80 + 7)
66 69 73 68 69 6E 67  → "fishing"
```

Complete encoding (hexadecimal):

```
D8 8568656C6C6F21 D2 8A6261736B657462616C6C87 66697368696E67
```

Through this example, we can see that go-ethereum's RLP implementation encodes complex nested structures into a compact byte sequence. `encBuffer` uses `str` to store all string content, `lheads` to store list header information, calculates the total size of each list when `listEnd` is called, and finally assembles all parts in the correct order through `copyTo` to produce the final result.

Decoding is the inverse process of encoding, with a similar implementation approach. The key is to parse the element type and value length from the prefix in the byte sequence. For details, refer to the relevant code in `decode.go` and other files. Due to space constraints, this will not be elaborated further here.
## Summary

RLP encoding rules are relatively simple, but they are applied extremely widely in the Ethereum system. The storage and network transmission of a large amount of data within the system (such as transaction information, block data, etc.) all require RLP encoding. We will encounter it frequently in multiple core modules during subsequent study or development.

In practical development scenarios, all major programming languages have mature open-source RLP libraries available. Developers generally do not need to write encoding logic manually; they can simply call the APIs encapsulated in the libraries to complete the operations without delving into the underlying implementation details. Only in rare special scenarios (such as customized encoding requirements or underlying library adaptation issues) would you need to refer to the official RLP specification to manually implement encoding and decoding logic.
