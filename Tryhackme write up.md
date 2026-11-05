
## TryHackMe: Cryptography & Public-Key Basics Study Notes

### 1. Fundamental Concepts of Cryptography

- **Primary Objective:** Protect communications against adversaries.
    
      
    
- **CIA / Authenticity Triad:**
    
      
    - **Confidentiality:** Ensures unauthorized parties cannot view plaintext data.
        
          
        
    - **Integrity:** Guarantees transmitted data cannot be altered or tampered with unnoticed.
        
          
        
    - **Authenticity:** Verifies the true identity of the communicating parties.
        
          
        
- **Compliance Standards:**
    
      
    - **PCI DSS:** Mandates encryption for payment card data both _at rest_ (stored) and _in motion_ (transmitted).
        
          
        
    - **Healthcare Regulations:** Standards like HIPAA/HITECH (USA), GDPR (EU), and DPA (UK) enforce strict data protection requirements.
        
          
        

### 2. Classical Cryptography: Caesar Cipher

- **Mechanism:** Substitutes each letter by shifting it a fixed number of positions along the alphabet wheel ($A \rightarrow Z$).
    
      
    
- **Security Limitation:** The English alphabet has 26 letters, leaving only $25$ possible shift keys. Because the key space is negligible, it is vulnerable to immediate brute-force recovery.
    
      
    
- **Formula:**
    
      
    
    $$\text{Encrypt: } C = (P + k) \pmod{26}$$
    
    $$\text{Decrypt: } P = (C - k) \pmod{26}$$
    

### 3. Symmetric vs. Asymmetric Encryption

|**Feature**|**Symmetric Encryption**|**Asymmetric Encryption**|
|---|---|---|
|**Keys Used**|Single shared key (same key for encrypt and decrypt)|Key Pair: **Public Key** (encrypts) + **Private Key** (decrypts)|
|**Speed**|Fast, hardware-efficient|Slower, computationally demanding|
|**Main Challenge**|**Key Distribution Problem:** Securely transmitting the secret key to the receiver|Large key size requirements, complex key generation|
|**Algorithms**|**AES** (128, 192, 256 bits), DES (broken), 3DES (deprecated)|**RSA**, **Diffie-Hellman**, **ECC** (Elliptic Curve Cryptography)|

### 4. Mathematical Building Blocks

#### Exclusive OR (XOR $\oplus$)

- Compares bits: Returns `1` if inputs differ, `0` if identical.
    
      
    
- **Symmetric Property:**
    
      
    
    $$C = P \oplus K \implies P = C \oplus K$$
    
    Because $K \oplus K = 0$ and $P \oplus 0 = P$, the identical operation both encrypts and decrypts.
    
      
    

#### Modulo Operation (`%` or `mod`)

- Returns the remainder after integer division ($a \pmod n \in [0, n-1]$).
    
      
    
- **One-Way Function Property:** Forward calculations are fast ($x \pmod n = r$), but reversing them is mathematically intractable with sufficiently large numbers because infinite inputs map to the same output.
    
      
    

### 5. RSA (Rivest–Shamir–Adleman)

- **Underlying Hard Problem:** Multiplying two large prime numbers ($p, q$) is trivial, but factoring their large product ($n = p \times q$) is computationally infeasible.
    
      
    
- **Core Variables:**
    
      
    - $p, q$: Two distinct large prime numbers.
        
          
        
    - $n$: Modulus ($n = p \times q$).
        
          
        
    - $\phi(n)$: Euler's totient:
        
          
        
        $$\phi(n) = (p - 1)(q - 1) = n - p - q + 1$$
        
    - $e$: Public exponent (coprime to $\phi(n)$).
        
          
        
    - $d$: Private exponent ($e \times d \equiv 1 \pmod{\phi(n)}$).
        
          
        
- **Operations:**
    
      
    - **Encryption:** $c = m^e \pmod n$
        
          
        
    - **Decryption:** $m = c^d \pmod n$
        
          
        
- **CTF Analysis:** If $n$ is small, factor $n$ via `factordb` or automated tools (`RsaCtfTool`, `rsatool`) to recover $p$ and $q$, recompute $d$, and decrypt $c$.
    
      
    

### 6. Diffie-Hellman Key Exchange (DHKE)

- **Purpose:** Establishes an identical shared secret key over an insecure, publicly monitored channel without transmitting the secret itself.
    
      
    
- **Workflow:**
    
      
    1. **Public Agreement:** Modulus prime $p$, base generator $g$.
        
          
        
    2. **Private Values:** Alice chooses $a$, Bob chooses $b$.
        
          
        
    3. **Public Keys:**
        
          
        
        $$A = g^a \pmod p \quad \longleftrightarrow \quad B = g^b \pmod p$$
        
    4. **Shared Secret:**
        
          
        
        $$\text{Alice: } B^a \pmod p = (g^b)^a \pmod p$$
        
        $$\text{Bob: } A^b \pmod p = (g^a)^b \pmod p = g^{ab} \pmod p$$
        
- **Vulnerability:** Unauthenticated DHKE is prone to Man-in-the-Middle (MitM) attacks; it must be coupled with digital signatures (like RSA) to verify identities.
    
      
    

### 7. Digital Signatures & Certificates

- **Digital Signatures:**
    
      
    - **Signing:** The sender encrypts the document hash using their **Private Key**.
        
          
        
    - **Verifying:** The recipient decrypts the signature using the sender's **Public Key** and compares it to the calculated hash.
        
          
        
    - Guarantees both **Non-Repudiation / Authenticity** (only the private key holder could have generated it) and **Integrity** (any document change invalidates the hash).
        
          
        
- **Certificates & PKI:**
    
      
    - Connects a public key to an entity's domain/identity.
        
          
        
    - **Chain of Trust:** Operating systems and browsers trust pre-installed **Root CAs**, which vouch for intermediate CAs, which sign end-entity **TLS Certificates** (e.g., automated via Let's Encrypt).
        
          
        

### 8. Practical Tooling & Linux Commands

#### OpenSSH & Key Management

- **Key-Pair Generation:**
    
      
    
    Bash
    
    ```
    ssh-keygen -t ed25519
    ```
    
- **Correct Permissions:**
    
      
    
    Bash
    
    ```
    chmod 600 ~/.ssh/id_ed25519
    chmod 644 ~/.ssh/id_ed25519.pub
    ```
    
- **Client Login:**
    
      
    
    Bash
    
    ```
    ssh -i ~/.ssh/id_ed25519 user@target_ip
    ```
    
- **Persistent Shell Upgrade in CTFs:**
    
    Append your public key into `~/.ssh/authorized_keys` on the target box to upgrade from an unstable reverse shell to a full interactive PTY.
    
      
    

#### GnuPG (GPG) Operations

- **Import Key:**
    
      
    
    Bash
    
    ```
    gpg --import private.key
    ```
    
- **Decrypt File:**
    
      
    
    Bash
    
    ```
    gpg --decrypt confidential_message.gpg
    ```
    
- **Cracking Passphrase-Protected GPG Keys:**
    
    Bash
    
    ```
    gpg2john private.key > gpg.hash
    john --wordlist=/usr/share/wordlists/rockyou.txt gpg.hash
    ```


