# Address

In [Chapter 2: Secp256k1](./chapter_02.md), we covered in detail how a public key is generated from a private key via elliptic curve scalar multiplication. This chapter continues by exploring the complete process of converting a public key to an Ethereum address, covering two main topics:

1. **Address generation algorithm**: How a 20-byte address is derived from a public key via Keccak256 hashing.
2. **EIP-55 Checksum mechanism**: Ethereum addresses are inherently case-insensitive. Early applications used raw addresses directly without any checksum mechanism — a single mistyped character could result in permanent loss of assets. The introduction of the EIP-55 checksum mechanism significantly reduced this security risk.

## From Public Key to Address

### Uncompressed Public Key Format

Recall from [Chapter 2: Secp256k1](./chapter_02.md) that a public key is generated from a private key via elliptic curve scalar multiplication, i.e., $Q = d \times G$, where $d$ is the private key, $G$ is the generator of the secp256k1 curve, and $Q$ is the public key coordinate point $(x, y)$.

A public key can be represented in uncompressed format, which consists of three parts:

- **Prefix**: 1 byte `0x04` (identifying the uncompressed format)
- **X coordinate**: 32 bytes (256 bits)
- **Y coordinate**: 32 bytes (256 bits)

Total length: `1 + 32 + 32 = 65` bytes, or `130` hexadecimal characters. The Ethereum address is not the public key itself; rather, the public key is first hashed, and the address is extracted from the hash result.

### Keccak256 Hash Function

Ethereum uses **Keccak256** as its core hash function, with the following characteristics:

- **Input**: arbitrary-length bytes
- **Output**: fixed 256 bits (32 bytes)
- **Hexadecimal representation**: 64 characters

### Address Generation Formula

The Ethereum address generation process can be expressed as:

$$
\text{address} = \text{last\_20\_bytes}(\text{Keccak256}(\text{pubkey}[1:]))
$$

Where:
- `pubkey[1:]` is the 64-byte public key with the first byte (the `0x04` prefix) removed
- `Keccak256(...)` computes the hash of these 64 bytes, yielding a 32-byte result
- `last_20_bytes(...)` takes the **last 20 bytes** (least significant 20 bytes) of the hash result

Final address length: 20 bytes = 160 bits, or `40` hexadecimal characters.

### Worked Example

Let us walk through a concrete example of the address generation process. Suppose the private key is:

```
Private key (hex):
0xcd0652345ba4faa39f4451e8bcd743decff19bec0a55ac9920a8fea773e957ba
```

**Step 1: Generate the public key**

Compute the public key via secp256k1 scalar multiplication:
```
Public key (uncompressed format):
04d369c8d0e3d227f0766a5f4879655115a65d9b7b24f24971e8f2203bef5b4ac01aa97fe04832ec90d25862265396e096823fd902e2105c8ba3c579cfba99b6ba
```
(`04` + X coordinate + Y coordinate)

**Step 2: Remove the prefix**

```
Public key with 0x04 removed:
d369c8d0e3d227f0766a5f4879655115a65d9b7b24f24971e8f2203bef5b4ac01aa97fe04832ec90d25862265396e096823fd902e2105c8ba3c579cfba99b6ba
```
Length: 128 hexadecimal characters = 64 bytes

**Step 3: Compute Keccak256**

```
Keccak256(public key) =
22204fe4b276dd57557684e456d3259a49cecd07f26560fabbbdc0f5a3d43861
```
Length: 64 hexadecimal characters = 32 bytes

**Step 4: Take the last 20 bytes**

```
Last 20 bytes (40 hexadecimal characters):
56d3259a49cecd07f26560fabbbdc0f5a3d43861
```

**Step 5: Add the 0x prefix**

```
Final address:
0x56d3259a49cecd07f26560fabbbdc0f5a3d43861
```

### Address Representation Conventions

The standard representation of an Ethereum address follows these conventions:

- **Prefix**: always starts with `0x` (indicating hexadecimal format)
- **Length**: 42 characters (`0x` + 40 hexadecimal characters)
- **Byte length**: 20 bytes
- **Case-insensitive**: before EIP-55 Checksum was introduced, the case of address characters did not affect semantics

For example, the following three representations all point to the same address:
```
0x56d3259a49cecd07f26560fabbbdc0f5a3d43861
0x56D3259a49CeCD07f26560fabbBdC0F5a3d43861
0x56D3259a49cecD07f26560fabbbdC0f5a3d43861
```

