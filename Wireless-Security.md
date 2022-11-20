# Wireless Encryption

The two most common types of wireless encryption are Wired Equivalent Privacy (WEP) and Wi-Fi Protected Access (WPA). 

> Wi-Fi systems use symmetrical encryption, the same key is used to encrypt and decrypt data.

## Wired Equivalent Privacy - WEP

> WEP (Wired Equivalent Privacy) is the oldest and most common Wi-Fi security protocol.

WEP relies on a secret key that is shared between a mobile station (eg. a laptop with a wireless ethernet card) and an access point (ie. a base station). The secret key is used to encrypt packets before they are transmitted.

WEP uses the RC4 (also known as Rivest Cipher 4) cipher algorithm for making every frame encrypted CRC-32 checksum for confidentiality and integrity.

The RC4 cipher also encrypts data at the sender side and decrypt data at the receiving site, using a string of bits as key called **WEP key**.

The two widely used standards were WEP-40 and WEP-104.

- In WEP-40, a 40 bit WEP key is concatenated with a 24 bit initialization vector, to generate a 64 bit RC4 key.

- In WEP-104, a 104 bit WEP key is concatenated with the 24 bit initialization vector, to generate a 128 bit RC4 key.



![image](https://user-images.githubusercontent.com/69865283/202890148-07bc0871-7f92-4866-81fb-654a620608b7.png)




