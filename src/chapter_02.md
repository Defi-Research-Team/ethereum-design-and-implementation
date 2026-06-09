# Secp256k1

If you have ever used a cryptocurrency wallet, during wallet creation it typically generates 12 words, known as a "mnemonic," and forces you to write them down with pen and paper (screenshots are not allowed). This is the "password" to your wallet — anyone who holds this password can freely operate the corresponding wallet, so it must never be disclosed. After the wallet is created, it displays an address to which others can transfer funds.

The actual transformation process involved is: mnemonic -> private key -> public key -> address.

The mnemonic -> private key conversion is not part of Ethereum's core implementation. It is defined by an external specification and is primarily implemented by wallet applications. The private key -> public key -> address conversion is part of Ethereum's core implementation. The private key -> public key step is the focus of this chapter, and the public key -> address conversion will be covered in detail in the next chapter.

As you can see, the private key -> public key chain must be a one-way transformation, because the public key will be shared with others. If the public key could be used to derive the private key in reverse, there would be no security at all. When it comes to one-way transformations, hash functions might be the first thing that comes to mind. However, private and public keys in Ethereum serve an important function: the private key signs, and the public key verifies. Hash functions do not have this property. A mathematically more elegant tool is needed for this one-way transformation. Bitcoin chose Secp256k1, and Ethereum simply adopted its predecessor's choice.

In this chapter, we will explore the Secp256k1-related concepts involved in the private key -> public key conversion, and thoroughly understand this process.
## Groups and Fields

To better understand Secp256k1, we first need to review some basic concepts from abstract algebra. Although this course is typically offered at the graduate level in many disciplines, we only need to understand the fundamental concepts here. Even if you have never encountered them before, you can understand them by analogy with the addition, subtraction, multiplication, and division of integers that we learned in elementary school.
### Group

A group is one of the most fundamental algebraic structures in abstract algebra, consisting of a non-empty set and a binary operation that satisfies four axioms. The formal definition is as follows:

Let $G$ be a non-empty set, and $+$ be a binary operation defined on $G$. If $(G,+)$ satisfies the following four group axioms, then $(G,+)$ is called a **group**:

1. **Closure**: For all $a,b\in G$, $a+b\in G$
2. **Associativity**: For all $a,b,c\in G$, $(a+b)+c = a+(b+c)$
3. **Identity element**: There exists $e\in G$ such that for all $a\in G$, $e+a = a+e = a$. This element $e$ is called the identity element of group $G$
4. **Inverse element**: For all $a\in G$, there exists $a^{-1}\in G$ such that $a+a^{-1} = a^{-1}+a = e$. The element $a^{-1}$ is called the inverse of element $a$

For example, the integers under addition form a group, called the integer additive group, where 0 is the identity element and the inverse of $a$ is its negative $-a$.

In particular, if a group also satisfies the **commutative property** (for all $a,b \in G$, $a + b=b + a$), it is called an **abelian group** (Abelian Group). Clearly, the integer additive group is an abelian group.

Due to associativity, $a+a+...+a$ is unambiguous, so this form of adding the same element multiple times can be abbreviated as multiplication $k{a}$, with the convention that if $k=0$, $ka$ equals the identity element.

If there exists an element $g \in G$ such that every element in $G$ can be expressed as $kg$ (where $k$ is an integer), then $(G,+)$ is called a cyclic group, and the element $g$ is called a generator of $G$, denoted as $G=⟨g⟩$. The integer additive group is a cyclic group with generator 1.
### Field

A field is a more complex algebraic structure than a group, consisting of a non-empty set and two binary operations (called addition and multiplication respectively), where addition forms an abelian group, multiplication on nonzero elements also forms an abelian group, and multiplication distributes over addition. The formal definition is as follows:

Let $F$ be a non-empty set with two binary operations defined on $F$: $+$ (addition) and $\cdot$ (multiplication). If $(F, + , \cdot)$ satisfies the following three sets of axioms, then $F$ is called a **field**:

