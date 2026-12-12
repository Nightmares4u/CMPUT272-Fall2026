# CMPUT 272 — Test 1: Epp 8.4 Drill

**Why this exists.** Test 1 (Thu Oct 15, in class, 75 min) covers Epp 2.1–2.5, 3.1–3.4, 4.1–4.8 **and 8.4**. The posted sample test has questions on logic, predicates, and divisibility — **zero 8.4 (modular arithmetic / crypto) problems**. This drill covers exactly that blind spot: Weeks 5's material (Epp 8.4, Lectures 9–10). A formula sheet is provided on the test, so the goal here is fluency with the *methods*, not memorization.

**Conventions used** (matching lecture notation): `a ≡ b (mod n)` means `n | (a − b)`; `a mod n` is the non-negative remainder of `a` divided by `n` (so `0 ≤ a mod n < n`).

---

## Quick reference (the results everything below uses)

- **Definition of congruence (slide 20).** `a ≡ b (mod n) ⇔ n | (a − b)`. Congruence mod `n` is an *equivalence relation* (reflexive, symmetric, transitive). Example: `38 ≡ 3 (mod 5)` because `38 − 3 = 35 = 5 × 7`.
- **Basic rules (slide 24; Thm 8.4.3).** Reduce early and often:
  `(a + b) mod n = [(a mod n) + (b mod n)] mod n`
  `(a − b) mod n = [(a mod n) − (b mod n)] mod n`
  `(a × b) mod n = [(a mod n) × (b mod n)] mod n`
- **Euclidean algorithm (slide 25).** `gcd(a, b) = gcd(b, a mod b)`, repeated until a remainder of 0. Runs in `O(log min(a,b))` steps.
- **Modular inverse (slide 26).** `a⁻¹ mod n` is `x` with `a·x ≡ 1 (mod n)`; it exists **iff** `gcd(a, n) = 1`. Found via the extended Euclidean algorithm: find integers `x, y` with `a·x + n·y = gcd(a, n)`; when the gcd is 1, that `x` is the inverse.
- **Fermat's little theorem (slide 30).** If `p` is prime, `a^(p−1) ≡ 1 (mod p)`; equivalently `a^p ≡ a (mod p)` for all `a`.
- **Euler's theorem (slide 29).** `a^φ(n) ≡ 1 (mod n)` whenever `gcd(a, n) = 1`, where `φ(n)` counts integers `1..n` coprime to `n` (`φ(p) = p−1` for prime `p`; `φ(pq) = (p−1)(q−1)` for distinct primes `p, q`).
- **RSA (slides 12–17, 33).** Key gen: pick primes `p, q`; `n = pq`, `φ(n) = (p−1)(q−1)`; choose `e` coprime to `φ(n)`; `d = e⁻¹ mod φ(n)` via extended Euclid. Public key `(n, e)`; private key `d`. Encrypt `c = m^e mod n`; decrypt `m = c^d mod n`. Correct because `e·d ≡ 1 (mod φ(n))`, so `c^d = m^(ed) ≡ m (mod n)` by Euler's theorem.
- **Square-and-multiply (slide 24).** For `a^k mod n`, write `k` in binary; repeatedly square, multiplying by `a` when a bit is 1, reducing mod `n` after *every* step — `O(log k)` multiplications instead of `O(k)`.

---

## Problems

### 1. Reduce early and often

Compute `3^11 mod 5`, reducing after every multiplication (the way slide 10 does `2^10 mod 7`).

### 2. Congruence checks

For each statement, say true or false and justify *directly from the definition* `a ≡ b (mod n) ⇔ n | (a − b)`.

- (a) `38 ≡ 3 (mod 5)`
- (b) `−5 ≡ 12 (mod 17)`
- (c) `45 ≡ 2 (mod 6)`
- (d) `2^8 ≡ 1 (mod 17)`

### 3. Caesar cipher (slide 10)

Using `A = 01, …, Z = 26`, encrypt `MOD` and decrypt `BRX` with the Caesar shift: encryption `C = (M + 3) mod 26`, decryption `M = (C − 3) mod 26`.

### 4. Euclidean algorithm (slide 25)

Compute `gcd(1432, 864)` by writing out the full division chain.

### 5. Modular inverse via extended Euclid (slides 26–27)

Find `7⁻¹ mod 26` — i.e., find `x` with `7x ≡ 1 (mod 26)` — by running the extended Euclidean algorithm. Verify your answer.

