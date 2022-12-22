![image](https://user-images.githubusercontent.com/69865283/209161880-a95cbcab-b64b-4192-b540-5a403bfde227.png)

![image](https://user-images.githubusercontent.com/69865283/209162009-84d69e79-2081-4270-9ed1-5b0264ab0d1b.png)

![image](https://user-images.githubusercontent.com/69865283/209162290-daeb7ecb-43e2-4967-9d7e-a0cf8fb06451.png)

![image](https://user-images.githubusercontent.com/69865283/209162411-94d70285-b39c-408f-8fcc-ecf5481169cc.png)

![image](https://user-images.githubusercontent.com/69865283/209162711-3f8accda-5775-4388-9a39-b5ab2189ad22.png)

![image](https://user-images.githubusercontent.com/69865283/209164011-e191c15a-a111-46d6-9d28-b8243ab222ef.png)

![image](https://user-images.githubusercontent.com/69865283/209166502-aa5a8fb1-e0b2-4854-be13-356887e27060.png)

![image](https://user-images.githubusercontent.com/69865283/209167677-40abd480-3813-453b-80be-67d01978d83a.png)

![image](https://user-images.githubusercontent.com/69865283/209167936-fad0de52-86f6-4407-9eeb-42d9ed16759c.png)

![image](https://user-images.githubusercontent.com/69865283/209168217-5fea54dc-291b-4c70-afda-75d38052eee6.png)

![image](https://user-images.githubusercontent.com/69865283/209168383-dbc2d89a-6310-4e60-893b-df663b7a2be2.png)

![image](https://user-images.githubusercontent.com/69865283/209168596-2432da28-91f5-4e85-888e-a7e61603c9a0.png)

![image](https://user-images.githubusercontent.com/69865283/209168812-fab63adc-74aa-4287-ba43-bfbda8267bd7.png)

![image](https://user-images.githubusercontent.com/69865283/209168895-93836777-2bc7-472d-b397-9a76b5a23545.png)

![image](https://user-images.githubusercontent.com/69865283/209169107-f4d213d6-94ba-41a3-b29a-b6df8ce6a123.png)

![image](https://user-images.githubusercontent.com/69865283/209169206-c7573ef8-c54d-423f-8251-2a189f47ceb4.png)

# DSSS

![image](https://user-images.githubusercontent.com/69865283/209169339-23afff93-4afa-4fcf-8026-6c7627de72db.png)

![image](https://user-images.githubusercontent.com/69865283/209169529-d829397a-af6f-46ba-a745-25adc0e05390.png)

This is where the 22 MHz range for the single channel in the 2.4GHz is required.

![image](https://user-images.githubusercontent.com/69865283/209173903-c0192786-9c6b-4d0c-8d0d-3b711e8b7d9d.png)


# FDM

![image](https://user-images.githubusercontent.com/69865283/209169909-7f4849e2-6999-45f7-845c-340b72463493.png)

![image](https://user-images.githubusercontent.com/69865283/209173174-9721b7af-8a83-4758-b698-66026b428d04.png)


# OFDM

![image](https://user-images.githubusercontent.com/69865283/209170059-e34d364c-4a6a-4436-b478-282484096c05.png)

![image](https://user-images.githubusercontent.com/69865283/209172820-dbfbd58f-6997-442f-891d-163a81802914.png)


# QAM

![image](https://user-images.githubusercontent.com/69865283/209170528-c30f87b7-e278-414a-881a-f857bf71409c.png)

![image](https://user-images.githubusercontent.com/69865283/209173289-9407105b-f3d9-4a90-a23f-e4052d4023d1.png)


# Channel Bonding

![image](https://user-images.githubusercontent.com/69865283/209170778-4ce63c58-56f5-4a63-b439-dc2a6552e989.png)

![image](https://user-images.githubusercontent.com/69865283/209173606-fb67f308-c65f-49da-8757-79cdcc03492d.png)


# Beamforming

![image](https://user-images.githubusercontent.com/69865283/209171722-5c49572a-d283-43dd-9bec-79656d97cea4.png)

![image](https://user-images.githubusercontent.com/69865283/209173519-0f430338-6b8f-42a9-b0a4-81c65c041e0a.png)


# MU-MIMO

MU-MIMO stands for multi-user, multiple input, multiple output. 
Basically, we're talking about having multiple antennas inside of our access points. Way back in 802.11n, we had a single spatial stream, meaning that we could transmit one stream of communication at any one time. For example, if I needed to talk to both wireless clients from this access point on screen, I would have to send the signal twice. Once to one client, and then I'll have to send it to the other client. I would have to take turns. However, with the current versions of 802.11ac and now 802.11ax, we can have multiple antennas that simultaneously transmit out to multiple clients. As an example, let's say that here we have two spatial streams, where I can simultaneously communicate from my access point to both wireless clients. That's going to give us increased throughput in larger networks.

![image](https://user-images.githubusercontent.com/69865283/209172058-68995452-fbd5-4613-b44c-b4426ee63c66.png)

![image](https://user-images.githubusercontent.com/69865283/209173796-db1f9893-db94-4471-826c-9a445580a239.png)

![image](https://user-images.githubusercontent.com/69865283/209173995-de2189c8-7eb3-432d-8c7f-7b96134103e5.png)


# OFDMA

In orthogonal frequency-division multiplexing, or OFDM we took a single frequency range and we divided it up into multiple sub-channels. And that way, each user could have a different sub-channel. However as we have more and more wireless clients, we might have too many wireless clients trying to transmit at the same time. To address that issue, we can use something called orthogonal frequency-division multiple access, or OFDMA. With OFDMA, each of those sub-channels get subdivided into sub-carriers, and each user can then be assigned to a sub-carrier. 

![image](https://user-images.githubusercontent.com/69865283/209172392-197d90fd-e23d-4219-8ca9-d9c4a603d271.png)


It's going to look something like this. In this example, the blue arrows represent user one's sub-carrier. And the yellow arrows represent user two's sub-carrier. This allows multiple users to simultaneously transmit using the same sub-channel. And as we're going to see later, this is one of the technologies that gives 802.11ax such a high throughput.

![image](https://user-images.githubusercontent.com/69865283/209172551-4be11f2e-8c84-450f-a679-0209a47a2230.png)

![image](https://user-images.githubusercontent.com/69865283/209173438-8c8175d5-d0c1-423d-bf6f-2479482f6a55.png)

![image](https://user-images.githubusercontent.com/69865283/209174081-6483d2c6-f6a6-4938-b84a-85bf29431ada.png)


# 802.11n - WiFi4

![image](https://user-images.githubusercontent.com/69865283/209174501-db26926d-6349-4991-9e5e-86f57b3cb8f6.png)

# 802.11ac - WiFi5

![image](https://user-images.githubusercontent.com/69865283/209174591-a3b979b6-9ac8-403f-a00f-60acfa37910e.png)

# 802.11ax - WiFi6

![image](https://user-images.githubusercontent.com/69865283/209175033-461792b9-9212-42ed-a7b4-10c2757fb9bd.png)


# Wireless Security

![image](https://user-images.githubusercontent.com/69865283/209175393-7bc15e7a-fc4d-490b-840b-c3b3fbba734d.png)

## WEP

![image](https://user-images.githubusercontent.com/69865283/209175473-a6ac4eb7-d116-4874-aa77-ba3480741ba7.png)

With the RC4 encryption algorithm, we use something called an initialization vector, or IV for short. And this IV is combined with the shared secret key that we configure on our access point, and our wireless clients. And that's applied to the string of data we want to encrypt, and the resulting encrypted string of data is called ciphertext. And with WEP, the IV was only 24 bits in length. And the key could be either 40 bits or 104 bits in length. But since the IV was only 24 bits long, it became mathematically possible to capture enough encrypted packets and determine what the shared secret key was. In fact, if you were able to capture about 30000 packets containing initialization vectors, you had about a 50/50 shot of getting that shared secret key. And once you captured around 800000 initialization vectors, it was almost a guarantee that you would be able to calculate that shared secret key. In fact, on average, it takes about three minutes to crack a web password. So we do not want to use it. Also, the idea of having the same key configured on our access point and all of our wireless clients, that doesn't scale very well.

![image](https://user-images.githubusercontent.com/69865283/209175778-acc29ef3-2c10-4858-a21a-d03bda468f6e.png)

![image](https://user-images.githubusercontent.com/69865283/209175951-9152302b-0806-4396-8a99-d067381fbdbb.png)

![image](https://user-images.githubusercontent.com/69865283/209176141-c0c85807-c250-4840-a753-d26ce45aec85.png)

![image](https://user-images.githubusercontent.com/69865283/209176279-075aa437-4a3e-4aa4-8094-4277a7cd67bc.png)

WPA/2/3

![image](https://user-images.githubusercontent.com/69865283/209176626-aa4a3455-1340-4126-97d9-2055f8b36782.png)

![image](https://user-images.githubusercontent.com/69865283/209176724-b0e87edb-6385-476f-a016-2813ac16dff1.png)













 