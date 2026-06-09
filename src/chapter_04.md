# ECDSA

Through the previous chapters, we have come to understand the concepts of private and public keys, as well as the process of generating a public key from a private key. The core purpose of private and public keys is that the holder of a private key can use it to authorize certain data — for example, transaction data — while others can use the corresponding public key to verify the validity of that authorization, all without exposing the private key.

Consider a practical example: a typical transfer process in Ethereum works like this. User Alice has a wallet, say with address `0x001d3F1ef827552Ae1114027BD3ECF1f086bA0F9` and corresponding private key $d$. If Alice wants to transfer Ether from this wallet to another account, she needs to construct a transaction that includes the sender address, the recipient address, the transfer amount, authorization information derived from private key $d$, and intermediate variables. The authorization information and intermediate variables can only be derived from $d$; without knowing $d$, they cannot be forged. The transaction data is broadcast to miners, who are responsible for executing the transaction. They use the intermediate variables and authorization information to verify that the transaction has not been tampered with (e.g., the amount or recipient address was not modified during propagation), thereby ensuring the transaction is executed exactly as Alice intended. Throughout this entire process, private key $d$ is never exposed. Others cannot derive $d$ from the authorization information and intermediate variables, but they can use these data to verify that the transaction was indeed authorized by the holder of private key $d$ and has not been tampered with.

The authorization and verification process described above is ECDSA (Elliptic Curve Digital Signature Algorithm). I used to have only a superficial understanding of the algorithm's principles — whenever I encountered related material, I could only memorize it by rote, only to forget it soon after. I hope this chapter will help us fully understand the mathematical principles behind ECDSA. Here is the difference in my state before and after understanding the principles:

**Before understanding**: What are these r, s, v parameters I need to pass in, and what do they even mean? I'll just memorize that r, s, v parameters are needed here. When I actually need to use them: I forgot to pass the r, s, v parameters again!!!

**After understanding**: Of course r, s, v parameters are needed here; and here, just r and s are sufficient — no need for v.

In fact, the principles behind the algorithm are not overly complex. They primarily involve two mathematical tools — modular arithmetic and Fermat's Little Theorem. We will therefore first introduce the properties of modular arithmetic and Fermat's Little Theorem that are relevant to the algorithm, then describe the ECDSA algorithm process. To deepen our understanding, we will use the previously introduced properties and theorems to prove the correctness of the algorithm.

## Modular Arithmetic

### Definition

Given a positive integer $m$ (called the **modulus**), for two integers $a$ and $b$, if $m$ divides $a - b$ (i.e., there exists an integer $k$ such that $a - b = k \cdot m$), then we say **$a$ is congruent to $b$ modulo $m$**, written as:

$$a \equiv b \pmod{m}$$

Equivalently, $a \equiv b \pmod{m}$ if and only if $a$ and $b$ yield the same remainder when divided by $m$. For example, $10 \equiv 3 \pmod{7}$ (since $10 - 3 = 7$, which is divisible by 7), and $-4 \equiv 3 \pmod{7}$ (since $-4 - 3 = -7$, which is divisible by 7).

### Core Properties

Below are the core properties of congruence used in ECDSA. All properties can be proven using the definition of congruence. To keep this chapter concise, the proofs are not included here — interested readers may verify them as exercises.

**Property 1: Equivalence Relation**

Congruence is a strict equivalence relation satisfying three core characteristics:

- **Reflexivity**: For any integer $a$, $a \equiv a \pmod{m}$
- **Symmetry**: If $a \equiv b \pmod{m}$, then $b \equiv a \pmod{m}$
- **Transitivity**: If $a \equiv b \pmod{m}$ and $b \equiv c \pmod{m}$, then $a \equiv c \pmod{m}$

**Property 2: Addition and Subtraction Preservation**

If $a \equiv b \pmod{m}$ and $c$ is any integer, then:

$$a + c \equiv b + c \pmod{m}$$

$$a - c \equiv b - c \pmod{m}$$

**Property 3: Multiplication Preservation**

If $a \equiv b \pmod{m}$ and $c$ is any integer, then:

$$a \cdot c \equiv b \cdot c \pmod{m}$$

**Property 4: Multiplicative Transitivity**

If $a \equiv b \pmod{m}$ and $c \equiv d \pmod{m}$, then:

$$a \cdot c \equiv b \cdot d \pmod{m}$$

**Property 5: Cancellation Law**

If $a \cdot c \equiv b \cdot c \pmod{m}$ and $c$ is coprime with $m$ (i.e., $\gcd(c, m) = 1$), then:

