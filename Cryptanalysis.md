### 1. Introduction to Cryptology

Cryptology is defined as the "science of secrecy" and is divided into two branches:

- **Cryptography:** Designing methods and algorithms to encrypt data.
- **Cryptanalysis:** Studying encrypted information to recover the original data without the key or permission.

### 2. Attacks Against Classical Cryptography

#### The Caesar Cipher (Brute Force)

The Caesar cipher is an ancient substitution technique famously used by Julius Caesar. The sources demonstrate how it is broken using a **brute-force attack**, which involves trying every possible offset.

- **Calculation Example:** Given the ciphertext `FAGEMYREMPURZV_EMZR_R FMNMDAZR`, an analyst tries different shifts. After **13 attempts**, the shift reveals the plaintext: `ALL_ROADS_LEAD_TO_ROME`.

#### Monoalphabetic Substitution (Frequency Analysis)

Substitution ciphers were considered unbreakable for a millennium until the Arabs, specifically **Al-Kindi** in the 9th century, invented **frequency analysis**.

**The Step-by-Step Process:**

1. **Letter Frequency Calculation:** The analyst counts the frequency of each letter in the ciphertext and compares it to the known letter frequencies of the language (e.g., French).
    - **Image Analysis:** A bar chart shows that the letter **'B'** in the ciphertext appears **18.7%** of the time. In French, the most frequent letter is **'E'**. Therefore, the analyst deduces **B = E**.
    - **Other Deducations:** Similarly, **N (9.91%) = S** and **C (7.78%) = A**.
2. **Bigram Analysis:** The analyst examines pairs of letters (bigrams).
    - **Calculation:** The most frequent bigram in the cipher is `ES` (25 occurrences). In French, `ES` is also highly frequent. By comparing common bigrams, the analyst deduces: **U = L, R = D, G = N, Q = I** and **I = T**.
3. **Word Recognition:** Partial decryption reveals word fragments like `indvlent` (indolent), leading to the deduction that **V = O**, and `oiseaxz` (oiseaux), meaning **X = U** and **Z = X**.
4. **Final Result:** Through this iterative process, the entire text is recovered, revealing a poem by Baudelaire.

**Mathematical Formalization:** Computers perform this transformation using modular arithmetic:

- **$\text{Encrypted}[i] = (\text{Text}[i] + \text{Key}[i]) \pmod{26}$**.
- If the text is all 'A's (value 0), the ciphertext reveals the key directly: $0 + x = x$.

### 3. The Vigenère Cipher Attack

The Vigenère cipher resisted analysis for three centuries until **Charles Babbage** broke it in the 19th century.

**The Step-by-Step Attack:**

- **Phase 1: Determine Key Size ($l$):** The analyst looks for repeated sequences of three or more characters and measures the distance between them.
    - **Calculation/Table Analysis:**
        - `WUU`: Distance 95
        - `EEK`: Distance 200
        - `WXIZAYG`: Distance 190
        - `NUOCZGM`: Distance 80
        - `DOEOY`: Distance 45
        - `GMU`: Distance 90
    - The analyst finds the common divisors for these distances. Because **5** is a factor for all these distances ($95, 200, 190, 80, 45, 90$), the **key length is determined to be 5**.
- **Phase 2: Grouping:** The ciphertext is divided into 5 groups (e.g., group 1 contains the 1st, 6th, and 11th letters).
- **Phase 3: Statistical Analysis per Group:** Each group is analyzed using Al-Kindi’s frequency method to find its specific shift.
    - **Calculation for Group 1:** The frequency diagram (red bars) shows the letter **'W'** is most frequent. In French (blue bars), the peak is **'E'**.
    - **Formula:** $W = 23$, $E = 5$. Calculation: $23 - 5 + 1 = 19$. The 19th letter is **'S'**.
    - Repeating this for all groups reveals the key: **SCUBA**.

### 4. Attacks Against Modern Private Key Cryptography

Modern attacks focus on the analytical structure of the algorithm rather than simple substitution.

- **Differential Cryptanalysis (Chosen Plaintext Attack):** Studies how input differences impact output differences to recover secret keys.
    - **Formula:** Difference $\Delta x = x \oplus x'$ and output difference $\Delta y = F(x) \oplus F(x')$. Analysts exploit a high **Propagation Ratio: $Pr[\Delta x \to \Delta y]$**.
- **Linear Cryptanalysis (Known Plaintext Attack):** Studies the correlation between linear combinations of input and output bits.

### 5. Attacks Against Public Key Cryptography (RSA)

The RSA algorithm relies on the mathematical difficulty of factoring large numbers.

- **RSA Foundations:** Key generation involves $n = p \times q$ and calculating $d$ such that $e \times d \equiv 1 \pmod{\phi(n)}$.

**Specific RSA Attacks:**

- **Brute Force:** Trying all prime combinations to factor $n$. This is considered effective against weak 768-bit keys.
- **Correlation Attack:** Collecting side-channel data (like power usage) during RSA operations to find key patterns.
- **Coppersmith Attack:** Uses lattice-based techniques to find small roots of polynomials.
    - **Small Exponent Attack:** If $e$ is small and $m^e < N$, the attacker simply calculates the **$e$-th root of the ciphertext** to find the message.
- **Composed Decryption Exponent Attack:** Targets systems that use small or structured private exponents ($d$) for speed.
    - **Boneh–Durfee Attack:** RSA can be broken if **$d < n^{0.292}$**.
- **Quantum Threat:** Quantum computers can solve prime factorization quickly, making current RSA insecure.

### 6. Attacks Against Hash Algorithms

Hash functions map data to a fixed-size string. Attacks exploit design weaknesses to find "collisions" (two different inputs with the same hash).

**Rainbow Tables (Time-Memory Tradeoff):** This is a dictionary attack used to crack hashed passwords without storing every possible hash.

1. **Precomputation Phase:** The system creates a "chain" by hashing a password, applying a reduction function to turn it back into a string, and hashing it again.
    - **Image Analysis:** A diagram shows the process: `code -> hash -> reduction -> rezo -> hash -> reduction -> brix...` Only the **start** and **end** of these chains are stored in the Rainbow Table.
2. **Attack Phase:** If a stolen hash matches the end of a stored chain, the attacker regenerates the chain from the start point to find the original password. A table shows an example of two stored lines: `code | 1958ef5d` and `kore | 1962cae5`.