1. **Additive abelian group**: $(F,+)$ is an abelian group
2. **Multiplicative abelian group of nonzero elements**: Let $F^* = F \setminus \{e\}$ ($F$ with the additive identity $e$ removed), then $(F^*, \cdot)$ is an abelian group
3. **Distributivity of multiplication over addition**: For all $a,b,c \in F$, $a \cdot (b+c) = a \cdot b + a \cdot c$ and $(b+c) \cdot a = b \cdot a + c \cdot a$ (left and right distributivity).

Note that addition and multiplication here are abstract names for the two operations. Addition and multiplication are two independent operations. Do not confuse the multiplication here with the abbreviation $a+a+...+a = ka$ introduced in the previous section for adding the same group element multiple times.

If the number of elements $q$ in a field is finite, it is called a **finite field** (Galois Field), denoted as $GF(q)$ or $F_q$, where $q$ is the order of the field.

A field closely related to this chapter is the prime field of order $p$, denoted $F_p$. The set $F_p = \{0, 1, 2, ..., p-1\}$, where $p$ is a prime number. The addition and multiplication operations on the field are both modulo $p$: $a + b \equiv (a + b) \pmod p$, $a \times b \equiv (a \times b) \pmod p$. It can be proven that the above set and operations form a field (this can be verified by checking against the three sets of field axioms — all properties other than the existence of multiplicative inverses are inherited from integer addition and multiplication; for the existence of multiplicative inverses, you can ask an AI, as we will not go into further detail here to keep the discussion focused).
## Elliptic Curve
### Definition
The elliptic curve of Secp256k1 is defined as:

$$y^2 \equiv x^3 + 7 \pmod p$$
where $\equiv$ is the congruence symbol, which can be understood as $y^2$ and $x^3 + 7$ having the same remainder when divided by $p$. The **valid points** on the elliptic curve are all coordinate pairs $(x, y)$ satisfying the equation $y^2 \equiv x^3 + 7 \pmod p$, where $x, y \in F_p$. $F_p$ is the prime field of order $p$ mentioned in the previous section.

Some properties of elliptic curves discovered by mathematicians:

1. Symmetry about the x-axis
2. A line through any two points (which may be the same point, in which case it degenerates to a tangent) not symmetric about the x-axis must intersect the curve at a third point

Here is a visual example of an elliptic curve:

