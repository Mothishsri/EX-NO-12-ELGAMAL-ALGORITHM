# EX-NO-12-ELGAMAL-ALGORITHM

## AIM:
To Implement ELGAMAL ALGORITHM

## ALGORITHM:

1. ElGamal Algorithm is a public-key cryptosystem based on the Diffie-Hellman key exchange and relies on the difficulty of solving the discrete logarithm problem.

2. Initialization:
   - Select a large prime \( p \) and a primitive root \( g \) modulo \( p \) (these are public values).
   - The receiver chooses a private key \( x \) (a random integer), and computes the corresponding public key \( y = g^x \mod p \).

3. Key Generation:
   - The public key is \( (p, g, y) \), and the private key is \( x \).

4. Encryption:
   - The sender picks a random integer \( k \), computes \( c_1 = g^k \mod p \), and \( c_2 = m \times y^k \mod p \), where \( m \) is the message.
   - The ciphertext is the pair \( (c_1, c_2) \).

5. Decryption:
   - The receiver computes \( s = c_1^x \mod p \), and then calculates the plaintext message \( m = c_2 \times s^{-1} \mod p \), where \( s^{-1} \) is the modular inverse of \( s \).

6. Security: The security of the ElGamal algorithm relies on the difficulty of solving the discrete logarithm problem in a large prime field, making it secure for encryption.

## Program:
// Key Generation
int y = power(g, x, p);

printf("Public Key: (%d, %d, %d)\n", p, g, y);
printf("Private Key: %d\n", x);

// Encryption
int c1 = power(g, k, p);
int c2 = (m * power(y, k, p)) % p;

printf("Encrypted Message: (%d, %d)\n", c1, c2);

// Decryption
int s = power(c1, x, p);

int s_inv = 0;
for(int i = 1; i < p; i++)
{
    if((s * i) % p == 1)
    {
        s_inv = i;
        break;
    }
}

int decrypted = (c2 * s_inv) % p;

printf("Decrypted Message: %d\n", decrypted);

return 0;


## Output:
<img width="506" height="231" alt="Screenshot 2026-12-09 102553" src="https://github.com/user-attachments/assets/bca532ce-41fc-4525-8b93-df43db9ae2fc" />




## Result:
The program is executed successfully.