### 6. Fermat's little theorem (slide 30)

Compute `5^47 mod 11` *without* computing `5^47` directly. State exactly which step uses Fermat's little theorem and why it applies.

### 7. Toy RSA end-to-end (slides 12–17)

Let `p = 5`, `q = 11`.

- (a) Compute `n` and `φ(n)`. Show `e = 3` is a legal public exponent, then compute `d = 3⁻¹ mod φ(n)` via the extended Euclidean algorithm.
- (b) Encrypt the message `m = 7`: compute `c = m^e mod n`.
- (c) Decrypt: compute `m = c^d mod n` (reduce at every step), and explain in one sentence why Euler's theorem guarantees you recover `m`.

---

## Worked solutions

### 1. Solution — `3^11 mod 5 = 2`

Multiply by 3 eleven times, reducing mod 5 after each step:

| step | computation | reduced |
|---|---|---|
| 3^1 | 3 | 3 |
| 3^2 | 3·3 = 9 | 4 |
| 3^3 | 4·3 = 12 | 2 |
| 3^4 | 2·3 = 6 | 1 |
| 3^5 | 1·3 = 3 | 3 |
| 3^6 | 3·3 = 9 | 4 |
| 3^7 | 4·3 = 12 | 2 |
| 3^8 | 2·3 = 6 | 1 |
| 3^9 | 1·3 = 3 | 3 |
| 3^10 | 3·3 = 9 | 4 |
| 3^11 | 4·3 = 12 | **2** |

So `3^11 ≡ 2 (mod 5)`. *Why reduce each time:* the three basic rules say we may replace any factor by its residue without changing the final result — this keeps numbers tiny even when the exponent has hundreds of digits (slide 24: "essential once numbers have hundreds of digits").

### 2. Solution — congruence checks