![elliptic_curve.png](https://s3.bmp.ovh/2026/04/01/VWmG47du.png)

Given a point $(x, y)$, it is easy to verify whether it lies on the elliptic curve. Below is a verification program written in Python:

```python
# secp256k1 曲线参数
p = 0xFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEFFFFFC2F
a = 0
b = 7

# 生成点 G 的坐标
Gx = 0x79BE667EF9DCBBAC55A06295CE870B07029BFCDB2DCE28D959F2815B16F81798
Gy = 0x483ADA7726A3C4655DA4FBFC0E1108A8FD17B448A68554199C47D08FFB10D4B8


def is_on_curve(x, y, p, a, b):
    """验证点 (x, y) 是否满足椭圆曲线方程 y² ≡ x³ + ax + b (mod p)"""
    left = (y * y) % p
    right = (x * x * x + a * x + b) % p
    return left == right


# 验证生成点 G
print(f"生成点 G ({hex(Gx)}, {hex(Gy)}) 在曲线上: {is_on_curve(Gx, Gy, p, a, b)}")

x = 0x6E145CCEF1033DEA239875DD00DFB4FEE6E3348B84985C92F103444683BAE07B
y = 0x83B5C38E5E2B0C8529D7FA3F64D46DAA1ECE2D9AC14CAB9477D042C84C32CCD0
print(f"验证点 ({hex(x)}, {hex(y)}) 在曲线上: {is_on_curve(x, y, p, a, b)}")
```
### Addition Operation

Given two distinct points $P = (x_1, y_1)$ and $Q = (x_2, y_2)$, with $P \neq -Q$, their sum $R = P + Q = (x_3, y_3)$ is defined as follows:

**Geometric rule**: Draw a line through $P$ and $Q$. This line intersects the elliptic curve at a third point. Reflect this point across the x-axis to obtain $R$.

![elliptic_curve_add_p1_p2.png](https://s3.bmp.ovh/2026/04/01/u72PQPqP.png)


Given two identical points $P = (x_1, y_1)$, their sum $R = P + P = 2P = (x_3, y_3)$ is defined as follows:

**Geometric rule**: Draw a tangent line to the elliptic curve at point $P$. This tangent intersects the elliptic curve at a second point. Reflect this point across the x-axis to obtain $2P$.

![elliptic_curve_add_p1_p1.png](https://s3.bmp.ovh/2026/04/01/BgcGgiip.png)
If two points are symmetric about the x-axis, visually there is no intersection, but we specially define their intersection with the curve as the point at infinity, denoted as $O$.

![elliptic_curve_add_vertically.png](https://s3.bmp.ovh/2026/04/01/844UVXIF.png)

It is also specially defined that for any point $P$, adding the point at infinity yields:

$$P + O = O + P = P$$
### Point Inverse

The reflection of point $P = (x, y)$ across the x-axis, $-P$, is its inverse. On an elliptic curve, the inverse is defined very simply:

$$-P = (x, -y \pmod p) = (x, p - y)$$

Adding a point to its inverse yields the point at infinity:

$$P + (-P) = O$$
### Group Structure

Based on the preceding analysis:

1. Adding two points on the elliptic curve (including the point at infinity) yields a result that is also on the curve, satisfying closure
2. The point at infinity serves as the identity element
3. The reflection of point $P$ across the x-axis, $-P$, is its inverse
4. Addition satisfies associativity (which is more complex and will not be proven here) and commutativity

Therefore, the points on the elliptic curve (including the point at infinity) form an additive abelian group. Furthermore, it can be shown that this is a cyclic group.
### Curve Parameters

The following are some parameter values for the secp256k1 elliptic curve, including the prime $p$, the order $N$, and the coordinates of the generator point $G$.

**Prime $p$** (the order of the defining field):

$p = 2^{256} - 2^{32} - 2^9 - 2^8 - 2^7 - 2^6 - 2^4 - 1$

Decimal:  115792089237316195423570985008687907853269984665640564039457584007908834671663

Hexadecimal: 0xFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEFFFFFC2F

**Order $N$** (total number of all points on the elliptic curve including the point at infinity):
Decimal:

115792089237316195423570985008687907852837564279074904382605163141518161494337

Hexadecimal: 0xFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEBAAEDCE6AF48A03BBFD25E8CD0364141

**Generator point $G$** (Base Point) coordinates:

Gx (hexadecimal): 0x79BE667EF9DCBBAC55A06295CE870B07029BFCDB2DCE28D959F2815B16F81798

Gx (decimal):  55066263022277343669578718895168534326250603453777594175500187360389116729240

Gy (hexadecimal): 0x483ADA7726A3C4655DA4FBFC0E1108A8FD17B448A68554199C47D08FFB10D4B8

Gy (decimal):  32670510020758816978083085130507043184471273380659243275938904335757337482424

The generator point G is the base point of the elliptic curve, from which all other points on the curve can be generated.
## Private Key

A private key is a random integer within a specific range. Specifically, the private key $d$ satisfies:

$$1 \leq d < N$$

where $N$ is the order of the secp256k1 elliptic curve, i.e., the total number of all points on the elliptic curve (including the point at infinity).

As we can see, a private key has nothing special about it — it is simply an integer in the range $[1, N)$. However, the choice of private key must be extremely careful. You must not choose a value that could be easily guessed or brute-forced. A widely adopted standard is the mnemonic scheme defined by [BIP39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki). The 12-word mnemonic you see in crypto wallets is a product of this standard. It ensures the unpredictability of the private key's entropy source (high security) while also providing human memorability, easy backup, and input fault tolerance.
## Public Key
The conversion from private key $d$ to public key $Q$ is very simple:

$$ Q = d \times G $$

where $G$ is the generator point of secp256k1. The multiplication here is the multiplication defined in the earlier section on groups — $d \times G$ means adding point $G$ to itself $d$ times.

As mentioned earlier, the points on the secp256k1 elliptic curve form a cyclic group, so the public key is also a point $(x, y)$ on the elliptic curve, where $x, y \in F_p$. In practice, there are two main serialization formats for public keys: **uncompressed** and **compressed**.

The **uncompressed format** occupies 65 bytes, with the format: `0x04` prefix + 32-byte x-coordinate + 32-byte y-coordinate. For example, the uncompressed format of generator point G is:

```
0479BE667EF9DCBBAC55A06295CE870B07029BFCDB2DCE28D959F2815B16F81798483ADA7726A3C4655DA4FBFC0E1108A8FD17B448A68554199C47D08FFB10D4B8
```

The **compressed format** occupies 33 bytes, with the format: prefix `0x02` or `0x03` + 32-byte x-coordinate. The prefix `0x02` indicates an even y-coordinate, and `0x03` indicates an odd y-coordinate. The principle behind the compressed format is: given the elliptic curve equation $y^2 \equiv x^3 + 7 \pmod p$, if the x-coordinate is known, we can solve for $y \equiv \pm\sqrt{x^3 + 7} \pmod p$. For each x, there are at most two corresponding y values: $y$ and $-y$. One of these values is even and the other is odd (since $p$ is odd), so only a single prefix bit is needed to distinguish them.

The compressed format reduces the public key size from 65 bytes to 33 bytes, saving nearly 50% in storage space and transmission bandwidth. Ethereum's private key import formats (such as Keystore files) typically store uncompressed public keys, but compressed public keys are used in transaction signing and address generation.
## Implementation in go-ethereum

> **Reading Guide**
> The main focus of this chapter is understanding the mathematical properties of the secp256k1 elliptic curve and the mechanism for converting private keys to public keys. The specific code implementation details are cryptography-oriented. It is sufficient to understand which practical functions and interfaces are available, as this does not greatly help in understanding Ethereum itself, so a brief overview is enough.

The go-ethereum client includes a complete implementation of the secp256k1 elliptic curve. This implementation is located in the `crypto/secp256k1` package and provides core functionality such as private key generation, public key generation, and point arithmetic.

### Implementation Overview

go-ethereum provides two implementation approaches:
- **Pure Go implementation**: Written entirely in Go, located in `curve.go` and `scalar_mult_nocgo.go`
- **C-optimized implementation**: An optimized implementation that calls the libsecp256k1 library, located in `scalar_mult_cgo.go`

Externally, the Go interface is used uniformly, and internally the optimal implementation is automatically selected based on the build configuration.
### Curve Parameter Definition

The `crypto/secp256k1/curve.go` file defines all parameters for secp256k1:

```go
// BitCurve 表示一条 Koblitz 曲线（a=0 的椭圆曲线）
type BitCurve struct {
    P       *big.Int // 有限域的素数
    N       *big.Int // 曲线的阶（order）
    B       *big.Int // 椭圆曲线方程的常数项（y² = x³ + b）
    Gx, Gy  *big.Int // 生成点 G 的 (x, y) 坐标
    BitSize int      // 位的长度（256位）
}

// secp256k1 曲线参数（在包初始化时设置）
var theCurve = new(BitCurve)

func init() {
    // 素数 p：定义有限域 F_p
    theCurve.P, _ = new(big.Int).SetString(
        "0xFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEFFFFFC2F", 0)

    // 阶 N：曲线上有效点的总数
    theCurve.N, _ = new(big.Int).SetString(
        "0xFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEBAAEDCE6AF48A03BBFD25E8CD0364141", 0)

    // 常数 b = 7（曲线方程 y² = x³ + 7）
    theCurve.B, _ = new(big.Int).SetString(
        "0x0000000000000000000000000000000000000000000000000000000000000007", 0)

    // 生成点 G 的 x 坐标
    theCurve.Gx, _ = new(big.Int).SetString(
        "0x79BE667EF9DCBBAC55A06295CE870B07029BFCDB2DCE28D959F2815B16F81798", 0)

    // 生成点 G 的 y 坐标
    theCurve.Gy, _ = new(big.Int).SetString(
        "0x483ADA7726A3C4655DA4FBFC0E1108A8FD17B448A68554199C47D08FFB10D4B8", 0)

    // 位长度：256位
    theCurve.BitSize = 256
}

// S256 返回 secp256k1 椭圆曲线实例
func S256() *BitCurve {
    return theCurve
}
```

These parameters are exactly the same as those discussed in the previous sections. The `S256()` function is the entry point for obtaining the secp256k1 curve instance, and all elliptic curve operations are performed through this instance.

### Private Key Generation

Private key generation is implemented in `crypto/crypto.go`, using the Go standard library's cryptographically secure random number generator:

```go
import (
    "crypto/ecdsa"
    "crypto/rand"
    "github.com/ethereum/go-ethereum/crypto/secp256k1"
)

// GenerateKey 生成一个新的 secp256k1 私钥
func GenerateKey() (*ecdsa.PrivateKey, error) {
    // 使用 S256() 获取 secp256k1 曲线
    // rand.Reader 提供密码学安全的随机数
    return ecdsa.GenerateKey(S256(), rand.Reader)
}
```

### Public Key Generation

Generating a public key from a private key is accomplished through scalar multiplication. The `ScalarBaseMult` function in `crypto/secp256k1/curve.go`:

```go
// ScalarBaseMult 计算 k × G，其中 G 是生成点，k 是标量（私钥）
// 参数 k 是大端序（big-endian）字节数组
// 返回值是公钥的 (x, y) 坐标
func (bitCurve *BitCurve) ScalarBaseMult(k []byte) (*big.Int, *big.Int) {
    // 调用通用标量乘法函数，以生成点 G 为基点
    return bitCurve.ScalarMult(bitCurve.Gx, bitCurve.Gy, k)
}
```

`ScalarBaseMult` is a special case of `ScalarMult`, specifically designed for scalar multiplication with the base point G. This function can be optimized by the compiler because the base point is fixed, allowing precomputed tables to accelerate the computation.

The general scalar multiplication function `ScalarMult` implements the full $k \times P$ operation (where P can be any point). go-ethereum provides two versions: a Go version (`scalar_mult_nocgo.go`) and a C-optimized version (`scalar_mult_cgo.go`). The C version uses the high-performance implementation from the libsecp256k1 library.

### Point Arithmetic

Point arithmetic includes point addition (Add) and point doubling (Double), which are the foundational operations of elliptic curve arithmetic.

**Point Addition**:

```go
// Add 计算 (x1, y1) + (x2, y2)
// 返回和点的 (x, y) 坐标
func (bitCurve *BitCurve) Add(x1, y1, x2, y2 *big.Int) (*big.Int, *big.Int) {
    // 处理无穷远点（单位元）
    // 如果一个点是无穷远点，返回另一个点
    if x1.Sign() == 0 && y1.Sign() == 0 {
        return x2, y2
    }
    if x2.Sign() == 0 && y2.Sign() == 0 {
        return x1, y1
    }

    z := new(big.Int).SetInt64(1) // 仿射坐标的 z = 1

    // 如果两个点相同，调用点加倍
    if x1.Cmp(x2) == 0 && y1.Cmp(y2) == 0 {
        return bitCurve.affineFromJacobian(bitCurve.doubleJacobian(x1, y1, z))
    }

    // 否则调用 Jacobian 坐标系下的点加法
    return bitCurve.affineFromJacobian(bitCurve.addJacobian(x1, y1, z, x2, y2, z))
}
```

An important optimization in the point addition implementation is the use of **Jacobian coordinates**.

**Jacobian Coordinate Optimization**:

In affine coordinates, a point on the elliptic curve is represented as $(x, y)$. In Jacobian coordinates, a point is represented as $(x, y, z)$, where:

$$x_{\text{affine}} = \frac{x}{z^2} \pmod p$$

$$y_{\text{affine}} = \frac{y}{z^3} \pmod p$$

The advantage of Jacobian coordinates is that point addition and point doubling operations do not require expensive **modular inversion**. Modular inversion has a much higher computational complexity than modular multiplication and is the primary performance bottleneck in elliptic curve arithmetic.

After completing a series of operations in Jacobian coordinates, the result is converted back to affine coordinates through the `affineFromJacobian` function:

```go
// affineFromJacobian 将 Jacobian 坐标转换为仿射坐标
// 输入：(x, y, z)，输出：(xOut, yOut)
func (bitCurve *BitCurve) affineFromJacobian(x, y, z *big.Int) (xOut, yOut *big.Int) {
    // 如果 z = 0，表示无穷远点
    if z.Sign() == 0 {
        return new(big.Int), new(big.Int)
    }

    // 计算 z^(-1) mod p
    zinv := new(big.Int).ModInverse(z, bitCurve.P)

    // 计算 z^(-2)
    zinvsq := new(big.Int).Mul(zinv, zinv)

    // xOut = x * z^(-2) mod p
    xOut = new(big.Int).Mul(x, zinvsq)
    xOut.Mod(xOut, bitCurve.P)

    // yOut = y * z^(-3) mod p
    zinvsq.Mul(zinvsq, zinv)
    yOut = new(big.Int).Mul(y, zinvsq)
    yOut.Mod(yOut, bitCurve.P)

    return
}
```

**Point Doubling**:

```go
// Double 计算 2 × (x, y) = (x, y) + (x, y)
func (bitCurve *BitCurve) Double(x, y *big.Int) (*big.Int, *big.Int) {
    z := new(big.Int).SetInt64(1) // 仿射坐标的 z = 1
    // 在 Jacobian 坐标系下执行点加倍，然后转换回仿射坐标
    return bitCurve.affineFromJacobian(bitCurve.doubleJacobian(x, y, z))
}
```

The `doubleJacobian` function implements point doubling in Jacobian coordinates, using an optimized algorithm that reduces the number of modular operations.

### Public Key Serialization

go-ethereum provides serialization and deserialization functions for public keys, supporting the uncompressed format:

```go
// Marshal 将点 (x, y) 序列化为未压缩格式
// 格式：0x04 + x(32字节) + y(32字节)，共65字节
func (bitCurve *BitCurve) Marshal(x, y *big.Int) []byte {
    byteLen := (bitCurve.BitSize + 7) >> 3 // 计算字节长度：(256+7)/8 = 32
    ret := make([]byte, 1+2*byteLen)
    ret[0] = 4 // 未压缩格式的前缀

    // 将 x 和 y 写入字节数组（大端序）
    math.ReadBits(x, ret[1:1+byteLen])
    math.ReadBits(y, ret[1+byteLen:])
    return ret
}

// Unmarshal 将序列化的数据解析为点 (x, y)
func (bitCurve *BitCurve) Unmarshal(data []byte) (x, y *big.Int) {
    byteLen := (bitCurve.BitSize + 7) >> 3

    // 验证数据长度和前缀
    if len(data) != 1+2*byteLen {
        return
    }
    if data[0] != 4 { // 必须是未压缩格式的前缀
        return
    }

    // 解析 x 和 y
    x = new(big.Int).SetBytes(data[1 : 1+byteLen])
    y = new(big.Int).SetBytes(data[1+byteLen:])
    return
}
```

These functions correspond exactly to the public key formats discussed earlier.
## Summary

- The secp256k1 elliptic curve is defined over a prime field of order $p$, with the equation $y^2 \equiv x^3 + 7 \pmod p$. The points on the curve form an additive group that is also a cyclic group of order $N$, and one point is chosen as the generator point $G$.
- The private key $d$ is an integer in the range $(0,N]$. The private key must be chosen as randomly as possible and must not be brute-forceable.
- The public key $Q = d \times G$
