# 4 way handshake

![wifi-professionals](https://user-images.githubusercontent.com/69865283/217135308-2038fc8b-73a6-44a3-9ebd-f5ad67d8fe02.jpeg)


![image](https://user-images.githubusercontent.com/69865283/217133689-0c9345cf-c3d3-49f6-b0af-b2abda26bbb3.png)

![image](https://user-images.githubusercontent.com/69865283/217133729-62c8cf86-f88f-44be-8df5-9b73487bb5ac.png)

![image](https://user-images.githubusercontent.com/69865283/217133816-a44d47fc-3bff-410d-a1f2-7791560372ec.png)

![image](https://user-images.githubusercontent.com/69865283/217133853-412f4bb6-ba04-4578-80cf-f0a021ed83f2.png)

![image](https://user-images.githubusercontent.com/69865283/217133872-2cfa0452-d76c-4083-a75c-4ffacdba8a0b.png)

![image](https://user-images.githubusercontent.com/69865283/217134083-6d1cc474-5b42-455d-874b-ce1eeaee5107.png)


[Reference](https://www.wifi-professionals.com/2019/01/4-way-handshake)

# Wireless Encryption

The two most common types of wireless encryption are Wired Equivalent Privacy (WEP) and Wi-Fi Protected Access (WPA). 

> Wi-Fi systems use symmetrical encryption, the same key is used to encrypt and decrypt data.

## Wired Equivalent Privacy - WEP

```IV and RC4 encryption```

> WEP (Wired Equivalent Privacy) is the oldest and most common Wi-Fi security protocol.

WEP relies on a secret key that is shared between a mobile station (eg. a laptop with a wireless ethernet card) and an access point (ie. a base station). The secret key is used to encrypt packets before they are transmitted.

WEP uses the RC4 (also known as Rivest Cipher 4) cipher algorithm for making every frame encrypted CRC-32 checksum for confidentiality and integrity.

The RC4 cipher also encrypts data at the sender side and decrypt data at the receiving site, using a string of bits as key called **WEP key**.

The two widely used standards were WEP-40 and WEP-104.

- In WEP-40, a 40 bit WEP key is concatenated with a 24 bit initialization vector, to generate a 64 bit RC4 key.

- In WEP-104, a 104 bit WEP key is concatenated with the 24 bit initialization vector, to generate a 128 bit RC4 key.

![image](https://user-images.githubusercontent.com/69865283/202890946-18ae1101-2721-4cda-ba76-273932f8bd3c.png)

![image](https://user-images.githubusercontent.com/69865283/202891008-cd1b90d2-1ebc-4f2e-b54a-f38e8a26aa74.png)

In the Open system, The key exchange mechanism is not correctly mentioned but the key must be staticly configured on the AP and Client.

![image](https://user-images.githubusercontent.com/69865283/202891049-b9d2cd97-42ef-4d23-b8a0-5ab1465e74e6.png)

IV is unique for every new msg that has been sent. But the issue is that we have only 24bit for IV in WEP-40 So once we are able to capture the packets long enough to completely use the 24 bit then the IV starts to duplicate then we could use cryptanalysis to derive the WEP key.

![image](https://user-images.githubusercontent.com/69865283/202891251-0ce4bd67-5e62-4dc7-8352-20a23c5a8a6c.png)

![image](https://user-images.githubusercontent.com/69865283/202891355-18b95162-eabe-43e2-975c-c199d0f841c6.png)

![image](https://user-images.githubusercontent.com/69865283/202891462-40449afd-adf4-40aa-960b-b7f931d02403.png)


![image](https://user-images.githubusercontent.com/69865283/202890148-07bc0871-7f92-4866-81fb-654a620608b7.png)

## Dynamic WEP

Implemented non-standard fixes for WEP

Dynamic WEP refers to the combination of 802.1x technology and the Extensible Authentication Protocol. Dynamic WEP changes WEP keys dynamically. It is a vendor-specific feature.

The dynamic change idea made it into 802.11i as part of [TKIP](https://www.networxsecurity.org/members-area/glossary/t/tkip.html).

[Dynamic WEP](https://www.cisco.com/assets/sol/sb/WAP321_Emulators/WAP321_Emulator_v1.0.0.3/help/Wireless11.html)


## 802.11i - WPA

```Longer IV and RC4 encryption, Each clients gets new keys with TKIP```

> The Temporal Key Integrity Protocol (TKIP) was adopted for WPA. 

> TKIP employs a per-packet key, which means that it dynamically generates a new 128-bit key for each packet and thus prevents the types of attacks that compromised WEP. 

![image](https://user-images.githubusercontent.com/69865283/202892426-29253c33-8f8b-4c28-b07b-413dbc97c67d.png)


WPA has two main components

- The Temporal Key Integrity Protocol (TKIP) addresses the privacy concerns via enhanced encryption schemes.

- The authentication component uses 802.1x and an authentication server to provide user-level access.

![image](https://user-images.githubusercontent.com/69865283/202891975-ed70200e-2c2e-4717-815b-c5503eef4931.png)

![image](https://user-images.githubusercontent.com/69865283/202892185-824bff15-2176-4431-98ae-fb2057b72ada.png)



## WPA2

```CCMP with AES encryption```

![image](https://user-images.githubusercontent.com/69865283/202892337-e6edc1cf-a395-4578-8eb6-5c4d7b8d67e7.png)

![image](https://user-images.githubusercontent.com/69865283/202892388-7aeeabcd-aa01-45f3-8f3c-27f6a1fa7b91.png)

![image](https://user-images.githubusercontent.com/69865283/202892543-9eec8dc3-aa5b-4a02-9941-a140a003e6d9.png)

### WPA/WPA2 PSK/Enterprise

![image](https://user-images.githubusercontent.com/69865283/202892631-abe62993-78b2-4113-b1e4-308c5d2b0109.png)


## WPA3

![image](https://user-images.githubusercontent.com/69865283/202892498-4ad099df-8f72-413e-aecf-84f50c8a9640.png)

![image](https://user-images.githubusercontent.com/69865283/202892573-8e5b04fd-6ffa-4d8e-a2c0-582b67c0a2ac.png)