- **(a) True.** `38 − 3 = 35 = 5 × 7`, so `5 | (38 − 3)`, hence `38 ≡ 3 (mod 5)` by definition. (This is slide 20's example.)
- **(b) True.** `12 − (−5) = 17`, and `17 | 17`, so `−5 ≡ 12 (mod 17)`.
- **(c) False.** `45 − 2 = 43`, and `6 ∤ 43` (43 is not a multiple of 6), so `45 ≢ 2 (mod 6)`. *Common mistake:* `45 mod 6 = 3` while `2 mod 6 = 2`; unequal residues means not congruent.
- **(d) True.** `2^8 = 256`, and `256 − 1 = 255 = 17 × 15`, so `17 | (256 − 1)` and `2^8 ≡ 1 (mod 17)`. (Equivalently: `2^8 = 256`, `256 mod 17 = 1`.)

### 3. Solution — Caesar

Encrypt `MOD` (`M + 3`): M = 13 → 16 = P; O = 15 → 18 = R; D = 4 → 7 = G. **Ciphertext: PRG.**

Decrypt `BRX` (`C − 3`): B = 02 → −1 ≡ 25 (mod 26) = Y; R = 18 → 15 = O; X = 24 → 21 = U. **Plaintext: YOU.** (This is the reverse of slide 10's "HOW ARE YOU → KRZ DUH BRX" example.)

*The wrap:* `02 − 3 = −1`, and `−1 mod 26 = 25` — the "wrap around" of the clock analogy (slide 16): the modulus is fixed, so we always land in `1..26`.

### 4. Solution — `gcd(1432, 864) = 8`

```
1432 = 1 × 864 + 568     gcd(1432, 864) = gcd(864, 568)
864  = 1 × 568 + 296     = gcd(568, 296)
568  = 1 × 296 + 272     = gcd(296, 272)
296  = 1 × 272 + 24      = gcd(272, 24)
272  = 11 × 24 + 8       = gcd(24, 8)
24   = 3 × 8 + 0         = gcd(8, 0) = 8
```

The last non-zero remainder is the gcd: **8**. *Why it works:* each step replaces `(a, b)` by `(b, a mod b)`; the set of common divisors is unchanged, and the process must terminate because remainders strictly decrease (same pattern as slide 25's `gcd(270, 192) = 6` example).

### 5. Solution — `7⁻¹ mod 26 = 15`

First, the inverse exists because `gcd(26, 7) = 1` (slide 26). Forward Euclid:

```
26 = 3 × 7 + 5
7  = 1 × 5 + 2
5  = 2 × 2 + 1
2  = 2 × 1 + 0        → gcd = 1 ✓
```

Now back-substitute to write `1` as `26x + 7y` (extended Euclid, slide 27):

```
1 = 5 − 2·2
  = 5 − 2·(7 − 5)            (since 2 = 7 − 5)
  = 3·5 − 2·7
  = 3·(26 − 3·7) − 2·7       (since 5 = 26 − 3·7)
  = 3·26 − 11·7
```

So `7·(−11) + 26·3 = 1`, meaning `7·(−11) ≡ 1 (mod 26)`. Reduce the inverse to a residue: `−11 ≡ 15 (mod 26)`. **Answer: 15.**

*Verification:* `7 × 15 = 105 = 4 × 26 + 1`, so `7 × 15 ≡ 1 (mod 26)`. ✓

### 6. Solution — `5^47 mod 11 = 3`

Since 11 is prime and `gcd(5, 11) = 1`, Fermat's little theorem applies: `5^10 ≡ 1 (mod 11)`.

Write `47 = 4 × 10 + 7` (divide the exponent by `p − 1 = 10`):

```
5^47 = 5^(40+7) = (5^10)^4 · 5^7 ≡ 1^4 · 5^7 = 5^7 (mod 11)
```

Now reduce `5^7 mod 11` early: `5^2 = 25 ≡ 3`; `5^4 ≡ 3^2 = 9`; `5^7 = 5^4 · 5^2 · 5 ≡ 9 · 3 · 5 = 135`; `135 = 12 × 11 + 3`, so `135 ≡ 3 (mod 11)`.

**Answer: 3.** *The FLT step:* replacing `(5^10)^4` by `1^4` is the only place the theorem is used; everything else is the reduce-early rules.

### 7. Solution — toy RSA

**(a) Keys.** `n = p·q = 5 × 11 = 55`. `φ(n) = (p−1)(q−1) = 4 × 10 = 40`.

`e = 3` is legal because `gcd(3, 40) = 1` (the inverse must exist, slide 17).

Extended Euclid for `d = 3⁻¹ mod 40`: `40 = 13 × 3 + 1`, so `1 = 40 − 13·3`. Hence `3·(−13) ≡ 1 (mod 40)`, i.e. **`d ≡ −13 ≡ 27 (mod 40)`**. Check: `3 × 27 = 81 = 2 × 40 + 1`. ✓

Public key `(55, 3)`; private key `d = 27`.

**(b) Encrypt** `m = 7`: `c = 7^3 mod 55 = 343 mod 55`. `343 = 6 × 55 + 13`. **`c = 13`.**

**(c) Decrypt** `c^d = 13^27 mod 55`, reducing every step (square-and-multiply shape):

```
13^1  ≡ 13
13^2  = 169 ≡ 4              (169 − 3×55)
13^4  ≡ 4^2 = 16
13^8  ≡ 16^2 = 256 ≡ 36      (256 − 4×55)
13^16 ≡ 36^2 = 1296 ≡ 31     (1296 − 23×55)
13^27 = 13^16 · 13^8 · 13^2 · 13^1
      ≡ 31 · 36 · 4 · 13
31·36 = 1116 ≡ 16            (1116 − 20×55)
16·4  = 64 ≡ 9
9·13  = 117 ≡ 7              (117 − 2×55)
```

**Recovered `m = 7`.** ✓ *Why it had to work:* `e·d = 3 × 27 = 81 = 2×40 + 1`, so `c^d = m^(ed) = m^(2·40+1) = m·(m^40)^2`; Euler's theorem gives `m^40 ≡ 1 (mod 55)` (since `gcd(7,55) = 1`), so this collapses to `m`. That's exactly the slide-33 argument: `ed ≡ 1 (mod φ(n))` plus Euler ⇒ decryption undoes encryption.

---

## What the test can still ask that this doesn't cover

The sample test shows 8.4 appearing as *computation + short justification* style questions. If you can do all 7 above cold — especially Euclid on unseen numbers, an inverse via back-substitution, one FLT exponent reduction, and one tiny RSA round-trip — you've covered every 8.4 mechanic the Week-5 lectures introduced. The rest of Test 1 is Chapters 2–4, which the sample test already represents well.

*Sources: Lectures 9–10 (8.4, Week 5, Sep 29 / Oct 1), Test1-Sample.pdf (verified to contain no 8.4 problems).*