## Checksum Mechanism

In the early days of Ethereum, the case of address characters was entirely ignored. This meant that `0xabcd` and `0xABCD` were treated as the same address. While this design was simple, it posed a significant risk of asset loss: when users copied or typed an address, even a wrong character could not be detected.

A typical error scenario: a user intends to transfer funds to address `0x1234...abcd`, but accidentally types `0x1234...abce` (the last character changed from `d` to `e`). Without a checksum, this transaction would be sent to the wrong address, and the funds would be permanently lost.

The original intention of Ethereum developers was to replace raw addresses with a more human-friendly domain name system, but the development of that system progressed far more slowly than expected. To address this problem, Vitalik Buterin and Alex Van de Sande proposed [EIP-55][1] in 2016. By encoding checksum information into the letter case of the address, the probability of detecting a single-character error exceeds 99.9%.

### Checksum Calculation Process

The core idea of EIP-55 is to encode the Keccak256 hash of the address into the letter case of the address itself. This way, any transcription error is likely to cause a case mismatch, which can then be detected.

The specific calculation steps are as follows:

**Step 1: Prepare the address**

Convert the raw address (20 bytes) to a lowercase hexadecimal string (without the `0x` prefix):
```
Raw address: 0x001d3f1ef827552ae1114027bd3ecf1f086ba0f9
Lowercase:     001d3f1ef827552ae1114027bd3ecf1f086ba0f9
```

**Step 2: Compute the Keccak256 hash**

Compute the Keccak256 hash of the lowercase address:
```
Keccak256("001d3f1ef827552ae1114027bd3ecf1f086ba0f9") =
23a69c1653e4ebbb619b0b2cb8a9bad49892a8b9695d9a19d8f673ca991deae1
```

**Step 3: Align and check each character**

Align the first 20 bytes (40 hexadecimal characters) of the hash with the 40 characters of the address one-to-one. For each character in the address:

- If the character is a letter (`a-f`) and the corresponding hash hexadecimal nibble is **greater than or equal to 8**, convert the character to **uppercase**
- Otherwise, keep it lowercase

| Position | Address char | Hash char | Uppercase?    | Result |
| --- | ---- | ---- | -------- | --- |
| 0   | 0    | 2    | No (digit)    | 0   |
| 1   | 0    | 3    | No (digit)    | 0   |
| 2   | 1    | a    | No (digit)    | 1   |
| 3   | d    | 3    | No (3 < 8) | d   |
| 4   | 3    | 9    | No (digit)    | 3   |
| 5   | f    | c    | Yes (c > 8) | F   |
| 6   | 1    | 1    | No (digit)    | 1   |
| 7   | e    | 6    | No (0 < 8) | e   |
| ... | ...  | ...  | ...      | ... |

**Step 4: Generate the checksum address**

After the above processing, add the `0x` prefix:
```
Final address: 0x001d3F1ef827552Ae1114027BD3ECF1f086bA0F9
```

### Checksum Verification

Verifying whether an address checksum is correct is straightforward:

1. Convert the address to lowercase
2. Compute the Keccak256 hash of the lowercase address
3. Check whether the case of each letter character in the original address matches the hash
4. If all characters match, the checksum is valid; otherwise, it is invalid

> **A checksum address and the original lowercase address point to the same account.**
> Letter case is used only for verification and does not affect the semantics of the address. When a wallet verifies an address, it checks whether the checksum is correct. This verification occurs at the application layer, not the Ethereum system layer, so even if the checksum is incorrect, a user can still bypass the application-layer check and send a transaction to that address directly on Ethereum.

### 0x8 Threshold Analysis

Why was `0x8` chosen as the threshold for case determination? This relates to the binary representation of hexadecimal characters.

Each hexadecimal character can be represented by 4 binary bits:

| Hexadecimal | Binary | MSB |
|---------|--------|--------|
| 0-7     | 0xxx   | 0      |
| 8-F     | 1xxx   | 1      |

Key observation:
- Hexadecimal digits `0-7` have binary representations from `0000` to `0111`, where the **most significant bit is 0**
- Hexadecimal digits `8-f` have binary representations from `1000` to `1111`, where the **most significant bit is 1**

Therefore, checking whether a hash character is `>= 8` is equivalent to checking whether the **most significant bit of its binary representation is 1**. This makes the judgment logic very concise and efficient.