$$a \equiv b \pmod{m}$$

In ECDSA, the modulus $m$ is a prime number (namely $n$, the order of the secp256k1 elliptic curve introduced in [Chapter 2: Secp256k1](./chapter_02.md), which is a very large prime). Therefore, for any $c \in [1, n-1]$, it is guaranteed that $\gcd(c, n) = 1$, so the cancellation law always holds.

**Property 6: Exponentiation Preservation**

If $a \equiv b \pmod{m}$ and $k$ is a positive integer, then:

$$a^k \equiv b^k \pmod{m}$$

## Fermat's Little Theorem and the Multiplicative Inverse

In the previous section, we established the foundations of modular arithmetic. In this section, we introduce Fermat's Little Theorem — the theoretical basis for computing multiplicative inverses in ECDSA.

### Multiplicative Inverse

For an integer $a$ and modulus $m$, if there exists an integer $b$ such that:

$$a \cdot b \equiv 1 \pmod{m}$$

then $b$ is called the **multiplicative inverse** of $a$ modulo $m$, denoted $a^{-1}$. Intuitively, the inverse is the "reciproal" in modular arithmetic: multiplying by the inverse is equivalent to performing division.

The necessary and sufficient condition for an inverse to exist is $\gcd(a, m) = 1$ (i.e., $a$ and $m$ are coprime). When $m$ is prime, all $a \in [1, m-1]$ are coprime with $m$, so the inverse is guaranteed to exist.

### Fermat's Little Theorem

**Theorem**: If $p$ is a prime number and $a$ is any integer with $\gcd(a, p) = 1$, then:

$$a^{p-1} \equiv 1 \pmod{p}$$

**Corollary** (inverse formula): Multiplying both sides of the theorem by $a^{-1}$, we obtain:

$$a^{p-2} \equiv a^{-1} \pmod{p}$$

This corollary is the standard formula for computing the multiplicative inverse in ECDSA: for any non-zero element $k$ modulo the prime $n$, its inverse is $k^{n-2} \mod n$. The proof is provided in the appendix.

## ECDSA

In this section, we first review the secp256k1 curve and key pair generation introduced in previous chapters, then explain in detail the complete processes of signature generation, signature verification, and public key recovery, and provide correctness proofs for signature verification and public key recovery.

> **Security Assumption**
> The security of ECDSA is built upon the Elliptic Curve Discrete Logarithm Problem (ECDLP): given the public key $Q = d \cdot G$, it is computationally infeasible to reverse-compute the private key $d$. This article takes ECDLP as a security assumption and does not discuss its computational difficulty in depth.

### secp256k1 Parameters

As introduced previously, the secp256k1 curve equation used by Ethereum is defined over the prime finite field $\mathbb{F}_p$:

$$y^2 = x^3 + 7 \pmod{p}$$

The meaning of $\mathbb{F}_p$ is: all coordinate operations on curve points are taken modulo the prime $p$, ensuring coordinate values fall within the range $[0, p-1]$. The core parameters of secp256k1 are as follows:

- **Prime $p$**: A 256-bit large prime that defines the size of the finite field. All point coordinates on the curve are less than $p$.
- **Base point $G$**: A fixed generator of the elliptic curve group. All key operations are based on this point.
- **Order $n$**: The order of the base point $G$, i.e., the smallest positive integer such that $n \cdot G = \mathcal{O}$ (where $\mathcal{O}$ is the point at infinity, the identity element of the group). $n$ is prime, which guarantees that every non-zero element modulo $n$ has a unique multiplicative inverse — private keys and signature parameters all fall within $[1, n-1]$, so inverse operations are always valid.
### Key Pair Generation

Ethereum's account system is directly based on ECDSA key pairs:

- **Private key $d$**: A cryptographically secure random integer satisfying $1 \leq d \leq n-1$. The private key is the core secret of the account; holding the private key means having control over the account.
- **Public key $Q$**: Generated from the private key via scalar multiplication, it is a point on the elliptic curve:

$$Q = d \cdot G$$

$Q$ has coordinates $(x_Q, y_Q)$. The Ethereum address is generated from the last 20 bytes of the keccak256 hash of the public key. As we learned in previous chapters, the derivation from private key to address is one-way: the private key can be used to derive the public key and address, but the public key or private key cannot be reverse-computed from the address.

### Signature Generation

The output of an ECDSA signature consists of three parameters $(r, s, v)$. Here $r$ and $s$ are the standard ECDSA signature parameters, and $v$ is the recovery identifier extended by Ethereum. The signature generation process is explained step by step below.

