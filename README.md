# EX-NO-10-Diffie-Hellman-Key-Exchange-Algorithm

## AIM:
To Implement Diffie Hellman Key Exchange Algorithm 

## Algorithm:

1. Diffie-Hellman Key Exchange is used for securely sharing a secret key between two parties over an insecure channel.

2. Initialization: Agree on a large prime number \( p \) and a primitive root \( g \) modulo \( p \) (both are public values).

3. Key Exchange Process: 
   - Each party selects a private key and calculates their public key using the formula \( g^{\text{private key}} \mod p \).
   - Each party then shares their public key with the other.

4. Secret Key Computation: 
   - Each party computes the shared secret key using the received public key and their own private key.

5. Security: The difficulty of computing discrete logarithms ensures that the shared key remains secure even if public values are intercepted.

## Program:
```
#include <stdio.h>
int power(int a, int b, int p)
{
    int result = 1;
    for(int i = 0; i < b; i++)
        result = (result * a) % p;
    return result;
}
int main()
{
    int p, g, a, b;
    int x, y, ka, kb;
    printf("Enter prime number: ");
    scanf("%d", &p);
    printf("Enter primitive root: ");
    scanf("%d", &g);
    printf("Enter private key of Alice: ");
    scanf("%d", &a);
    printf("Enter private key of Bob: ");
    scanf("%d", &b);
    x = power(g, a, p);
    y = power(g, b, p);
    printf("\nPublic key of Alice: %d", x);
    printf("\nPublic key of Bob: %d", y);
    ka = power(y, a, p);
    kb = power(x, b, p);
    printf("\nShared secret key of Alice: %d", ka);
    printf("\nShared secret key of Bob: %d", kb);
    if(ka == kb)
        printf("\nKey Exchange Successful");
    else
        printf("\nKey Exchange Failed");

    return 0;
}
```
## Output:
<img width="765" height="602" alt="image" src="https://github.com/user-attachments/assets/330ecf72-a55c-4d74-8051-8d9dbe0ac50f" />

## Result:
  The program is executed successfully










































  .






























  .




























  .




















  .















  