### Accuracy Analysis

The EIP-55 checksum mechanism can detect single-character errors with a probability of >99.9%.

For each letter character (a-f) in the address:
- If it is incorrectly entered as another letter character (a-f), the checksum fails with a probability of `50%` (since the hash's most significant bit is equally likely to be 0 or 1)
- If it is incorrectly entered as a digit character (0-9), the checksum will always fail, since digit characters are always lowercase

Assuming an average of 10 letter characters per address (in practice, letters account for about 50% of Ethereum addresses), the single-character detection rate is:

$$
1 - 0.5^{10} \approx 99.9\%
$$

A more precise calculation considering all possible error types yields a detection rate of 99.986%. This means that out of 100,000 single-character errors, only about 14 would go undetected.

## Common Special Addresses

Due to the properties of elliptic curves and hash functions, the private key -> public key -> address conversion process is one-way and entirely irreversible. Therefore, for a given address that was not generated from a valid private key, it is virtually impossible to reverse-engineer the corresponding private key, meaning no one can control that address. Based on this property, the community has assigned special purposes to certain addresses. These purposes are community conventions and are not inherent properties of the addresses themselves.

Below we briefly introduce two special addresses that are widely recognized and used by the community: the zero address and the burn address.

### Zero Address

The zero address is a 20-byte array consisting entirely of `0`:

```
0x0000000000000000000000000000000000000000
```

The zero address has several use cases in Ethereum, including but not limited to:

- **Burning ether or tokens**: Ether or tokens sent to the zero address are permanently lost and cannot be spent by anyone. This is the standard method for "burning" tokens in smart contracts.
- **Placeholder**: In Solidity contracts, the zero address is commonly used to represent an "unset" or "invalid" address. For example, an `owner` address might be the zero address before initialization, indicating that no owner has been set.
- **Default value**: In Go code, the zero value of the `Address` type is the zero address: `var a common.Address` — the value of `a` is automatically the zero address.

### Burn Address

While the zero address mentioned above can burn ether, the community has also suggested dedicating a specific burn address for destroying ether and various tokens. The sole purpose of this address is to destroy assets, thereby sharing some of the workload of the zero address.

The burn address is:

```
0x000000000000000000000000000000000000dEaD
```

## go-ethereum Source Code Analysis

Having covered the theoretical flow from public key to Ethereum address, let us now dive into the go-ethereum source code to see how these concepts are implemented in practice.

### Core Address Generation Functions

In go-ethereum, the core logic for generating an address from a public key resides in the `crypto` and `common` packages. The main functions involved include public key serialization, hash computation, and address conversion.

#### PubkeyToAddress: Public Key to Address

The `PubkeyToAddress` function in `crypto/crypto.go:253-256` implements the complete conversion from public key to address:

```go
// File: crypto/crypto.go:253-256
func PubkeyToAddress(p ecdsa.PublicKey) common.Address {
	pubBytes := FromECDSAPub(&p)         // Serialize public key to uncompressed format (65 bytes)
	return common.BytesToAddress(Keccak256(pubBytes[1:])[12:]) // Remove prefix, hash, take last 20 bytes
}
```

This function contains only three lines of code but encapsulates the complete address generation logic:

1. **`FromECDSAPub(&p)`**: Serializes the public key object into an uncompressed-format byte array (65 bytes: `0x04` + X + Y)
2. **`pubBytes[1:]`**: Removes the first byte (the `0x04` prefix), retaining 64 bytes of pure public key data
3. **`Keccak256(...)`**: Computes the Keccak256 hash of the 64-byte public key, yielding a 32-byte result
4. **`[12:]`**: Slice operation that takes the last 20 bytes of the hash result (skipping the first 12 bytes)
5. **`common.BytesToAddress(...)`**: Converts the 20-byte array to the `Address` type

#### FromECDSAPub: Public Key Serialization

The `FromECDSAPub` function in `crypto/crypto.go:153-158` serializes a public key object to bytes:

```go
// File: crypto/crypto.go:153-158
// FromECDSAPub converts a secp256k1 public key to bytes.
// Note: it does not use the curve parameters in pub but always uses secp256k1 encoding.
func FromECDSAPub(pub *ecdsa.PublicKey) []byte {
	if pub == nil || pub.X == nil || pub.Y == nil {
		return nil
	}
	return S256().Marshal(pub.X, pub.Y) // Call the Marshal method of the secp256k1 curve
}
```

`S256().Marshal(pub.X, pub.Y)` returns 65 bytes:
```
[0x04, X coordinate (32 bytes), Y coordinate (32 bytes)]
```

#### BytesToAddress: Byte Array to Address

The `BytesToAddress` function in `common/types.go:226-230` converts a 20-byte array to the `Address` type:

```go
// File: common/types.go:226-230
// BytesToAddress returns an Address with value b.
// If b is larger than len(h), it will be cropped from the left.
func BytesToAddress(b []byte) Address {
	var a Address
	a.SetBytes(b)
	return a
}
```

The implementation of the `SetBytes` method (`common/types.go:328-333`):

```go
// File: common/types.go:328-333
func (a *Address) SetBytes(b []byte) {
	if len(b) > len(a) {
		b = b[len(b)-AddressLength:] // If more than 20 bytes, take the last 20 bytes
	}
	copy(a[AddressLength-len(b):], b) // Copy b to the right side of a
}
```

### EIP-55 Checksum Implementation

The core implementation of EIP-55 Checksum resides in the `checksumHex` function and the `Hex` method in `common/types.go`.

#### checksumHex: Checksum Calculation

The `checksumHex` function in `common/types.go:270-289` implements the core algorithm of EIP-55:

```go
// File: common/types.go:270-289
func (a *Address) checksumHex() []byte {
	buf := a.hex() // Get the lowercase hexadecimal representation of the address (with 0x prefix)

	// Compute checksum
	sha := sha3.NewLegacyKeccak256()
	sha.Write(buf[2:])            // Compute hash after removing the "0x" prefix
	hash := sha.Sum(nil)          // hash is the 32-byte hash result

	for i := 2; i < len(buf); i++ { // Iterate over each character of the address (skip 0x)
		hashByte := hash[(i-2)/2]  // Every 2 characters correspond to 1 hash byte
		if i%2 == 0 {
			// Even position (high 4 bits of character): right-shift by 4 to get high nibble
			hashByte = hashByte >> 4
		} else {
			// Odd position (low 4 bits of character): bitwise AND with 0x0f to get low nibble
			hashByte &= 0xf
		}
		// If character is a letter (a-f) and corresponding hash nibble >= 8, make it uppercase
		if buf[i] > '9' && hashByte > 7 {
			buf[i] -= 32 // Subtract 32 from ASCII code to convert lowercase to uppercase
		}
	}
	return buf[:] // Return address byte array with checksum
}
```

Key points of this code:

1. **`buf[2:]`**: Skips the `0x` prefix and computes the hash only on the 40 hexadecimal characters
2. **`hash[(i-2)/2]`**: Every 2 hexadecimal characters correspond to 1 hash byte (1 byte = 2 hexadecimal characters)
3. **`i%2 == 0` check**:
   - Even positions (i=2,4,6,...): take the high 4 bits of the hash byte (by right-shifting 4 bits)
   - Odd positions (i=3,5,7,...): take the low 4 bits of the hash byte (by bitwise AND with `0x0f`)
4. **`buf[i] > '9'`**: Checks whether the character is a letter (hexadecimal characters with ASCII codes greater than '9' are a-f)
5. **`hashByte > 7`**: Checks whether the hash nibble is >= 8 (i.e., the most significant bit is 1)
6. **`buf[i] -= 32`**: Converts a lowercase letter to uppercase (in ASCII, uppercase letter = lowercase letter - 32)

#### Address.Hex(): Address String Output

The `Hex` method in `common/types.go:261-263` is the standard interface for users to obtain the checksum address:

```go
// File: common/types.go:261-263
// Hex returns an EIP55-compliant hexadecimal string representation of the address.
func (a Address) Hex() string {
	return string(a.checksumHex())
}
```

When a user calls `address.Hex()`, it automatically computes and returns the mixed-case address conforming to the EIP-55 standard.

## Summary

This chapter provided an in-depth exploration of Ethereum account address generation. The core flow is: **public key (uncompressed format, 65 bytes) -> remove prefix -> Keccak256 hash -> take last 20 bytes -> address**. However, since Ethereum addresses are inherently case-insensitive, early applications used raw addresses directly without any checksum mechanism, frequently resulting in permanent asset loss due to a single mistyped character. The EIP-55 checksum mechanism embeds verification information into the letter case of the address, achieving an extremely high error detection rate and significantly reducing the risk of asset loss caused by address input errors.