**Signature Inputs:**

- Signer's private key $d$
- Hash of the message to be signed $z$: In Ethereum, the message (e.g., the RLP-encoded transaction content) is first hashed using keccak256 to obtain a 256-bit integer $z$. If the hash value exceeds $n$, it must be taken modulo $n$ to ensure $0 \leq z < n$.

**Step 1: Generate random number $k$**

Generate a cryptographically secure random integer $k$ satisfying $1 \leq k \leq n-1$. $k$ must be generated using a cryptographically secure pseudo-random number generator (CSPRNG).

**Step 2: Compute parameter $r$**

Compute the elliptic curve point $R$ via scalar multiplication and extract $r$:

$$R = k \cdot G$$

Take the $x$-coordinate $x_R$ of $R$ and reduce it modulo $n$ to get $r$:

$$r = x_R \mod n$$

If $r = 0$, a new random number $k$ must be generated. When $r = 0$, the signature is invalid and subsequent verification and public key recovery cannot be completed.

**Step 3: Compute parameter $s$**

First compute the multiplicative inverse $k^{-1}$ of $k$ modulo $n$ (since $n$ is prime, by Fermat's Little Theorem, $k^{-1} = k^{n-2} \mod n$), then compute $s$:

$$s = k^{-1} \cdot (z + r \cdot d) \mod n$$

If $s = 0$, a new random number $k$ must be generated.

**Step 4: Compute the recovery identifier $v$**

$v$ (Recovery ID) is a core extension that Ethereum adds to the standard ECDSA. A standard ECDSA signature only includes $(r, s)$ and has no $v$ parameter.

In the elliptic curve equation $y^2 = x^3 + 7$, a single $x$-coordinate corresponds to two $y$ values: $y_R$ and $p - y_R$, which have opposite parity. That is, given $r$ (i.e., $x_R \mod n$), there are two candidates for the elliptic curve point $R$ used during signing: $R = (x_R, y_R)$ and $-R = (x_R, p - y_R)$. $v$ is used to indicate the parity of the $y$-coordinate of the actual $R$ point used, thereby enabling **public key recovery from $(r, s, v)$ alone**, without the need to transmit the public key separately. This significantly reduces on-chain storage and gas costs.

The core of $v$ is the parity of $y_R$, i.e., $y_R \mod 2$, which is either 0 or 1. Ethereum has used different encoding schemes for $v$ at different stages:

**Before EIP-155:**

Following Bitcoin's encoding convention, the recovery flag is embedded in the $v$ value:

$$v = 27 + (y_R \mod 2)$$

That is, $v$ is either 27 or 28.

**After EIP-155 (current specification for Legacy transactions):**

To prevent cross-chain replay attacks, the $v$ value embeds the chain ID (chain_id):

$$v = 2 \cdot chain\_id + 35 + (y_R \mod 2)$$

For example, on Ethereum mainnet where $chain\_id = 1$, $v$ would be 37 or 38.

**EIP-1559 Type 2+ transactions:**

The chain ID is included as a separate transaction field, so $v$ no longer needs to encode the chain ID. It is simplified to $y\_parity$, directly taking the value 0 or 1, corresponding to the parity of $y_R$.

> **Warning: Never reuse the same $k$ for signing different messages**
> If the same $k$ is used to sign two different messages $z_1$ and $z_2$, producing $s_1 = k^{-1}(z_1 + r \cdot d) \mod n$ and $s_2 = k^{-1}(z_2 + r \cdot d) \mod n$ respectively, an attacker can compute $s_1 - s_2 = k^{-1}(z_1 - z_2) \mod n$, then derive $k = (z_1 - z_2)(s_1 - s_2)^{-1} \mod n$, and substitute back into either signature formula to solve for the private key $d$. Some cryptocurrency wallet applications have suffered private key leaks due to $k$ value reuse, resulting in stolen user assets.

### Signature Malleability

Before discussing signature verification, we need to understand an issue: signature malleability.

Given a valid signature $(r, s)$, $(r, n - s)$ is also a valid signature. The reason is that in the verification formula $P = u_1 \cdot G + u_2 \cdot Q$, $u_2 = r \cdot s^{-1} \mod n$. When $s$ is replaced with $n - s$, the new $u_2' = r \cdot (n - s)^{-1} \mod n$. Since $(n - s)^{-1} \equiv -s^{-1} \pmod{n}$ (because $(n-s) \equiv -s \pmod{n}$), we have $u_2' \equiv -u_2 \pmod{n}$. The computed point $P' = u_1 \cdot G + u_2' \cdot Q = u_1 \cdot G - u_2 \cdot Q$. Although $P'$ differs from the original $P$, the $x$-coordinate of $P'$ happens to be the same as that of $P$ ($P$ and $-P$ are two points symmetric about the $x$-axis, sharing the same $x$-coordinate but with opposite $y$-coordinates). Therefore, $x_{P'} \mod n = r$ still holds, and the signature passes verification.

This means an attacker can, without knowing the private key, transform a valid signature $(r, s)$ into another valid signature $(r, n-s)$. Although the attacker cannot forge signatures for arbitrary messages, the existence of two valid signatures for the same message creates a transaction uniqueness problem — nodes might treat them as two different transactions.

EIP-2 resolved this issue by introducing a rule during the Homestead upgrade: **require that $s \leq n/2$**. Nodes will directly reject signatures where $s > n/2$. During signature generation, if the computed $s > n/2$, it is replaced with $n - s$ (since $(r, n-s)$ is also a valid signature, and $n - s < n/2$).

### Signature Verification

The inputs to signature verification are: public key $Q$, message hash $z$, and signature $(r, s)$. The verification objective is to confirm that the signature was legitimately generated by the corresponding private key $d$.

**Verification Steps:**

1. **Validity check**: Verify that both $r$ and $s$ satisfy $1 \leq r \leq n-1$ and $1 \leq s \leq n-1$. If not, the signature is immediately invalid.
2. **Compute the inverse and intermediate parameters**: Compute the multiplicative inverse $s^{-1}$ of $s$ modulo $n$, then compute two intermediate scalars:

$$u_1 = z \cdot s^{-1} \mod n$$

$$u_2 = r \cdot s^{-1} \mod n$$

3. **Compute the elliptic curve point $P$**: Compute $P$ via scalar multiplication and point addition:

$$P = u_1 \cdot G + u_2 \cdot Q$$

4. **Final check**: If $P$ is the point at infinity $\mathcal{O}$, the signature is invalid; otherwise, take the $x$-coordinate $x_P$ of $P$ and verify:

$$x_P \mod n = r$$

If the equality holds, the signature is valid; otherwise, it is invalid.

**Correctness Proof:**

Proof objective: If the signature $(r, s)$ was generated by private key $d$ (corresponding to public key $Q = d \cdot G$) following the legitimate process described above, then the verification process will necessarily satisfy $x_P \mod n = r$.

Given conditions:

1. $R = k \cdot G$, $r = x_R \mod n$
2. $s = k^{-1} \cdot (z + r \cdot d) \mod n$
3. $Q = d \cdot G$
4. $n$ is the order of $G$, i.e., for any integer $a$, $a \cdot G = (a \mod n) \cdot G$

**Step 1**: Transform the definition of $s$. Starting from $s = k^{-1} \cdot (z + r \cdot d) \mod n$, multiply both sides by $k$:

$$s \cdot k \equiv z + r \cdot d \pmod{n}$$

Multiply both sides by $s^{-1}$:

$$k \equiv z \cdot s^{-1} + r \cdot d \cdot s^{-1} \pmod{n}$$

**Step 2**: Substitute intermediate parameters $u_1$ and $u_2$. By the definitions in the verification step, $u_1 = z \cdot s^{-1} \mod n$ and $u_2 = r \cdot s^{-1} \mod n$. Substituting into the above:

$$k \equiv u_1 + u_2 \cdot d \pmod{n}$$

**Step 3**: Multiply both sides by the base point $G$. By the properties of elliptic curve scalar multiplication, multiplying both sides of the equation by $G$ preserves the equality (note that after multiplying by $G$, we enter the elliptic curve point group, so the congruence symbol becomes an equality):

$$k \cdot G = (u_1 + u_2 \cdot d) \cdot G$$

By the distributive law of scalar multiplication, the right side expands to:

$$(u_1 + u_2 \cdot d) \cdot G = u_1 \cdot G + u_2 \cdot d \cdot G$$

Substituting the public key definition $Q = d \cdot G$:

$$u_1 \cdot G + u_2 \cdot d \cdot G = u_1 \cdot G + u_2 \cdot Q$$

**Step 4**: Complete the equality chain. The left side $k \cdot G = R$, and the right side $u_1 \cdot G + u_2 \cdot Q = P$, therefore:

$$P = R$$

**Step 5**: Verify the final equality. $P = R$ means their $x$-coordinates are identical, i.e., $x_P = x_R$. By the definition of $r$, $r = x_R \mod n$, therefore:

$$x_P \mod n = x_R \mod n = r$$

This is fully consistent with the final check condition in the verification step. Proof complete.

### Public Key Recovery

Given the message hash $z$ and signature $(r, s, v)$, the signer's public key can be recovered. In Ethereum smart contracts, the public key recovery function `ecrecover` is frequently used.

**Recovery Algorithm:**

**Step 1: Parse the recovery identifier $v$ and reconstruct the elliptic curve point $R$**

Extract the parity information of $y_R$ from $v$ (the specific parsing rules depend on the transaction type; refer to the three Ethereum specifications for $v$ in the Signature Generation section). Then:

1. Set $x = r$ (since $r = x_R \mod n$ and $n < p$, we have $x_R = r$ by default).
2. Given $x$, compute the two candidate $y$ values from the elliptic curve equation $y^2 = x^3 + 7 \mod p$. The two values have opposite parity.
3. Select the $y_R$ with matching parity according to the recovery identifier, yielding the complete $R = (x, y_R)$.

**Step 2: Compute the core scalar parameters**

Compute the multiplicative inverse $r^{-1}$ of $r$ modulo $n$, then compute two intermediate scalars:

$$a = (-z) \cdot r^{-1} \mod n$$

$$b = s \cdot r^{-1} \mod n$$

**Step 3: Reverse-derive the public key $Q$**

$$Q = a \cdot G + b \cdot R$$

This formula is equivalent to the core recovery equation $Q = r^{-1} \cdot (s \cdot R - z \cdot G)$. The equivalence is derived as follows:

$$a \cdot G + b \cdot R = (-z \cdot r^{-1}) \cdot G + (s \cdot r^{-1}) \cdot R = r^{-1} \cdot (s \cdot R - z \cdot G)$$

The computed result $Q$ is a point $(x_Q, y_Q)$ on the elliptic curve, which is the recovered signer's public key.

**Correctness Proof:**

Proof objective: If the signature $(r, s, v)$ was generated by private key $d$ (corresponding to public key $Q = d \cdot G$) following the ECDSA specification, then the public key $Q'$ recovered through the above process satisfies $Q' = Q$.

Given conditions:

1. Signature random number $k \in [1, n-1]$, $R = k \cdot G$, $r = x_R \mod n$
2. $s = k^{-1} \cdot (z + r \cdot d) \mod n$
3. $Q = d \cdot G$
4. $n$ is the prime order of $G$, i.e., $a \cdot G = (a \mod n) \cdot G$
5. The point reconstructed from $r$ and $v$ in the recovery process is identical to the $R$ used during signature generation

**Step 1**: Start from the signature formula. $s = k^{-1} \cdot (z + r \cdot d) \pmod{n}$, multiply both sides by $k$:

$$s \cdot k \equiv z + r \cdot d \pmod{n} \tag{1}$$

**Step 2**: Rearrange terms, isolating the term containing $d$ on the right side:

$$s \cdot k - z \equiv r \cdot d \pmod{n}$$

Multiply both sides by $r^{-1}$ ($r \in [1, n-1]$, so the inverse necessarily exists):

$$d \equiv r^{-1} \cdot (s \cdot k - z) \pmod{n} \tag{2}$$

**Step 3**: Convert to elliptic curve point operations. By the property of elliptic curve scalar multiplication — if $a \equiv b \pmod{n}$, then $a \cdot G = b \cdot G$ — multiply both sides of equation (2) by the base point $G$:

$$d \cdot G = \left[ r^{-1} \cdot (s \cdot k - z) \right] \cdot G \tag{3}$$

**Step 4**: Expand and substitute $R = k \cdot G$:

$$\left[ r^{-1} \cdot (s \cdot k - z) \right] \cdot G = r^{-1} \cdot (s \cdot k \cdot G - z \cdot G) = r^{-1} \cdot (s \cdot R - z \cdot G) \tag{4}$$

**Step 5**: Complete the equality chain. The left side of equation (3) is $d \cdot G = Q$ (the original public key), and the right side of equation (4) is exactly what the recovery formula computes as $Q'$:

$$Q = Q'$$

Proof complete. For a legitimately generated ECDSA signature, the public key recovered through the recovery process is guaranteed to be identical to the signer's original public key.

## Implementation in go-ethereum

The `crypto` package in go-ethereum encapsulates the core ECDSA operations. This section analyzes the implementations of signature generation, signature verification, and public key recovery.

### Overall Architecture

The upper-level interfaces of the `crypto` package are defined in `crypto.go`. The underlying elliptic curve operations have two implementations:

- **cgo version** (`signature_cgo.go`): Calls the libsecp256k1 C library, offering the best performance; this is the default implementation
- **nocgo version** (`signature_nocgo.go`): Calls decred's Go-language secp256k1 library, used in environments where cgo is not available

The two implementations are automatically selected via Go build tags and expose identical APIs externally. The code shown in this section is primarily from the cgo version.

### secp256k1 Curve Parameters

The `S256()` function returns the secp256k1 curve instance. The curve parameters are defined in `crypto/secp256k1/curve.go`:

```go
// crypto/secp256k1/curve.go

type BitCurve struct {
    P       *big.Int // 有限域的阶（素数 p）
    N       *big.Int // 基点 G 的阶（素数 n）
    B       *big.Int // 曲线方程常数项（值为 7）
    Gx, Gy  *big.Int // 基点 G 的坐标
    BitSize int      // 有限域的位长（256）
}

func init() {
    theCurve.P, _ = new(big.Int).SetString("FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEFFFFFC2F", 16)
    theCurve.N, _ = new(big.Int).SetString("FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEBAAEDCE6AF48A03BBFD25E8CD0364141", 16)
    theCurve.B, _ = new(big.Int).SetString("0000000000000000000000000000000000000000000000000000000000000007", 16)
    theCurve.Gx, _ = new(big.Int).SetString("79BE667EF9DCBBAC55A06295CE870B07029BFCDB2DCE28D959F2815B16F81798", 16)
    theCurve.Gy, _ = new(big.Int).SetString("483ADA7726A3C4655DA4FBFC0E1108A8FD17B448A68554199C47D08FFB10D4B8", 16)
    theCurve.BitSize = 256
}
```

The fields of the `BitCurve` struct correspond one-to-one with the secp256k1 parameters introduced earlier: $P$ is the prime of the finite field, $N$ is the order of the base point, $B$ is the constant 7 in the curve equation $y^2 = x^3 + 7$, and $G_x$ and $G_y$ are the coordinates of the base point $G$.

### Signature Format Convention

The ECDSA signature format in go-ethereum is defined as a 65-byte `[R || S || V]`:

```go
// crypto/crypto.go

const SignatureLength = 64 + 1 // 64 字节 ECDSA 签名 + 1 字节恢复标识
const RecoveryIDOffset = 64     // V 在签名中的偏移量
```

Here $R$ and $S$ are each 32 bytes (256 bits, matching the bit length of $n$), and $V$ is 1 byte (with value 0 or 1, indicating the parity of $y_R$).

### Signature Generation

The `Sign` function is the entry point for signature generation:

```go
// crypto/signature_cgo.go

func Sign(digestHash []byte, prv *ecdsa.PrivateKey) (sig []byte, err error) {
    if len(digestHash) != DigestLength {
        return nil, fmt.Errorf("hash is required to be exactly %d bytes (%d)", DigestLength, len(digestHash))
    }
    seckey := math.PaddedBigBytes(prv.D, prv.Params().BitSize/8)
    defer zeroBytes(seckey)
    return secp256k1.Sign(digestHash, seckey)
}
```

`Sign` takes a 32-byte message hash and a private key, converts the private key to a 32-byte big-endian integer, and calls the underlying `secp256k1.Sign`. The `defer zeroBytes(seckey)` ensures the in-memory representation of the private key is zeroed out after the function returns, preventing leakage.

The underlying implementation is in `crypto/secp256k1/secp256.go`:

```go
// crypto/secp256k1/secp256.go

func Sign(msg []byte, seckey []byte) ([]byte, error) {
    if len(msg) != 32 { return nil, ErrInvalidMsgLen }
    if len(seckey) != 32 { return nil, ErrInvalidKey }
    seckeydata := (*C.uchar)(unsafe.Pointer(&seckey[0]))
    if C.secp256k1_ec_seckey_verify(context, seckeydata) != 1 {
        return nil, ErrInvalidKey
    }

    var (
        msgdata   = (*C.uchar)(unsafe.Pointer(&msg[0]))
        noncefunc = C.secp256k1_nonce_function_rfc6979
        sigstruct C.secp256k1_ecdsa_recoverable_signature
    )
    if C.secp256k1_ecdsa_sign_recoverable(context, &sigstruct, msgdata, seckeydata, noncefunc, nil) == 0 {
        return nil, ErrSignFailed
    }

    var (
        sig     = make([]byte, 65)
        sigdata = (*C.uchar)(unsafe.Pointer(&sig[0]))
        recid   C.int
    )
    C.secp256k1_ecdsa_recoverable_signature_serialize_compact(context, sigdata, &recid, &sigstruct)
    sig[64] = byte(recid)
    return sig, nil
}
```

Key implementation details:

1. First verify the private key's validity via `secp256k1_ec_seckey_verify`
2. Call `secp256k1_ecdsa_sign_recoverable` to generate a **recoverable signature**, which includes an additional recovery identifier compared to a standard ECDSA signature
3. Use **RFC 6979 deterministic nonce** (`secp256k1_nonce_function_rfc6979`) instead of a random number $k$. RFC 6979 deterministically generates $k$ from the private key and message hash via HMAC-DRBG, eliminating the risk of $k$ value leakage due to poor random number generator quality, while also ensuring the same input produces the same signature (which is friendly for testing and deterministic scenarios)
4. Serialize the signature into 64 bytes of `[R || S]` plus the recovery identifier `recid` via `secp256k1_ecdsa_recoverable_signature_serialize_compact`, and finally assemble into 65 bytes of `[R || S || V]`

### Signature Verification

The `VerifySignature` function accepts the public key, message hash, and 64-byte signature `[R || S]`:

```go
// crypto/signature_cgo.go

func VerifySignature(pubkey, digestHash, signature []byte) bool {
    return secp256k1.VerifySignature(pubkey, digestHash, signature)
}
```

It calls the underlying libsecp256k1 verification function:

```go
// crypto/secp256k1/secp256.go

func VerifySignature(pubkey, msg, signature []byte) bool {
    if len(msg) != 32 || len(signature) != 64 || len(pubkey) == 0 {
        return false
    }
    sigdata := (*C.uchar)(unsafe.Pointer(&signature[0]))
    msgdata := (*C.uchar)(unsafe.Pointer(&msg[0]))
    keydata := (*C.uchar)(unsafe.Pointer(&pubkey[0]))
    return C.secp256k1_ext_ecdsa_verify(context, sigdata, msgdata, keydata, C.size_t(len(pubkey))) != 0
}
```

Note that the input to signature verification is the 64-byte `[R || S]`, which does not include $V$ — because the public key is already available during verification, so the recovery identifier is not needed.

### Public Key Recovery

The `Ecrecover` function accepts the message hash and 65-byte signature, and returns the uncompressed public key:

```go
// crypto/signature_cgo.go

func Ecrecover(hash, sig []byte) ([]byte, error) {
    return secp256k1.RecoverPubkey(hash, sig)
}
```

It calls the underlying libsecp256k1 recovery function:

```go
// crypto/secp256k1/secp256.go

func RecoverPubkey(msg []byte, sig []byte) ([]byte, error) {
    if len(msg) != 32 { return nil, ErrInvalidMsgLen }
    if err := checkSignature(sig); err != nil { return nil, err }

    var (
        pubkey  = make([]byte, 65)
        sigdata = (*C.uchar)(unsafe.Pointer(&sig[0]))
        msgdata = (*C.uchar)(unsafe.Pointer(&msg[0]))
    )
    if C.secp256k1_ext_ecdsa_recover(context, (*C.uchar)(unsafe.Pointer(&pubkey[0])), sigdata, msgdata) == 0 {
        return nil, ErrRecoverFailed
    }
    return pubkey, nil
}
```

`checkSignature` verifies that the signature is 65 bytes and that the recovery identifier `sig[64] < 4`. After successful recovery, it returns a 65-byte uncompressed public key (`0x04` prefix + 32 bytes of $x$-coordinate + 32 bytes of $y$-coordinate).

`SigToPub` wraps `Ecrecover`, parsing the returned bytes into an `ecdsa.PublicKey` struct:

```go
// crypto/signature_cgo.go

func SigToPub(hash, sig []byte) (*ecdsa.PublicKey, error) {
    s, err := Ecrecover(hash, sig)
    if err != nil { return nil, err }
    return UnmarshalPubkey(s)
}
```

### Signature Validity Check

The `ValidateSignatureValues` function validates the signature parameters before public key recovery:

```go
// crypto/crypto.go

var (
    secp256k1N     = S256().Params().N
    secp256k1halfN = new(big.Int).Div(secp256k1N, big.NewInt(2))
)

func ValidateSignatureValues(v byte, r, s *big.Int, homestead bool) bool {
    if r.Cmp(common.Big1) < 0 || s.Cmp(common.Big1) < 0 {
        return false
    }
    // EIP-2: reject upper range of s values (ECDSA malleability)
    if homestead && s.Cmp(secp256k1halfN) > 0 {
        return false
    }
    return r.Cmp(secp256k1N) < 0 && s.Cmp(secp256k1N) < 0 && (v == 0 || v == 1)
}
```

The validation logic corresponds to the three rules introduced earlier:

- $v$ must be either 0 or 1 (valid values for the recovery identifier)
- $r, s \in [1, n-1]$ (valid range for signature parameters)
- After Homestead, $s \leq n/2$ (EIP-2 signature malleability fix)

## Summary

ECDSA serves three core functions in Ethereum:

**Signature generation**: The sender signs the transaction hash with their private key, producing three parameters $(r, s, v)$ that serve as the transaction's authentication credential. The signature process introduces a random number $k$ to ensure that the same private key produces different signatures for different transactions.

**Signature verification**: The verifier uses the sender's public key, transaction hash, and signature $(r, s)$ to check whether the signature is valid. A successful verification proves that the transaction was indeed initiated by the holder of the corresponding private key and that the message has not been tampered with.

**Public key recovery**: Using only the message hash and signature $(r, s, v)$, the signer's public key can be reverse-derived, from which the Ethereum address can be computed. This eliminates the need to include the public key in transactions, significantly reducing on-chain storage and gas costs. Ethereum's built-in `ecrecover` precompiled contract (at address `0x01`) implements this functionality, supporting on-chain signature verification scenarios such as meta-transactions and ERC-20 Permit.

**Meaning of signature parameters:**

- **$r$**: The value of the $x$-coordinate of the random elliptic curve point $R = k \cdot G$, reduced modulo $n$. $r$ binds the signature to the random number $k$ used for this particular signing operation.
- **$s$**: Computed jointly from the message hash $z$, private key $d$, and random number $k$, using the formula $s = k^{-1}(z + r \cdot d) \mod n$. $s$ binds the signature to the specific message content and the signer's private key. EIP-2 requires $s \leq n/2$ to eliminate the signature malleability problem.
- **$v$**: The recovery identifier, indicating the parity of the $y$-coordinate of the elliptic curve point $R$ used during signing. $v$ makes public key recovery possible — without it, a single $r$ value would correspond to two candidate public keys, making it impossible to identify the unique signer.

## Appendix: Proof of Fermat's Little Theorem

**Theorem**: If $p$ is a prime number and $a$ is any integer with $\gcd(a, p) = 1$, then $a^{p-1} \equiv 1 \pmod{p}$.

**Proof**:

Since $p$ is prime, $1, 2, \ldots, p-1$ are all coprime with $p$ and form the reduced residue system modulo $p$ — the set of all integers coprime with $p$ after reduction modulo $p$. Any integer coprime with $p$, when reduced modulo $p$, falls within this set.

Multiply each element of the reduced residue system by $a$ to obtain the sequence:

$$a \cdot 1,\ a \cdot 2,\ a \cdot 3,\ \ldots,\ a \cdot (p-1)$$

This sequence, when reduced modulo $p$, has two properties:

- **Non-zeroness**: If there exists $k \in [1, p-1]$ such that $a \cdot k \equiv 0 \pmod{p}$, then $p \mid a \cdot k$. Since $\gcd(a, p) = 1$ and $p$ is prime, $p$ must divide $k$, but $k < p$, which is a contradiction.
- **Distinctness**: If $a \cdot i \equiv a \cdot j \pmod{p}$ ($i < j$), by the cancellation law ($\gcd(a, p) = 1$), we get $i \equiv j \pmod{p}$, but $i, j \in [1, p-1]$, which is a contradiction.

Therefore, this sequence reduced modulo $p$ is a permutation of $1, 2, \ldots, p-1$. Multiplying all elements of the sequence together:

$$(a \cdot 1) \cdot (a \cdot 2) \cdot \ldots \cdot (a \cdot (p-1)) \equiv 1 \cdot 2 \cdot \ldots \cdot (p-1) \pmod{p}$$

Extracting the $p-1$ factors of $a$ from the left side:

$$a^{p-1} \cdot (p-1)! \equiv (p-1)! \pmod{p}$$

Since all factors of $(p-1)!$ are coprime with $p$, we have $\gcd((p-1)!, p) = 1$. By the cancellation law, we can cancel $(p-1)!$ from both sides:

$$a^{p-1} \equiv 1 \pmod{p}$$

Proof complete.
